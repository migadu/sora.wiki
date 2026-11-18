This page covers the `[database]` section of Sora's config file and its two endpoints, `[database.write]` and `[database.read]`: where Sora finds PostgreSQL, how many connections it may open, its timeouts, and TLS. Each part has a short example, a table of keys with their defaults, and advice on when to change them. For how the database is used, read [Database](Database). The full reference is [DATABASE.md, section 3](https://github.com/migadu/sora/blob/main/docs/DATABASE.md#3-connecting-the-write-and-read-endpoints).

## How the section is read

- Sora reads `[database]` once, at startup. Restart the node to apply a change. A reload (SIGHUP) reports a `[database]` change as needing a restart.
- A key Sora does not know is ignored, with a warning at startup that names it. Check the startup log after each change. See [Configuration Overview](Configuration-Overview).
- Durations are strings with Go units (`"30s"`, `"5m"`, `"1h"`) or a whole number of days (`"7d"`).
- A **default** below is what Sora uses when the key is absent. `sora-admin` uses the same defaults.

## A working example

One PostgreSQL server, no replicas:

```toml
[database.write]
hosts = ["db.example.com"]
port = 5432
user = "sora"
password = "3f0c9a6e1b2d4c58a7e9f01b2c3d4e5f"
name = "sora_mail_db"
```

That is all most single-server setups need. At startup Sora logs `Database: pool created successfully with failover` with the host, then either `Database: migrations are up to date` or the migrations it applied.

A primary with two read replicas:

```toml
[database]
search_timeout = "1m"

[database.write]
hosts = ["db-primary.example.com"]
port = 5432
user = "sora"
password = "3f0c9a6e1b2d4c58a7e9f01b2c3d4e5f"
name = "sora_mail_db"
tls = true
max_connections = 50

[database.read]
hosts = ["db-replica1.example.com", "db-replica2.example.com"]
port = 5432
user = "sora"
password = "3f0c9a6e1b2d4c58a7e9f01b2c3d4e5f"
name = "sora_mail_db"
tls = true
max_connections = 50
```

## The endpoints: `[database.write]` and `[database.read]`

`[database.write]` is the primary: every write goes there, and so do reads that must see the latest data. `[database.read]` is optional and holds your read replicas; most reads go there. Without it, reads go to the write endpoint. See [Database](Database#read-replicas) for which query goes where.

Both endpoints take the same keys:

| Key | Type | Default | What it does |
|---|---|---|---|
| `hosts` | list of strings | `["localhost"]` | Database hosts. An entry may carry its own port: `"db1.example.com:5433"`. With several, Sora uses one at a time and fails over to the next. |
| `port` | integer or string | `5432` | Port for entries in `hosts` written without one. |
| `user` | string | `"postgres"` | Database user. |
| `password` | string | `""` | Password. |
| `name` | string | `"sora_mail_db"` | Database name. |
| `tls` | boolean | `false` | Encrypt the connection (`sslmode=require`). The server certificate is not checked; see [TLS](#tls). |
| `max_connections` | integer | `100` | Most connections in one pool. See [Connection pools](#connection-pools). |
| `min_idle_connections` | integer | `5` for write, `10` for read | Idle connections each pool keeps ready, opened in the background. |
| `query_timeout` | duration | `"30s"` | Timeout of read queries. This one, not `[database] query_timeout`, decides it; see [Timeouts](#timeouts). |

Always set `hosts`, `user` and `name`.

### Advanced endpoint keys

| Key | Type | Default | What it does |
|---|---|---|---|
| `min_connections` | integer | `0` | Connections opened at startup and always kept open. `min_idle_connections` is usually the better knob. |
| `max_conn_lifetime` | duration | `"1h"` | Connections older than this are closed and replaced. |
| `max_conn_idle_time` | duration | `"5m"` | Idle connections above `min_idle_connections` are closed after this time. |

Setting a count to `0` or a duration to `""` hands it to the driver's default (for `max_connections`: 4 or the number of CPUs, whichever is larger; for the two durations: 1 hour and 30 minutes).

### Rules to know

- **Nothing is inherited.** `[database.read]` does not copy `user`, `password` or `name` from `[database.write]`. Write them again.
- **An endpoint you do not write is not configured.** Without a `[database.write]` (or `[database.read]`) section in the file, Sora has no such endpoint. That is how a proxy-only node runs without a database. A node that needs the database and has none stops with `[database]: server "<name>" (<type>) needs the database, but it is not configured in [database.write] or [database.read]`.
- **`[database.read]` alone is not enough.** Migrations and every write go to `[database.write]`, so a node that needs the database needs `[database.write]` hosts. With only `[database.read]`, Sora stops with `[database.write]: server "<name>" (<type>) needs the database, but [database.write] has no hosts`.
- **Any characters work in `user` and `password`.** Sora escapes them in the connection URL.
- **IPv6** addresses need brackets and a port: `hosts = ["[2001:db8::10]:5432"]`.

### When to change them

- **Several Sora nodes, one PostgreSQL.** Every Sora process opens its own pools. Add up what all of them may open, and lower `max_connections`, or use PgBouncer, so the total fits your PostgreSQL `max_connections`.
- **Behind PgBouncer.** Point `hosts` at PgBouncer, and size PgBouncer's pool for Sora's user as described on [Database](Database#pgbouncer). Sora's own `max_connections` then limits how many client connections each Sora process makes to PgBouncer.
- **Failover.** The simplest setup points `[database.write] hosts` at a name or address that follows the primary (a DNS name your failover tooling updates, a virtual IP, or a pooler). You can also list every server that may become primary: the health check, every 30 seconds, marks a server that is in recovery (a standby) as unhealthy, and writes move to the one that answers as primary. A host that is down when Sora starts is retried in the background.
- **Replicas.** Give `[database.read]` its own `max_connections` sized for read traffic, which is most of Sora's load.

## Connection pools

For every host in `hosts`, Sora opens a pool with that endpoint's settings: `max_connections` is the upper limit and `min_idle_connections` the idle connections kept ready. The pools grow only as load needs. They also open new connections with a 5-second connect timeout, and check their idle connections every 15 seconds.

Without `[database.read]`, each write host gets a second pool of the same size for reads, so heavy writes cannot starve reads. Count it: one process can then open up to twice `max_connections` to that host.

## The `[database]` keys

These keys go directly under `[database]`:

```toml
[database]
query_timeout = "30s"
search_timeout = "1m"
write_timeout = "15s"
lock_timeout = "10s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `query_timeout` | duration | `"30s"` | Timeout of a few session-level lookups, and of reads when the endpoint's own `query_timeout` is `"0"`. |
| `search_timeout` | duration | `"1m"` | Timeout of IMAP SEARCH, SORT, THREAD and multi-folder ESEARCH queries, the User API search, each chunk of a large FETCH, and the cleaner's large scans. Administrative work (account changes, imports, search indexing) gets 75% of it. |
| `write_timeout` | duration | `"15s"` | Timeout of write transactions. Login lookups use it too, capped at 10 seconds. |
| `lock_timeout` | duration | `"10s"` | How long a statement in a write transaction waits for a row lock before failing. `"0"` turns it off. |

### Timeouts

All of these are deadlines in Sora: when one passes, Sora cancels the query in PostgreSQL. A timed-out query is not retried. IMAP answers `NO [UNAVAILABLE] Service temporarily unavailable, please try again later`.

Advice:

- **Read timeout.** Change `query_timeout` in `[database.read]` (or in `[database.write]` if you have no read endpoint). The `[database] query_timeout` alone does not change ordinary reads.
- **Search timeout.** IMAP also stops SEARCH, SORT and THREAD after 30 seconds by default, with `timeouts.imap_command_timeouts` in the IMAP `[[server]]` block ([Protocol Servers configuration](Config-Protocol-Servers)). The shorter of the two wins. To let long searches finish, raise both. See [Search](Search#limits-your-users-can-hit).
- **Lock timeout.** Keep it at or below `write_timeout`. It makes a write that is stuck behind another one on the same folder give up quickly and free its connection, instead of holding it for the whole `write_timeout`. It is set per transaction (`SET LOCAL`), so it works behind any pooler. If you would rather set it on the database role, set this to `"0"` and use `ALTER ROLE sora SET lock_timeout = '10s';`.

### Advanced `[database]` keys

| Key | Type | Default | What it does |
|---|---|---|---|
| `migration_timeout` | duration | `"2m"` | While one node applies migrations at startup, the others wait up to three times this, then exit. The node applying them has no limit. Raise it if your nodes start together and migrations are long, or apply migrations by hand first ([Database](Database#migrations)). |
| `fetch_chunk_size` | integer | `5000` | How many messages Sora reads from the database per query when it streams a large FETCH. `0` or less means the default. |
| `debug` | boolean | `false` | Logs every SQL statement with its arguments, which include password hashes, addresses and message text. Only on a test system. |

## TLS

```toml
[database.write]
hosts = ["db.example.com"]
port = 5432
user = "sora"
password = "3f0c9a6e1b2d4c58a7e9f01b2c3d4e5f"
name = "sora_mail_db"
tls = true
```

`tls = true` encrypts the connection but does not check the server's certificate, and there is no key for a CA file. To make Sora check it, set the standard PostgreSQL environment variable in Sora's environment (for example in its systemd unit):

| Variable | Effect |
|---|---|
| `PGSSLROOTCERT=/etc/sora/db-ca.pem` | Checks the certificate chain against that CA. The host name is not checked. |
| `PGSSLROOTCERT=system` | Checks the chain against the system's CAs, and the host name. |
| `PGSSLCERT`, `PGSSLKEY` | A client certificate and key. |

These apply to every connection of the process, write and read. With `tls = false`, Sora always connects without TLS, whatever `PGSSLMODE` says. Certificates for Sora's own listeners are on [TLS configuration](Config-TLS).

## Check that it works

1. Start Sora and look for `Database: pool created successfully with failover` for each pool, and for `Database: migrations are up to date` or `Database: migration complete`.
2. Run `sora-admin migrate version --config /etc/sora/config.toml`. It prints the schema version and `Dirty state: no`.
3. On PostgreSQL, `SELECT count(*) FROM pg_stat_activity WHERE usename = 'sora';` shows Sora's connections.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `[database]: server "<name>" (<type>) needs the database, but it is not configured ...` | No `[database.write]`. | Configure it. |
| `[database.write]: server ... needs the database, but [database.write] has no hosts` | Only `[database.read]` has hosts. | Configure `[database.write]` too. |
| `Failed to initialize resilient database` | Sora could not reach any write host. | Read the line before it for the reason: name, port, password, `pg_hba.conf`, network. |
| Reads go to `localhost` or use the wrong user | `[database.read]` without `user`, `password` or `name`. | Write all of them in `[database.read]`. |
| A changed setting has no effect | `[database]` is read only at startup. | Restart the node. |
| Reads still time out after 30 seconds although `[database] query_timeout` was raised | The endpoint's `query_timeout` wins. | Set `query_timeout` in `[database.read]` (or `[database.write]`). |
