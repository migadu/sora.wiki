This page is for operators who upgrade Sora: how the database schema changes, how to upgrade one server or a group of nodes, what happens while old and new versions run side by side, what to do when a migration fails, and how to roll back. The full reference is [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#10-database-migrations), and the database side is in [Database](Database).

## How the schema is versioned

Sora's database schema is a numbered series of migrations: small SQL files such as `000055_backend_maintenance.up.sql`, each with a matching `.down.sql` that reverts it. They are built into the `sora` and `sora-admin` binaries, so a binary always knows the newest schema it was built for. PostgreSQL records the version it is at in the `schema_migrations` table.

To see the version, run:

```sh
sora-admin --config /etc/sora/config.toml migrate version
```

It prints `Current migration version` and whether the version is "dirty" (a migration stopped half-way, see [A migration that failed](#a-migration-that-failed)). It is a plain read and safe while Sora runs.

`sora-admin migrate` connects through `[database.write]`, with the same host and port rules as `sora`.

## Who applies migrations

**Sora applies them itself, at startup.** Every `sora` process that uses PostgreSQL checks the version before it opens any listener:

- If the database is already at (or above) the newest version the binary knows, Sora logs `Database: migrations are up to date` and starts.
- Otherwise it takes a lock in PostgreSQL, applies the missing migrations one by one, and logs `Database: migration complete version=N`. Only one process can hold the lock; see [Nodes that wait](#nodes-that-wait).

There is no setting to turn this off. A new installation needs nothing more than an empty database owned by Sora's user: the first start creates every table.

**`sora-admin` can apply them too**, with `migrate up`. It does not migrate on its own: other `sora-admin` commands assume the schema is in place.

```sh
sora-admin --config /etc/sora/config.toml migrate up
```

Its help asks you to stop Sora before `up`, `down` or `force`. Use it when you want the migration as a step of its own, for example to watch it, or to run it before the new binary starts.

## Upgrading one server

1. **Read the release notes and the new migration files.** Look for migrations on large tables, changed defaults and anything about the order of steps. On a large database, several migrations must be prepared by hand first; the list is on [Database](Database#large-databases).
2. **Back up PostgreSQL.** A migration can change data, and a backup is the only full way back.
3. **Install the new binaries.** Copying them over the old ones is fine: the running process keeps the old binary until it restarts.

   ```sh
   sudo install -m 0755 sora sora-admin /usr/local/bin/
   sora --version
   ```

4. **Check the config** against the new binary, which may know new keys or warn about old ones:

   ```sh
   sudo sora-admin --config /etc/sora/config.toml config validate
   ```

5. **Restart:** `sudo systemctl restart sora`. Sora stops gracefully, starts with the new binary, applies the migrations, and only then opens its listeners. Clients are disconnected during the restart and reconnect.
6. **Check** the result ([After the upgrade](#after-the-upgrade)).

While the migrations run, the server answers nobody. Most migrations take seconds. One that builds an index on a large `messages` table can take much longer; Sora logs `Database: migrations are still actively running... please wait` every 30 seconds until it is done. Do not stop it then.

## Upgrading several nodes

When several nodes share one database (backends behind proxies, proxies with a database, API servers), the schema changes for all of them at once, but the binaries change one node at a time. Between the first and the last restart, old and new binaries run side by side against the new schema. This is the mixed-version window.

1. **Read the release notes** for anything about the mixed window or about the order of nodes. Back up PostgreSQL.
2. **Copy the new binaries to every node**, without restarting.
3. **Upgrade one node first.** Its start applies the migrations. Watch its log until `Database: migration complete` and the listeners are up.
4. **Upgrade the other nodes one at a time.** Before you stop a backend that sits behind proxies, drain it:

   ```sh
   sora-admin --config /etc/sora/config.toml backends maintenance on \
     --host backend2.example.com --reason "upgrade" --wait
   sudo systemctl restart sora        # on backend2
   sora-admin --config /etc/sora/config.toml backends maintenance off \
     --host backend2.example.com
   ```

   `--wait` returns once the backend has no sessions and nothing left to upload, so stopping it cuts nobody off and strands no mail. See [Proxy and Routing](Proxy-and-Routing) for how maintenance works.
5. **Keep the window short.** Behaviour that every node has to take part in is only complete once all of them run the new binary.

Sora does not check that the versions in the window fit together. An old binary starts against a newer schema without a warning, because it sees the version as up to date. Whether that is safe depends on the release, which is why the release notes come first.

## Nodes that wait

If several nodes start at the same moment (after a power cut, or because you restarted them together), only one of them applies the migrations. The others log `Database: another instance is currently running migrations. Waiting...` and check the version every 5 seconds.

A waiting node gives up after three times `[database] migration_timeout`. The default is `2m`, so it waits 6 minutes, then logs `timed out waiting for another instance to complete migrations` and exits. Under systemd it is restarted after 5 seconds and waits again, so this usually sorts itself out. If a release has a long migration, raise `migration_timeout` on the other nodes, or upgrade one node first and the others after it has finished.

The node that applies the migrations has no time limit.

## A migration that failed

If a migration stops half-way (an error in the SQL, the connection dropped, the process was killed), the version is marked dirty. The next start stops with:

```
database is in a dirty migration state (version N). Manual intervention required
```

and Sora does not start. `sora-admin migrate version` shows `Dirty state: YES`. To fix it:

1. Stop every Sora node.
2. Read the error in the log, and open `db/migrations/0000NN_*.up.sql` for that version in the source of the release you run. Most migration files run as one transaction, so nothing of a failed one stays. A file with its own `BEGIN` and `COMMIT`, or with `CREATE INDEX CONCURRENTLY`, can leave part of its work behind: check in PostgreSQL which of its statements took effect.
3. Fix the cause, then do one of these:
   - finish the rest of the migration by hand, then mark it done:
     `sora-admin --config ... migrate force N`
   - or undo what it did, then mark the migration before it as the current version:
     `sora-admin --config ... migrate force <previous>`. The numbers have gaps (there is no `000032` and no `000063`), so use the number of the previous file that exists.
4. Start Sora. After forcing the previous version, it applies migration N again.

**A migration that refused on purpose.** Some migrations (000059, 000062, 000070, 000073) check that you prepared a large database by hand, and refuse otherwise. Nothing was changed, but the version is still marked dirty. Do the preparation the file describes, force the previous version, and start again. Never force their own number to get past the check.

**A failed `migrate down`** leaves the version one below, marked dirty. Finish what the `.down.sql` comment asks for, force the number of the migration you were reverting, and run `migrate down` again.

[Database](Database) has more on failed and long migrations.

`migrate force` only sets the version and clears the dirty mark. It runs no SQL, so it is only safe once the schema really is at that version.

## Rolling back

Choose the smallest step that works.

- **The binary only.** Install the old binary and restart. It starts against the newer schema, since it sees the version as up to date. This is enough when the release says the old binary works with the new schema.
- **The binary and the schema.** Stop every node, revert the migrations the new release added, then start the old binary:

  ```sh
  sora-admin --config /etc/sora/config.toml migrate down --limit 2
  ```

  `--limit N` reverts N migrations (one by default). `--all` reverts every migration after the first; it is not a rollback tool, since it removes what every later migration added, data included. The first migration is never reverted. Read each `.down.sql` first: some delete data. For example, reverting `000055` drops the table of backends in maintenance, and reverting `000057` deletes vacation records the older schema cannot hold. Some cannot be undone at all: `000064` and `000065` rewrite METADATA entries for good, reverting `000068` gives the database a new identity when it is applied again, and `000072` refuses while S3 deletes are unresolved. The full list is in [DATABASE.md, Rolling back](https://github.com/migadu/sora/blob/main/docs/DATABASE.md#rolling-back).
- **The backup.** Restore the database backup taken before the upgrade. Mail delivered since the backup is no longer in the database; see [Running in Production](Running-in-Production#backups).

## Message-body deletion during upgrades

Since the release that introduced the per-body lock, deleting message bodies from S3 is **off** until you set `[s3] body_deletion_protocol = "global-hash-v1"`. Older releases locked bodies per account, and an old and a new process must never delete at the same time. When you upgrade from such a release:

1. Stop the old deleters (old backends' cleanup and purge, scheduled `sora-admin` purges and cleanups).
2. Upgrade every backend and every `sora-admin` that imports, restores or rekeys, with deletion still paused.
3. Once nothing old can run again, set `body_deletion_protocol = "global-hash-v1"` everywhere and restart.

While deletion is paused, mail keeps flowing and nothing is lost, but nothing is removed either, and S3 grows. Roll back the same way: pause deletion everywhere first. The exact steps are in [OPERATIONS.md, Message-body deletion](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion), and what the switch does is on [Mail Storage](Mail-Storage#turning-on-deletion).

## Changing hosts during an upgrade

Each backend keeps the mail it accepted on its own disk until it is in S3, under its instance ID: `[uploader] instance_id`, or the hostname when that is not set. If an upgrade also replaces a host, renames it, or moves Sora into a container with a new hostname, the queued uploads of the old name are stranded and eventually deleted with their messages.

Drain such a node before the change: stop mail reaching it (backend maintenance, or stop the MTA's deliveries), wait until `sora-admin uploader status` shows no pending uploads for it, then stop it. Or set `[uploader] instance_id` to a fixed name that survives the change. See [Running in Production](Running-in-Production#node-names).

## After the upgrade

- `sora --version` shows the new version, and so does the `SORA application starting` line in the log.
- The log has `Database: migration complete version=N` (on the node that migrated) or `Database: migrations are up to date`.
- `sora-admin --config ... migrate version` shows the new version and `Dirty state: no`.
- Every listener logged its `... listening` line.
- `sora-admin --config ... health status` shows the database and S3 healthy.
- `sora-admin --config ... uploader status` shows the upload queue draining, not growing.
- On proxied setups, `sora-admin --config ... backends status` shows no backend left in maintenance by mistake.
