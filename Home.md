This wiki explains what Sora is, how it works, and how to configure, run and change it. It is for people who run Sora for their users and for people who work on its code. The reference documents live in the repository's [docs/](https://github.com/migadu/sora/tree/main/docs) directory, and the pages here link to them for the full detail.

## What Sora is

Sora is a mail server written in Go. It stores mail for many accounts and lets mail clients read it.

- **Mail clients** read mail over **IMAP** (IMAP4rev1 and IMAP4rev2) or **POP3**, and manage their filters over **ManageSieve**.
- **Your mail transfer agent**, for example Postfix, hands incoming messages to Sora over **LMTP**. Sora runs each user's Sieve filters as the message arrives.
- **HTTP APIs**: an Admin API for you, to manage accounts and watch the servers, and a User API for web and mobile apps.

Sora splits every message in two. The **metadata** (mailbox, flags, sender, subject, structure) goes into **PostgreSQL**. The **body** goes into an **S3-compatible object store**. Mailboxes do not live on a server's local disk. A server keeps only a cache, and new message bodies for the few seconds until they reach S3.

The same `sora` program can run as a **backend**, which stores mail, or as a **proxy**, which checks logins and sends each user to the right backend. A small setup is one backend. A larger one puts proxies in front of several backends. Nodes can also join a **gossip cluster**, which lets proxies share per-user connection counts, kick users everywhere at once, and keep a user on the same backend.

Sora does not accept outgoing mail from users: it has no SMTP submission service. It sends mail only for Sieve redirects and vacation replies, through a relay server you name.

[Architecture Overview](Architecture-Overview) explains the pieces and follows one message from delivery to deletion.

## What you need

- **Go 1.25.0 or later**, to build Sora.
- **PostgreSQL 14 or later**, with the `pg_trgm` and `btree_gin` extensions. Both ship with PostgreSQL's contrib package. See [Database](Database).
- **An S3-compatible object store** for message bodies, such as MinIO or a cloud provider's S3 service. See [Mail Storage](Mail-Storage).
- **A mail transfer agent**, such as Postfix, to receive mail from the internet and pass it to Sora over LMTP. See [Postfix Delivery](Setup-Postfix-Delivery).
- **Optionally, an SMTP relay**, if you want Sieve redirects and vacation replies to go out. See [Relay and Spam Training](Relay-and-Spam-Training).

## Try it on your computer

[Local Try-Out](Setup-Local-Try-Out) runs everything on your own machine. You start PostgreSQL and MinIO in Docker, build Sora, write a short config file, create one account with `sora-admin`, deliver a test message over LMTP and read it back over IMAP.

## Where to start

- **You are deciding whether Sora fits.** Read [Architecture Overview](Architecture-Overview), then [Mail Storage](Mail-Storage) and [Protocol Support](Protocol-Support).
- **You are setting up one server.** Follow [Single Server](Setup-Single-Server) and [Postfix Delivery](Setup-Postfix-Delivery), then [Running in Production](Running-in-Production).
- **You are moving users from Dovecot.** Follow [Migrate from Dovecot](Setup-Migrate-from-Dovecot).
- **You need more than one server.** Read [Proxy and Routing](Proxy-and-Routing) and [Clustering](Clustering), then follow [Proxy and Backends](Setup-Proxy-and-Backends).
- **You already run Sora.** Start with the [Operating FAQ](Operating-FAQ), [Monitoring](Monitoring) and the [Admin Tool](Admin-Tool).
- **You want to change the code.** Start with the [Hacking Overview](Hacking-Overview) and [Development Setup](Development-Setup).

## Architecture

- [Architecture Overview](Architecture-Overview): what Sora is made of, backend and proxy nodes, and one message's life from delivery to deletion.
- [Mail Storage](Mail-Storage): where mail lives (PostgreSQL, S3, the local cache), uploads, deletion, retention, account purge, and what to back up.
- [Search](Search): how IMAP SEARCH works, what is indexed, what a search costs, and its limits.
- [Database](Database): running PostgreSQL for Sora, read replicas, PgBouncer and migrations.
- [Protocol Support](Protocol-Support): what IMAP, POP3, LMTP and ManageSieve support, and what clients see.
- [Proxy and Routing](Proxy-and-Routing): how a proxy picks a backend, named pools, remote lookup and maintenance mode.
- [Clustering](Clustering): what the gossip cluster shares between nodes, and what it does not.
- [Authentication](Authentication): how logins are checked, password schemes, aliases, master users and login rate limits.
- [Security Features](Security-Features): the protections Sora has and their defaults.
- [Sieve and Vacation](Sieve-and-Vacation): filters, vacation replies, redirects and ManageSieve.
- [Shared Mailboxes](Shared-Mailboxes): sharing folders between users with ACL rights.
- [Relay and Spam Training](Relay-and-Spam-Training): how redirects and vacation replies leave Sora, the relay queue, and spam training.

## Configuration

- [Configuration Overview](Configuration-Overview): the file as a whole, a minimal working file, `[[server]]` blocks, defaults, checks at startup, and what a reload applies.
- [Database](Config-Database): `[database]` and its write and read endpoints.
- [Storage](Config-Storage): `[s3]`, `[local_cache]`, `[uploader]`, `[cleanup]` and `[metadata]`.
- [Protocol Servers](Config-Protocol-Servers): `[servers]` and the IMAP, POP3, LMTP and ManageSieve listeners.
- [Proxies and Pools](Config-Proxies-and-Pools): the proxy listeners, remote lookup, `[[pool]]`, `[auth_cache]` and `[backend_maintenance]`.
- [Cluster](Config-Cluster): `[cluster]` and its subsections.
- [TLS](Config-TLS): `[tls]`, Let's Encrypt, certificates on each listener, and STARTTLS.
- [Authentication and Limits](Config-Authentication-and-Limits): login rate limits, connection limits, trusted networks, master credentials, and size and memory limits.
- [Sieve, Relay and Sharing](Config-Sieve-Relay-and-Sharing): `[sieve]`, `[relay]`, `[relay.queue]`, `[spam_training]` and `[shared_mailboxes]`.
- [HTTP APIs](Config-HTTP-APIs): the Admin API, User API and User API proxy listeners.
- [Logging and Metrics](Config-Logging-and-Metrics): `[logging]`, the metrics listener, `[admin_cli]` and the remaining top-level keys.

## Common setups

- [Local Try-Out](Setup-Local-Try-Out): Sora on your own computer with PostgreSQL and MinIO in Docker.
- [Single Server](Setup-Single-Server): one host serving IMAP, POP3, LMTP and ManageSieve with TLS.
- [Postfix Delivery](Setup-Postfix-Delivery): Postfix handing mail to Sora over LMTP.
- [Proxy and Backends](Setup-Proxy-and-Backends): proxies in front of several backends.
- [Backend Pools](Setup-Backend-Pools): named groups of backends, chosen per user by a lookup API.
- [Cluster](Setup-Cluster): several nodes in a gossip cluster.
- [Let's Encrypt](Setup-Lets-Encrypt): automatic certificates, on one node and across a cluster.
- [Migrate from Dovecot](Setup-Migrate-from-Dovecot): moving maildirs, UIDs, keywords and Sieve scripts from Dovecot.
- [Running in Production](Running-in-Production): the service files, logs, signals, upgrades, backups and a checklist.

## Operating

- [Operating FAQ](Operating-FAQ): short answers to the questions operators ask most.
- [Upgrades and Migrations](Upgrades-and-Migrations): upgrading nodes, database migrations, and rolling back.
- [Monitoring](Monitoring): the metrics, health checks and log lines worth alerting on.
- [Admin Tool](Admin-Tool): `sora-admin` by task.
- [Admin API](Admin-API): the Admin API by task, with curl examples.
- [User API](User-API): the User API by task, with curl examples.

## Hacking

- [Hacking Overview](Hacking-Overview): a tour of the code, its conventions, and how to send a change.
- [Development Setup](Development-Setup): tools, a local database and S3, building and running a dev server.
- [Testing Overview](Testing-Overview): the test tiers, how to run them, and the test database.
- [Integration Tests](Integration-Tests): the integration suite, writing a test, and reading a failure.
