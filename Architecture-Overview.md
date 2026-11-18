This page explains what Sora is made of and how the pieces fit together: the two programs, backend and proxy nodes, where your data lives, and the life of one message from delivery to deletion. Read it before you plan a deployment. The full reference is [ARCHITECTURE.md](https://github.com/migadu/sora/blob/main/docs/ARCHITECTURE.md).

## What Sora is

Sora is a mail server written in Go. It stores mail for many accounts and lets mail clients read it. It speaks:

- **IMAP** and **POP3**, which mail clients use to read mail;
- **LMTP**, the protocol your mail transfer agent (for example Postfix) uses to hand incoming messages to Sora;
- **ManageSieve**, which clients use to upload Sieve filter scripts;
- **HTTP**, with an Admin API for you and a User API for web and mobile apps.

IMAP, POP3, LMTP, ManageSieve and the User API also have a **proxy** version, for spreading users over several servers.

Sora keeps each message in two parts:

- The **metadata** goes into PostgreSQL: the mailbox, UID, flags, sender and subject, MIME structure and size.
- The **body**, the message itself, goes into a bucket on an S3-compatible object store.

Sora does not take outgoing mail from users. It has no SMTP submission service. It sends mail only for Sieve redirects and vacation replies, through a relay you configure (see [Relay and Spam Training](Relay-and-Spam-Training)).

## The two programs

| Program | What it is |
|---|---|
| `sora` | The server. One process runs every listener and background job you configure for that machine. |
| `sora-admin` | The command-line tool. It manages accounts, mailboxes, messages, imports, the upload queue and caches. See [Admin Tool](Admin-Tool). |

Start the server with your config file:

```sh
sora -config /etc/sora/config.toml
sora -version
```

Without `-config`, `sora` looks for `config.toml` in the working directory.

Each listener is a `[[server]]` block in the config file, with a `type`, a unique `name` and an `addr`:

```toml
[[server]]
type = "imap"
name = "imap"
addr = ":143"

[[server]]
type = "lmtp"
name = "lmtp"
addr = "127.0.0.1:24"
```

The types are `imap`, `pop3`, `lmtp`, `managesieve`, their proxies `imap_proxy`, `pop3_proxy`, `lmtp_proxy`, `managesieve_proxy`, the HTTP APIs `http_admin_api`, `http_user_api` and `user_api_proxy`, and `metrics`. See [Configuration Overview](Configuration-Overview).

## Backend and proxy nodes

A **node** is one running `sora` process. What it does depends only on the `[[server]]` blocks in its config.

- A **backend** runs `imap`, `pop3`, `lmtp` and usually `managesieve`. It holds the mail: it writes bodies to S3 and metadata to PostgreSQL, and it runs the storage jobs.
- A **proxy** runs the `*_proxy` types. It checks the login (an LMTP proxy looks up the recipient instead), picks a backend for the user and passes the connection through. It holds no mail and never talks to S3. See [Proxy and Routing](Proxy-and-Routing).

One machine can be both. A small setup is one backend. A larger setup puts proxies in front of several backends that share one PostgreSQL database and one bucket.

```mermaid
flowchart LR
    Client["Mail clients"] -->|"IMAP, POP3, ManageSieve"| Proxy["Proxies (optional)"]
    MTA["Mail transfer agent"] -->|LMTP| Proxy
    Proxy --> Backend["Backends"]
    Client -.->|"direct, without proxies"| Backend
    MTA -.-> Backend
    Backend -->|metadata| PG[("PostgreSQL")]
    Backend -->|"message bodies"| S3[("S3 bucket")]
    Backend --- Disk[("Local disk: upload staging and cache")]
```

What a node needs follows from its listeners:

| The node runs | It needs |
|---|---|
| `imap`, `pop3` or `lmtp` | PostgreSQL, S3, and a local disk for the upload staging directory and the cache. It also runs the storage jobs. |
| `managesieve` or `http_admin_api` | PostgreSQL. |
| `http_user_api` | PostgreSQL, and S3 to serve message bodies. |
| A proxy that checks passwords in the database (no remote lookup, or `lookup_local_users = true` in its remote lookup) | PostgreSQL. |
| Proxies that use remote lookup, or `metrics` | Neither. |

## Where your data lives

| Data | Where |
|---|---|
| Accounts, addresses, passwords, mailboxes, flags, Sieve scripts, search index | PostgreSQL |
| Message bodies | The S3 bucket |
| Bodies that are not in S3 yet | The local disk of the node that accepted them (`[uploader] path`) |
| Recently used bodies | Each node's local cache (`[local_cache] path`) |
| Outgoing redirects and vacation replies | A disk queue (`[relay.queue] path`) |
| Which logins changed recently (so every node drops its cached logins) | PostgreSQL |
| Login rate limits | Memory; proxies share them between nodes by the gossip cluster |
| Per-user and per-IP connection counts on proxies, routing affinity | Memory, shared between nodes by the gossip cluster |

Two places hold data you cannot get back if you lose them: PostgreSQL and the bucket. The staging directory holds the only copy of mail that has not reached S3 yet, usually for a few seconds. The cache can always be rebuilt. See [Mail Storage](Mail-Storage#what-to-back-up).

The defaults for the staging directory and the cache, `/var/spool/sora/uploads` and `/var/cache/sora/cache`, survive a reboot as long as those directories exist and Sora's user can write to them. Never put the staging directory on `tmpfs` or under a `/tmp` that is cleared at boot.

## One message's life

### Delivery

Your mail transfer agent delivers a message over LMTP:

1. At `RCPT TO`, Sora finds the account behind the address. An unknown address is refused.
2. Sora reads the message, adds a `Received:` and a `Delivered-To:` header, and runs Sieve filters (see [Sieve and Vacation](Sieve-and-Vacation)).
3. It computes a BLAKE3 hash of the final message. This **content hash** names the body from now on.
4. It writes the body to the local staging directory and syncs it to disk.
5. In one PostgreSQL transaction, it inserts the message and a "pending upload" record.
6. It answers `250`. The message is in the mailbox.

Sora does **not** wait for S3 before it answers. That keeps delivery fast, and keeps it working while S3 is slow or down.

```mermaid
sequenceDiagram
    participant MTA as Mail transfer agent
    participant S as Sora (LMTP)
    participant D as Local disk
    participant PG as PostgreSQL
    participant S3 as S3 bucket
    MTA->>S: message
    S->>D: write body
    S->>PG: insert message + pending upload
    S-->>MTA: 250 OK
    S->>S3: upload in the background
    S->>PG: mark uploaded
```

IMAP APPEND, when a client saves a draft or a sent message, takes the same path.

### Upload to S3

A background **upload worker** on each node sends that node's queued bodies to S3, usually within seconds. It writes the body under the key `<domain>/<localpart>/<content hash>` of the account's primary address, marks the message uploaded, and moves the local file into the node's cache.

Only the node that accepted a message can upload it, because the body is a file on its disk. If S3 is down, the worker waits and tries again, longer each time, and catches up by itself when S3 is back. See [Mail Storage](Mail-Storage#when-s3-is-down).

### Reading

Most of what a client asks for comes from PostgreSQL alone: message lists, flags, sizes, structure and search results. When the client opens a message, Sora reads the body from:

1. the node's local cache,
2. otherwise S3 (and keeps a copy in the cache).

A body that has not been uploaded yet is read from the staging file on the node that accepted it.

If a body cannot be read right now (S3 is unreachable, or the body is still waiting on another node), IMAP answers `NO [UNAVAILABLE]` and the client tries again later.

### Changing

Flags and keywords live in PostgreSQL only. A COPY or MOVE inside one account adds message rows that point at the same body: nothing new goes to S3. A COPY or MOVE into another account's shared folder copies the body under the owner's address, at most 1000 different bodies per command.

### Deleting

Deletion has two steps, so a mistake can be undone:

1. **Expunge.** When a client expunges a message, Sora marks it deleted. Clients stop seeing it, but you can still restore it with `sora-admin messages restore`.
2. **Removal.** A **cleanup worker** runs every hour. When a body has been expunged for longer than the **grace period** (14 days by default) and nothing else in the account uses it, the worker deletes it from S3 and removes the rows.

Removal is **off by default**: nothing is deleted from S3 until you set `[s3] body_deletion_protocol = "global-hash-v1"`. Sora records every S3 delete in the database before it sends it, and keeps a body whose delete had an unknown outcome quarantined until you check it. See [Mail Storage](Mail-Storage#turning-on-deletion).

You can also have old mail expunged automatically with `max_age_restriction`. Accounts are deleted with a grace period too, or purged at once. See [Mail Storage](Mail-Storage#deleting-mail).

## Background work

Each backend runs these jobs besides its listeners:

| Job | What it does | How often |
|---|---|---|
| Upload worker | Sends this node's queued bodies to S3 | Every 10 seconds, and at once for each new message |
| Cleanup worker | Removes expunged mail after the grace period, applies retention, finishes deleted accounts | Every hour by default; only one node works at a time |
| Purge worker | Deletes accounts an operator asked to purge now | Every 30 seconds by default |
| Search indexing | Builds the full-text search index (see [Search](Search)) | Every 30 seconds |
| Cache purge | Keeps the cache to its size and drops long-unused files of deleted mail | Every 12 hours by default |

Every node also runs health checks and, with a database, a metrics collector and the **credential change** reader: every 5 seconds it reads which passwords, addresses and accounts changed, and drops cached logins (and, for deleted accounts, open sessions) on that node. See [Monitoring](Monitoring) and [Authentication](Authentication).

## Node names

Each node has three names, and they do different jobs:

- The **mail hostname** is the machine's own hostname. Sora puts it in protocol greetings and in the `Received:` header of every delivery. Give the machine a fully qualified name; Sora warns at startup if it has none.
- The **instance ID** is `[uploader] instance_id`, or the hostname when that is not set. It names the owner of the node's queued uploads.
- The **cluster node ID** is `[cluster] node_id`, the node's name in the gossip cluster (see [Clustering](Clustering)).

The instance ID needs care. Queued uploads belong to the instance ID that queued them. Each `sora` process that shares the database needs its own, and it must stay the same across restarts. If you run Sora in containers whose hostname changes on every start, set `[uploader] instance_id` yourself. To rename a node, first stop delivering to it and wait until `sora-admin uploader status` shows nothing queued for it.

## When something fails

| What fails | What users notice | What Sora does |
|---|---|---|
| S3 | New mail still arrives. Some older messages answer "try again later". | Queues bodies on local disk, uploads them when S3 is back. |
| PostgreSQL | Logins and delivery fail temporarily. Your mail transfer agent keeps the mail and retries. | Retries and reconnects. See [Database](Database). |
| One backend | Proxies can route new connections elsewhere (see [Proxy and Routing](Proxy-and-Routing)). | Uploaded mail is readable from every backend. Mail still waiting on the lost node's disk is unreadable until it returns. |
| The staging disk fills | Delivery is deferred with `452`; the mail transfer agent retries. | Nothing is lost. Set `[uploader] max_staging_size` to stop before the disk is full. |

## Where to go next

- [Mail Storage](Mail-Storage): uploads, the cache, deletion, retention, backups.
- [Storage configuration](Config-Storage): the `[s3]`, `[local_cache]`, `[uploader]`, `[cleanup]` and `[metadata]` settings.
- [Proxy and Routing](Proxy-and-Routing): how proxies pick a backend.
- [Single Server setup](Setup-Single-Server) and [Proxy and Backends setup](Setup-Proxy-and-Backends): working setups.
