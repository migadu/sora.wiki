This page runs Sora on your own computer, so you can see it work before you deploy it anywhere. You start PostgreSQL and MinIO (a local S3 server) in Docker, build Sora, give it a short `config.toml`, create one account, deliver a test message over LMTP and read it back over IMAP. Everything listens on `127.0.0.1` only and nothing uses TLS, so none of it is meant for other people. For a real server, see [Single Server setup](Setup-Single-Server) and [Running in Production](Running-in-Production).

## What you get

- Sora in your terminal, logging to the screen.
- An IMAP server on `127.0.0.1:1143` and an LMTP server on `127.0.0.1:2424`. LMTP is the protocol a mail transfer agent (such as Postfix) uses to hand messages to Sora; here you play the mail transfer agent yourself.
- Message metadata (accounts, mailboxes, flags) in a PostgreSQL database called `sora`.
- Message bodies in a MinIO bucket called `sora-mail`.
- One account, `alice@example.com`, with one message in its INBOX.

Sora always keeps metadata in PostgreSQL and bodies in S3, even on a laptop. [Architecture Overview](Architecture-Overview) explains why.

## Before you start

- **Go 1.25.0 or later**, **git** and **make**. Sora's `go.mod` asks for Go 1.25.0.
- **Docker**, to run PostgreSQL and MinIO. You can use a PostgreSQL you already have instead; see step 2.
- **Free ports** 5432 (PostgreSQL), 9000 and 9001 (MinIO), 1143 and 2424 (Sora), all on `127.0.0.1`.
- **A way to send LMTP**: [swaks](https://jetmore.org/john/code/swaks/), or Python 3, which has an LMTP client built in.
- **curl**, to read the message over IMAP. Any mail client works too.

## Steps

### 1. Build Sora

```sh
git clone https://github.com/migadu/sora.git
cd sora
make build
```

This creates two programs in the clone: `./sora`, the server, and `./sora-admin`, the tool you use to create accounts and inspect the server.

### 2. Start PostgreSQL

```sh
docker run -d --name sora-pg \
  -e POSTGRES_USER=sora \
  -e POSTGRES_PASSWORD=sora-try-out \
  -e POSTGRES_DB=sora \
  -p 127.0.0.1:5432:5432 \
  postgres:17
```

This creates a user `sora` with the password `sora-try-out` and an empty database `sora` that it owns. Sora creates its tables itself when it starts (step 6). It also installs the two PostgreSQL extensions it needs, `pg_trgm` and `btree_gin`; the official image includes them.

If you would rather use a PostgreSQL you already run, create the user and the database as a PostgreSQL superuser:

```sql
CREATE ROLE sora LOGIN PASSWORD 'sora-try-out';
CREATE DATABASE sora OWNER sora;
```

Use your own names, as here. Do not use the user `postgres` with a database called `sora_mail_db` on `localhost`: Sora reads exactly those three values as "no database configured" and refuses to start (see [Common problems](#common-problems)).

### 3. Start MinIO and create the bucket

```sh
docker run -d --name sora-minio \
  -e MINIO_ROOT_USER=sora-minio \
  -e MINIO_ROOT_PASSWORD=sora-minio-secret \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9001:9001 \
  minio/minio server /data --console-address ":9001"
```

Port 9000 is the S3 API that Sora talks to. Port 9001 is MinIO's web console.

Sora does not create its bucket, so create it now. Open `http://127.0.0.1:9001`, sign in as `sora-minio` with the password `sora-minio-secret`, and create a bucket named `sora-mail`. If you have the MinIO client `mc`, this does the same:

```sh
mc alias set sora-local http://127.0.0.1:9000 sora-minio sora-minio-secret
mc mb sora-local/sora-mail
```

Any other S3-compatible server works as well. Put its address, keys and bucket into `[s3]` in the next step.

### 4. Write `config.toml`

Create `config.toml` in the root of the clone. Git ignores that file name.

```toml
# Sora on a laptop: everything on 127.0.0.1, no TLS.

[database.write]
hosts = ["127.0.0.1"]
port = 5432
user = "sora"
password = "sora-try-out"
name = "sora"

[s3]
endpoint = "127.0.0.1:9000"
disable_tls = true
access_key = "sora-minio"
secret_key = "sora-minio-secret"
bucket = "sora-mail"

[local_cache]
path = "./data/cache"

[uploader]
path = "./data/uploads"

[[server]]
type = "imap"
name = "imap"
addr = "127.0.0.1:1143"

[[server]]
type = "lmtp"
name = "lmtp"
addr = "127.0.0.1:2424"
```

What each part does:

- `[database.write]` is where Sora reads and writes metadata. With no `[database.read]`, it reads from the same server.
- `[s3]` is where Sora keeps message bodies. `disable_tls = true` makes it talk plain HTTP to MinIO. All five keys are required as soon as you run an IMAP, POP3 or LMTP server.
- `[uploader] path` is the spool. A delivered message is written here first, and a background worker copies it to S3. Until that copy is done, this file is the only copy of the message body.
- `[local_cache] path` keeps recently read bodies, so Sora does not fetch them from S3 every time.
- Each `[[server]]` block starts one listener. Every block needs a `type`, a unique `name` and an `addr`.

Both directories under `./data` are created when Sora starts. Without these two settings Sora uses `/tmp/sora/uploads` and `/tmp/sora/cache`.

The IMAP server has no TLS, so Sora allows passwords in plain text on it. It does that on any listener without TLS, and warns when such a listener is on a public address; `127.0.0.1` is not. [Protocol Servers configuration](Config-Protocol-Servers) and [TLS configuration](Config-TLS) cover the real settings.

### 5. Check the file

```sh
./sora-admin --config config.toml config validate
```

It reads the file without connecting to anything and should end with:

```
[OK] Configuration is valid!

Configured servers:
  - imap listening on 127.0.0.1:1143
  - lmtp listening on 127.0.0.1:2424
```

A misspelled key shows up here as a warning about an unknown key.

### 6. Start Sora

```sh
./sora --config config.toml
```

Sora stays in the foreground and logs to the terminal. On the first start it creates its tables in the empty database. Look for these lines (each also has a `time=` field at the start):

```
level=INFO msg="Database: acquired migration leader lock, proceeding with migrations"
level=INFO msg="Database: migration complete" version=...
level=INFO msg="IMAP server listening" name=imap addr=127.0.0.1:1143 tls=false starttls=false ...
level=INFO msg="lmtp server listening" name=lmtp addr=127.0.0.1:2424 tls=false
```

You may also see `Mail hostname is not fully qualified`, if your computer's name has no dot in it. That matters on a real server, not here ([Running in Production](Running-in-Production#node-names)).

Leave Sora running and open a second terminal in the same directory for the next steps. To stop Sora later, press Ctrl-C.

### 7. Create an account

```sh
./sora-admin --config config.toml accounts create \
  --email alice@example.com --password 'alice-try-out'
```

It prints `Successfully created account: alice@example.com`. `sora-admin` writes to the database directly; Sora does not need a restart to see the account. [Admin Tool](Admin-Tool) lists everything else it can do.

### 8. Deliver a message over LMTP

With swaks:

```sh
swaks --protocol LMTP --server 127.0.0.1 --port 2424 \
  --from bob@example.net --to alice@example.com \
  --header "Subject: Hello from LMTP" --body "It works."
```

Or with Python:

```sh
python3 - <<'EOF'
import smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg["From"] = "bob@example.net"
msg["To"] = "alice@example.com"
msg["Subject"] = "Hello from LMTP"
msg.set_content("It works.")

with smtplib.LMTP("127.0.0.1", 2424) as lmtp:
    print(lmtp.send_message(msg))
EOF
```

Python prints `{}`, which means no recipient was refused. In the first terminal, Sora logs `message delivered` with `mailbox=INBOX`.

### 9. Read it over IMAP

List the mailboxes:

```sh
curl --user 'alice@example.com:alice-try-out' 'imap://127.0.0.1:1143/'
```

Search the INBOX, which prints the numbers of the messages in it:

```sh
curl --user 'alice@example.com:alice-try-out' 'imap://127.0.0.1:1143/INBOX?ALL'
```

Fetch the first message:

```sh
curl --user 'alice@example.com:alice-try-out' 'imap://127.0.0.1:1143/INBOX/;MAILINDEX=1'
```

You see the message with its headers, including a `Received:` header that Sora added, and the body `It works.`

To use a mail client instead, add an IMAP account with server `127.0.0.1`, port `1143`, no connection security, normal password, user name `alice@example.com`. There is no SMTP server in this setup, so the client can read but not send.

## Check that it works

You have seen the message come back over IMAP. Two more checks show the storage side:

- **The body reached S3.** In the MinIO console, the `sora-mail` bucket now holds an object under `example.com/alice/`. Sora names each body by its domain, local part and a hash of its content. With `mc`: `mc ls --recursive sora-local/sora-mail`.
- **Nothing is left to upload.** This shows the upload queue, which should be empty a few seconds after the delivery:

  ```sh
  ./sora-admin --config config.toml uploader status
  ```

  Look for `Pending uploads:    0`.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Sora exits with `invalid configuration - database configuration: database is required for configured servers but not configured in [database.write] or [database.read]` | `[database.write]` is missing, or holds exactly `hosts = ["localhost"]`, `user = "postgres"` and `name = "sora_mail_db"`. Sora treats that exact triple as "not configured", whatever the port and password. | Use the config above, or at least another `user` or `name`. |
| Sora logs `Failed to create write pool for host` and exits | PostgreSQL is not reachable, or the user, password or database is wrong. | `docker ps` should list `sora-pg`. If another PostgreSQL already uses port 5432, publish the container on `127.0.0.1:5433:5432` and set `port = 5433`. |
| `sora-admin accounts create` fails with `relation "..." does not exist` | The database has no tables yet. | Start Sora once (step 6), or run `./sora-admin --config config.toml migrate up`. |
| Sora exits with `address already in use` | Another program uses port 1143 or 2424. | Change `addr` in that `[[server]]` block. |
| LMTP answers `550 5.1.1 No such user here` | The account does not exist, or the address is misspelled. | Create the account (step 7). |
| LMTP answers `451 4.4.3 Temporary failure, please try again later` | Sora could not reach the database during delivery. | Read Sora's log in the first terminal. |
| `curl` reports a login failure | Wrong password, or the account does not exist. | Check the password from step 7. |
| `uploader status` shows pending uploads that do not go away | Sora cannot write to the bucket: it does not exist, or the keys are wrong. Sora's log shows the S3 error. | Create the bucket or fix `[s3]`. The uploader retries on its own. The message can still be read meanwhile, from the spool. |
| A warning lists `unknown keys that will be ignored` | A typo in `config.toml`. | Fix the key; step 5 shows it too. |

## Clean up

Stop Sora with Ctrl-C, then remove the containers and the local data:

```sh
docker rm -f sora-pg sora-minio
rm -rf data
```

## Next steps

- [Configuration Overview](Configuration-Overview) explains the config file as a whole.
- [Single Server setup](Setup-Single-Server) runs the same pieces on a real server, with TLS and every protocol.
- [Postfix Delivery setup](Setup-Postfix-Delivery) lets a real mail transfer agent deliver to Sora.
