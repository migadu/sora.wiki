This page is about running the PostgreSQL database behind Sora: what it holds, what it needs, how many connections Sora opens, how read replicas and PgBouncer fit in, what happens when the database fails, and how schema migrations are applied during upgrades. It is for operators. The keys of the `[database]` section are on [Database configuration](Config-Database). The full reference is [DATABASE.md](https://github.com/migadu/sora/blob/main/docs/DATABASE.md).

## What PostgreSQL holds

Sora keeps everything except message bodies in PostgreSQL: accounts and their passwords, folders, one row per message with its headers and flags, Sieve scripts, vacation history, the S3 upload queue, the record of S3 deletes in flight, the feed of changed logins, and the full-text search index. Message bodies are in S3 ([Mail Storage](Mail-Storage)). The full list of tables is in [DATABASE.md, section 1](https://github.com/migadu/sora/blob/main/docs/DATABASE.md#1-what-sora-keeps-in-postgresql).

Two things follow from that:

- **The database is the source of truth.** If it is down, nothing works: logins, folder lists and deliveries all need it. LMTP answers with a temporary error, so your mail transfer agent keeps the mail and retries.
- **Part of it cannot be rebuilt.** The body search index (`messages_fts_v2`) is the only copy of the body's words in the database. Sora has no command to rebuild it from S3. Back it up with the rest ([Search](Search#the-body-index-is-data-not-a-cache)).

## What you need

- **PostgreSQL 14 or later.**
- **Two extensions** from the contrib package: `pg_trgm` and `btree_gin`. Sora's migrations create them. Both are "trusted", so the database owner can create them without superuser rights. If Sora's user may not, create them yourself.
- **A database owned by Sora's user**, because migrations create and alter tables:

```sql
CREATE ROLE sora LOGIN PASSWORD 'change-me';
CREATE DATABASE sora_mail_db OWNER sora ENCODING 'UTF8' TEMPLATE template0;
\c sora_mail_db
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS btree_gin;
```

Every node that serves the same users connects to the same database: backends, API servers, and proxies that look up local users. A proxy that only routes needs no database.

## Connecting Sora

Sora has a **write endpoint** (the primary) and an optional **read endpoint** (replicas):

```toml
[database.write]
hosts = ["db-primary.example.com"]
port = 5432
user = "sora"
password = "change-me"
name = "sora_mail_db"

[database.read]
hosts = ["db-replica1.example.com"]
port = 5432
user = "sora"
password = "change-me"
name = "sora_mail_db"
```

Leave out `[database.read]` if you have no replicas. One rule catches people out: `[database.read]` inherits nothing from `[database.write]`. Repeat the user, password and name.

Every key is on [Database configuration](Config-Database).

## How many connections Sora opens

Each Sora process keeps its own connection pool for every host in `hosts`, sized by that endpoint's `max_connections` and `min_idle_connections`. **Without `[database.read]`**, each write host gets a second pool of the same size for reads, so one process may open up to twice `max_connections` to it. The pools only grow as load needs, but PostgreSQL (or PgBouncer) must be able to take the upper limit of every process together, plus `sora-admin` runs. Lower `max_connections` on the endpoints, or put PgBouncer in front, to stay within your server's `max_connections`.

`sora-admin` imports and `import rekey` need at least 2 connections in the write pool, and use two per worker.

## Read replicas

With a read endpoint, most reads go to a replica: logins, folder and message lists, FETCH metadata, SEARCH, SORT and THREAD, and the User API. Writes always go to the primary.

Replicas lag a little behind the primary. Sora hides that where it matters:

- **A session that has written reads from the primary from then on.** After an IMAP client appends, moves, flags or deletes, its later reads come from the primary, so it sees its own changes.
- **Some checks always use the primary.** LMTP checks the primary before it rejects an unknown recipient with a permanent `550`, so a lagging replica never makes the sender bounce mail for a new account. IMAP and POP3 check the primary before they report a body as missing.

Other sessions may see a new message, folder or flag change only after the replica has caught up.

With several hosts in one endpoint, Sora uses one host at a time and switches to the next when a health check (every 30 seconds) fails. It does not spread load across hosts. If **no** replica can be reached, at startup or while Sora runs, it reads from the primary until a replica comes back.

## When the database has problems

| What happens | What Sora does |
|---|---|
| A deadlock, a serialization failure, a dropped connection, "too many connections" | Retries: reads up to 3 times, writes up to 4 times, with short growing pauses. |
| A query runs past its timeout | Cancels it in PostgreSQL. Does not retry. |
| A write waits more than 10 seconds for a row lock (`lock_timeout`) | Fails that write fast, so it does not hold a connection for the whole write timeout. |
| Most queries fail for a few seconds | Opens a circuit breaker: fails new reads for 45 seconds (writes for 30) without asking the database, then tests it with a few. |
| The primary fails over and the old one becomes a standby | Notices it (the health check runs `pg_is_in_recovery()`) and reconnects; new connections reach whatever the host name points to at that moment. |
| A COMMIT fails | Does not retry, because it may already have been applied. Logs `Write transaction commit failed, outcome unknown`. |

What clients see: IMAP answers `NO [UNAVAILABLE] Service temporarily unavailable, please try again later`, and LMTP answers with a temporary `451`, so mail waits in your mail transfer agent's queue.

For failover, point `[database.write] hosts` at a name or address that always reaches the current primary: a DNS name your failover tooling updates, a virtual IP, or a pooler.

## PgBouncer

Sora works behind PgBouncer in **session** or **transaction** mode. Statement mode does not work: Sora needs transactions with several statements.

In transaction mode:

1. **Turn on prepared statement support.** Sora's driver prepares statements. Use PgBouncer 1.21 or later and set `max_prepared_statements` above zero, or you get errors like `prepared statement ... does not exist`.
2. **Allow long idle transactions.** Some of Sora's transactions stay open on purpose while they hold a lock across an S3 call, and run a statement at least once a minute. Keep PostgreSQL's `idle_in_transaction_session_timeout` and PgBouncer's `idle_transaction_timeout` well above a minute, or off.
3. **Size the pool.** These hold a server connection while they run: the cleanup cycle (two connections on one node, and a third for a moment per batch), an account purge (one per node), each IMAP COPY or MOVE into a folder owned by another account, `sora-admin` imports (two per worker), and migrations (two). Give Sora's user at least 3 connections plus headroom for normal traffic. A pool sized only for short IMAP and LMTP work can make deliveries wait behind the cleaner, especially during an S3 outage.
Sora keeps no session state on a connection and only uses transaction-scoped advisory locks, so a transaction pooler cannot strand its locks.

## Migrations

The database schema is a numbered series of migration files built into the Sora binaries ([db/migrations](https://github.com/migadu/sora/tree/main/db/migrations)). The current version is in the table `schema_migrations`.

### How they are applied

- **Automatically.** Every `sora` process that uses the database applies pending migrations when it starts, before it serves anyone. If several nodes start together, one takes a lock and migrates; the others wait for it, and give up after three times `migration_timeout` (6 minutes by default). The migrating node itself has no time limit.
- **By hand**, with `sora-admin migrate up` ([Admin Tool](Admin-Tool)).

A node whose binary is older than the schema starts normally. That is what makes rolling upgrades possible.

### A safe upgrade

1. Back up the database.
2. Check the current version with `sora-admin migrate version --config /etc/sora/config.toml`, and read the comment at the top of each newer file in `db/migrations/` of the new release. Some say what to do first on a large database.
3. On a large database, apply the migrations yourself before you roll out the new binary:

   ```sh
   sora-admin migrate up --config /etc/sora/config.toml
   ```
4. Upgrade the nodes one by one. They find nothing left to migrate and start at once.
5. Check `sora-admin migrate version` again: the new version, and `Dirty state: no`.

The upgrade order of nodes and the mixed-version window are on [Upgrades and Migrations](Upgrades-and-Migrations).

### Large databases

A migration runs in one transaction. A plain index build on a big table blocks writes for the whole build, and the non-blocking `CREATE INDEX CONCURRENTLY` cannot run inside a migration. So migrations that touch big tables say, in their header comment, how to do the work by hand first. Their statements use `IF NOT EXISTS`, so the migration then has nothing left to do.

On `main`, these need attention on a large database:

| Migration | Do first |
|---|---|
| 000041 | Rename or merge folders of one account whose names differ only in case. The migration stops if any are left. |
| 000047 | Add the `delivery_hash` column and build its index `CONCURRENTLY`, with the statements from the file's comment. |
| 000050 | Copy the old search table with `scripts/fts_v2_backfill.sql` if it has more than 25,000 rows; the migration refuses to run otherwise. |
| 000051 | Build the new index `CONCURRENTLY`, then drop the seven old ones `CONCURRENTLY`. |
| 000052 | Fix rows with very long subjects or addresses with `scripts/fix_oversized_header_columns.sql`, then build the index `CONCURRENTLY`. |
| 000059 | Add `extra_addresses`, build the new header index `CONCURRENTLY`, then drop the old one. Upgrading through 000070 too: build its v3 index instead of v2. |
| 000060, 000061, 000067 | Add the new column by hand with a short `lock_timeout`, so the lock does not queue behind a long query. |
| 000062 | Build its index `CONCURRENTLY`. |
| 000070 | Add `header_presence`, build the v3 header index `CONCURRENTLY`, then drop v2. Both indexes exist for a while: plan the disk space. |
| 000073 | Add `message_id_raw`, then build its index `CONCURRENTLY`. |

On more than 25,000 messages, 000059, 000062, 000070 and 000073 refuse to build indexes themselves: startup then stops with the version marked dirty, although nothing changed. Finish the work, force the previous version, and start again.

Do this work on the primary, over a direct connection, off-peak, and run `ANALYZE` on what you built. The detailed steps are in [DATABASE.md, section 9](https://github.com/migadu/sora/blob/main/docs/DATABASE.md#9-migrations).

### When a migration fails

The version is left marked "dirty", and Sora refuses to start with `database is in a dirty migration state (version N). Manual intervention required`. A failed migration file is rolled back as a whole, so:

1. Read the error in the log and fix its cause.
2. Run `sora-admin migrate force <the previous version>`. Migration numbers have gaps (there is no 000032 and no 000063), so use the number of the previous file that exists.
3. Start Sora again.

Never force a version to get past a migration that refused: its checks are what keep a blocking index build off a large table.

### Rolling back

`sora-admin migrate down` exists, but it drops what the migration created, with its data. Reverting 000050, for example, deletes the body search index for good. Some migrations cannot be undone at all (000064 and 000065 rewrite METADATA entries), and 000072 refuses to be reverted while S3 deletes are still unresolved. Restore from a backup instead when you can. The list is in [DATABASE.md, Rolling back](https://github.com/migadu/sora/blob/main/docs/DATABASE.md#rolling-back).

## Backups and maintenance

- **Back up the whole database** with your usual PostgreSQL tools (base backups with WAL archiving, or `pg_dump`). Bodies are in S3 and need their own plan; see [Mail Storage](Mail-Storage) and [Running in Production](Running-in-Production).
- **Vacuum `messages` often.** Header search reads one index without touching the table, which is fast only while autovacuum keeps up. Sora updates each new message once more after its body is uploaded. On a busy server, consider `ALTER TABLE messages SET (autovacuum_vacuum_scale_factor = 0.01);`.
- **Sora cleans up after itself.** The cleaner removes expunged messages after the grace period, deleted folders and accounts, expired and orphaned search entries, and old health records. No cron jobs are needed. Removing messages, folders and accounts waits until message-body deletion is turned on ([Mail Storage](Mail-Storage#turning-on-deletion)).
- **Repair commands.** `sora-admin mailbox repair-unseen`, `mailbox repair-hierarchy` and `messages repair-references` fix data that older releases left inconsistent. Each one changes nothing without its apply flag ([Admin Tool](Admin-Tool)).
- **Changes to `[database]` need a restart.** A reload does not apply them.

## Monitoring

| Metric or log line | Watch for |
|---|---|
| `sora_db_pool_in_use_conns{role}` against your pool sizes | Pools running full. Also logged as `Database pool near exhaustion`. |
| `sora_db_query_duration_seconds{operation,role}` | Slow operations. |
| `sora_db_queries_total{status="error"}` | Failing queries. |
| `sora_fts_queue_depth` | The search worker falling behind ([Search](Search#monitoring-search)). |
| `Database query circuit breaker state changed`, `Database write circuit breaker state changed` | The database was failing badly enough to stop traffic. |
| `Database pool failed health check`, `Switched write operations from unhealthy pool to healthy pool`, `Database pool recovered` | A database host failing, being replaced, and coming back. |

In PostgreSQL, connections that sit `idle in transaction` for minutes are usually Sora's lock holders (the cleaner, a purge). That is expected. See [Monitoring](Monitoring) for alerts.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `[database]: server "<name>" (<type>) needs the database, but it is not configured ...` at startup | No `[database.write]`. | Configure the write endpoint. |
| `[database.write]: server "<name>" (<type>) needs the database, but [database.write] has no hosts` | Only `[database.read]` is configured. | Migrations and writes go to `[database.write]`: configure it too. |
| `Failed to initialize resilient database` at startup | No write host could be reached. | The line before names the error: host, port, password or network. |
| Nodes exit with `timed out waiting for another instance to complete migrations` | Another node is running a long migration. | Let it finish, then start them. Next time, run `sora-admin migrate up` first. |
| `prepared statement ... does not exist` | PgBouncer in transaction mode without prepared statement support. | PgBouncer 1.21 or later, `max_prepared_statements` above zero. |
| `out of shared memory` from PostgreSQL | The lock table is full. | Check `pg_locks` for locks left behind, often session-level advisory locks through a transaction pooler. |
| Writes fail with "read-only transaction" after a failover | The write host name still reaches the old primary. | Update DNS, the virtual IP or the pooler; Sora reconnects by itself. |
| Too many connections on PostgreSQL | The pools of all Sora processes add up. | Lower `max_connections` on the endpoints, or put PgBouncer in front. |
