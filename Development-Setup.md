This page gets a contributor from a fresh clone to a running development server: the tools you need, a local PostgreSQL and S3, building, a small config file, a first account and a first login. It also sets up the test database, so you can run the tests in [Testing Overview](Testing-Overview) right away. If you only want to try Sora out, [Local Try-Out](Setup-Local-Try-Out) is shorter. The reference for building and the code layout is [HACKING.md](https://github.com/migadu/sora/blob/main/docs/HACKING.md).

## What you get

- `sora` and `sora-admin` built from your checkout.
- A PostgreSQL with two databases: `sora_dev` for your dev server and `sora_test_db` for the tests.
- An S3 bucket for message bodies.
- A dev server on `127.0.0.1` with IMAP on port 1143, POP3 on 1110, LMTP on 2424 and ManageSieve on 4190, without TLS.
- One account you can log in with.

## Before you start

You need:

- **Go 1.26 or newer.** `go.mod` says `go 1.26.0`. Check with `go version`.
- **git**.
- **PostgreSQL 14 or newer**, with the `pg_trgm` and `btree_gin` extensions available. Both ship with PostgreSQL's contrib package. The migrations create them.
- **An S3-compatible object store** for your dev server, such as MinIO or Garage. The tests do not need one.
- Optionally **Docker**, for the quick PostgreSQL below.

You do not need a C compiler: Sora and all its dependencies are pure Go.

If you use Nix, the repository has a `flake.nix` with Go, PostgreSQL, Garage, `golangci-lint` and `delve`. Run `nix develop`, or let `direnv` load it (`.envrc` contains `use flake`). Its shell hook also initialises a PostgreSQL data directory under the checkout, sets the `PG*` variables, defines `start_postgres` and `stop_postgres` helpers, and sets up Garage.

## Steps

### 1. Clone and build

```sh
git clone https://github.com/migadu/sora.git
cd sora
make build
./sora -version
./sora-admin version
```

`make build` puts `sora` and `sora-admin` in the repository root. Both are ignored by git. A build from a checkout with local changes reports a version ending in `-dirty`.

### 2. Start PostgreSQL

The tests connect to `localhost:5432` as the user `postgres` **without a password**. Your dev server can use the same. The simplest way is PostgreSQL's official container image with trust authentication:

```sh
docker run -d --name sora-pg -p 5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust postgres:16
```

If you run PostgreSQL yourself, make sure that:

- a role `postgres` exists and may create databases (a superuser is simplest);
- `pg_hba.conf` uses `trust` for TCP connections from `127.0.0.1/32` and `::1/128`.

Trust authentication is for a development machine only. Never use it on a server other people can reach.

### 3. Create the two databases

```sh
createdb -h localhost -U postgres sora_dev
createdb -h localhost -U postgres sora_test_db
```

`sora_dev` is for your dev server. `sora_test_db` is the one the tests use. You do not create any tables: Sora runs its migrations when it starts, and the tests migrate their database when they connect.

Many tests create more databases for themselves, for example `sora_test_db_migrations`, `sora_test_db_uploader` and `sora_test_db_admin`. They connect to the `postgres` database to create them. That is why the role needs permission to create databases.

### 4. Start S3 and create a bucket

Start any S3-compatible server. [Local Try-Out](Setup-Local-Try-Out) shows one way with MinIO. Then create a bucket named `sora-dev`. With the AWS command-line client and MinIO's default credentials, for example:

```sh
AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin \
  aws --endpoint-url http://localhost:9000 s3 mb s3://sora-dev
```

Sora does not create the bucket. If it is missing, the server starts, but uploads fail.

### 5. Write a dev config

Create `config.toml` in the repository root. Git ignores it.

```toml
[logging]
output = "stderr"
format = "console"
level = "debug"

[database.write]
hosts = ["localhost"]
port = 5432
user = "postgres"
name = "sora_dev"

[s3]
endpoint = "localhost:9000"
disable_tls = true
access_key = "minioadmin"
secret_key = "minioadmin"
bucket = "sora-dev"

[uploader]
path = "/tmp/sora-dev/uploads"

[local_cache]
path = "/tmp/sora-dev/cache"

[[server]]
type = "imap"
name = "imap-dev"
addr = "127.0.0.1:1143"

[[server]]
type = "lmtp"
name = "lmtp-dev"
addr = "127.0.0.1:2424"

[[server]]
type = "pop3"
name = "pop3-dev"
addr = "127.0.0.1:1110"

[[server]]
type = "managesieve"
name = "sieve-dev"
addr = "127.0.0.1:4190"
```

Change the `[s3]` values to match your object store. Every `[[server]]` block needs a `type`, a `name` and an `addr`.

A few things this config relies on:

- Without TLS on a listener, Sora allows plaintext logins on it. That is fine on `127.0.0.1`. On a public address Sora logs a warning.
- LMTP accepts deliveries from `127.0.0.1` without any setting.
- Staged uploads go to `[uploader] path` and the body cache to `[local_cache] path`. The defaults are `/var/spool/sora/uploads` and `/var/cache/sora/cache`, which a normal user usually cannot create, so the config above puts both under `/tmp`. A staged upload is the only copy of a message until it reaches S3, so use `/tmp` only on a development machine.

Check the file before you start anything:

```sh
./sora-admin --config config.toml config validate
```

It prints `[OK] Configuration is valid!` and the four listeners. It runs the same checks as the server's start, for example that the servers you configured have a database and an S3 bucket, but it reads only the file: it does not connect to anything.

For more settings, start from `config.toml.example` and read [Configuration Overview](Configuration-Overview).

### 6. Start the server

```sh
./sora -config config.toml
```

`-config` defaults to `config.toml`, so `./sora` alone also works from the repository root. On the first start Sora migrates `sora_dev` and logs `Database: migration complete`. Stop it with Ctrl-C.

To run with the Go race detector, which is a good habit while you develop:

```sh
go build -race -o sora ./cmd/sora && ./sora -config config.toml
```

### 7. Create an account

In a second terminal:

```sh
./sora-admin --config config.toml accounts create --email user@example.com --password devpassword
```

`sora-admin` does not run migrations. If you create the account before the server's first start, run `./sora-admin --config config.toml migrate up` first.

## Check that it works

Log in over IMAP with any client, or by hand with `nc` (or `telnet`):

```sh
nc 127.0.0.1 1143
```

Then type, one line at a time:

```text
a LOGIN user@example.com devpassword
b SELECT INBOX
c LOGOUT
```

Each command should end with a tagged `OK` line: `a OK ...`, `b OK ...`. The first login creates the default mailboxes. In the server's terminal you see a `connected` line and, at the `debug` level, the session's work, each line with the same `session=` value.

To deliver a test message, use any LMTP client on port 2424. For example with `swaks`:

```sh
swaks --server 127.0.0.1 --port 2424 --protocol LMTP --to user@example.com
```

Then `SELECT INBOX` again: the `* N EXISTS` line now counts the new message. Fetching its body needs the upload to S3 to have finished, which takes a moment and fails if the bucket is missing.

## Useful switches while developing

| Setting | Effect |
|---|---|
| `debug = true` in a `[[server]]` block | Writes that listener's protocol exchange to the log, with passwords masked. |
| `[database] debug = true` | Logs every SQL statement and its result. |
| `[s3] debug = true` | Traces every S3 request and response. |
| `[logging] level = "debug"` | Shows debug lines from all packages. |

## Resetting your dev database

`.gitignore` lists `reset-db.sh` and `start-dev.sh`, so a fresh clone does not have them. These commands do the same work. Stop the server first, then:

```sh
dropdb -h localhost -U postgres --if-exists sora_dev
createdb -h localhost -U postgres sora_dev
./sora -config config.toml        # migrates the empty database
```

Messages already uploaded to your bucket stay there. Empty the bucket too if you want a completely clean start.

The test database has its own reset: `make reset-test-db`. See [Testing Overview](Testing-Overview).

## Working on a protocol library at the same time

If your change also needs a change in go-imap, go-pop3, go-managesieve, go-sieve, go-smtp or go-message, check the library out next to Sora and use a Go workspace:

```sh
cd sora
go work init . ../go-imap
go build ./...
```

`go.work` and `go.work.sum` are ignored by git. Before you push, check that Sora also builds without the workspace: `GOWORK=off go build ./...`. [Hacking Overview](Hacking-Overview#a-change-in-one-of-the-protocol-libraries) explains how to bump the version afterwards.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `role "postgres" does not exist` | Your PostgreSQL's superuser has another name, often your login name. | `createuser -h localhost -s postgres` |
| `password authentication failed for user "postgres"` | `pg_hba.conf` asks for a password. | Use `trust` for `127.0.0.1/32` and `::1/128` on your dev machine, then reload PostgreSQL. |
| `database "sora_dev" does not exist` | Step 3 was skipped. | `createdb -h localhost -U postgres sora_dev` |
| The server stops with `server "imap-dev" (imap) needs the database, but it is not configured in [database.write] or [database.read]` | There is no `[database.write]` section. | Add one, as in step 5. |
| The server stops with `bucket is required for mail services (IMAP, LMTP, POP3) and for the User API to serve message bodies` | `[s3] bucket` is empty. | Fill in the `[s3]` section. |
| The server stops with `endpoint is required for mail services ...` | `[s3] endpoint` is empty. | Set it, for example `localhost:9000`. |
| `access_key and secret_key must be set together` | Only one of the two is set. | Set both. Leave both empty only if the AWS default credential chain (environment, `~/.aws`) supplies them. |
| `no S3 credentials: set access_key and secret_key, or provide them through the AWS default credential chain` | Both keys are empty and the AWS chain has none. | Set `access_key` and `secret_key`. |
| The server cannot create `/var/spool/sora/uploads` or `/var/cache/sora/cache` | The default paths need root. | Set `[uploader] path` and `[local_cache] path`, as in step 5. |
| Logins work, but APPEND or delivery fail and the log shows upload errors | The bucket does not exist, or `disable_tls` does not match your S3 server. | Create the bucket. Use `disable_tls = true` for a plain `http` endpoint. |
| `server name is required` or `server address is required` | A `[[server]]` block lacks `name` or `addr`. | Add it, or set `enabled = false` to keep a block without starting it. `config validate` reports this before you start. |
| `sora-admin` fails on a fresh database with a missing table | `sora-admin` does not migrate. | Start `sora` once, or run `./sora-admin --config config.toml migrate up`. |
| `database is in a dirty migration state (version N). Manual intervention required` | A migration failed half-way, often while you edit a new one. | On a dev database, drop and recreate it (see above). Otherwise see [Upgrades and Migrations](Upgrades-and-Migrations). |
| `failed to run migrations: no migration found for version N` | The database was migrated by a branch with a migration your branch does not have. | Recreate the dev database, or use a separate database per branch. |
| The address is already in use | Another program, or an old `sora`, uses the port. | Stop it, or change `addr`. |
