This page explains where Sora keeps mail and what happens to it over time: how a new message gets into S3, how Sora reads it back, what the local cache does, how deletion and retention work, how accounts are deleted, and what you must back up. It is for operators who run Sora. The full reference, with every limit and log line, is [STORAGE.md](https://github.com/migadu/sora/blob/main/docs/STORAGE.md). The settings are on [Storage configuration](Config-Storage).

## The three places

Sora keeps mail in three places:

| Place | What it holds | If you lose it |
|---|---|---|
| **PostgreSQL** | Everything about a message except its body: mailbox, UID, flags, headers for search, structure, size. Also accounts, passwords, Sieve scripts and the search index. | Mail is lost. |
| **The S3 bucket** | Every message body. | Mail is lost. |
| **Local disk on each backend** | The **staging directory** (`[uploader] path`): bodies that are not in S3 yet. The **cache** (`[local_cache] path`): copies of recently used bodies. | Staging: the messages that were waiting there are lost. Cache: nothing. |

In S3, each body is stored under a key built from the account's primary address and the body's content hash:

```
example.com/alice/4c1f…e09a
```

The address is the one the account had when the message was stored. If you change an account's primary address later, old messages stay where they are and are still readable. New messages go under the new address.

Sora does not create the bucket. Create it before you start Sora.

## How a new message reaches S3

When a message arrives over LMTP, or a client saves one with IMAP APPEND:

1. Sora writes the body to the staging directory of the node that received it, and syncs it to disk.
2. In one PostgreSQL transaction, it stores the message and a **pending upload** record.
3. It answers the sender. The message is now in the mailbox.
4. The node's **upload worker** sends the body to S3 in the background, usually within seconds.
5. It marks the message as uploaded, deletes the pending upload record, and moves the staged file into the cache.

Sora never waits for S3 before it accepts a message. Delivery keeps working when S3 is slow or down.

Only the node that received a message can upload it, because the body is a file on its disk. Each node marks its queued uploads with its **instance ID** (`[uploader] instance_id`, or the hostname). Keep that ID unique per `sora` process and the same across restarts. See [Architecture Overview](Architecture-Overview#node-names).

## Reading mail

Most of what a client asks for comes from PostgreSQL: message lists, flags, sizes, structure and search results. When a client opens a message, Sora reads the body from the node's cache, or else from S3 (and then keeps a copy in the cache). A body that has not been uploaded yet is read from the staging file on the node that received it.

If a body cannot be read right now, IMAP answers `NO [UNAVAILABLE]` and the client tries again later. This happens when S3 is unreachable, or when a message arrived moments ago on another backend and is not uploaded yet.

## What deduplication does

Each body is named by its **content hash**, a BLAKE3 hash of the stored bytes. This gives some deduplication, but less than you might expect:

- **Within one account, messages with the same body share one S3 object.** COPY and MOVE never write a new object, and saving the exact same bytes again with APPEND does not either.
- **Accounts do not share objects on purpose.** Every account's bodies are under its own address. The one exception: when an address moves from one account to another, both accounts can end up using the same object. Sora then deletes it only when neither uses it any more.
- **Incoming mail is not deduplicated.** Each delivery gets its own `Received:` header with a unique ID and a timestamp, so two deliveries of the same message are never the same bytes.

Plan your bucket size for one object per delivered message.

## Encryption

Sora can encrypt bodies before it sends them to S3, so the provider only sees ciphertext:

```toml
[s3]
encrypt = true
encryption_key = "..."   # 64 hex characters: openssl rand -hex 32
```

It uses AES-256-GCM. Know these limits before you turn it on:

- **Back up the key apart from the bucket.** Without it every body is unreadable.
- **Decide once.** There is one key, no rotation, and no tool to convert existing objects. Turning encryption on or off, or changing the key, makes the bodies already stored unreadable.
- **Local copies are not encrypted.** The staging directory and the cache hold plaintext. PostgreSQL holds subjects, addresses and the search index in plaintext.

## The local cache

Each backend keeps a cache of message bodies on its own disk, so that opening a message does not always cost an S3 request. Nodes do not share caches.

- **What goes in.** Every body the node uploads or reads from S3 that is no larger than `max_object_size` (5 MB by default).
- **How big it gets.** Sora keeps the cache within `capacity` (1 GB by default) as bodies are added. A purge also runs at startup and then every `purge_interval` (12 hours by default).
- **What goes out.** The least recently used bodies, when the cache is over capacity. Bodies of deleted mail that nobody read for `orphan_cleanup_age` (30 days by default).
- **Warmup.** When a user logs in over IMAP, Sora fetches the newest 50 messages of their INBOX into the cache in the background, at most once every `warmup_interval` (a day by default) per account.

The cache is safe to lose. You can delete its directory while Sora is stopped; it refills from S3. Keep it on the same filesystem as the staging directory, so that a finished upload moves into the cache with a cheap rename instead of a copy.

## Deleting mail

### Expunge and the grace period

Sora deletes mail in two steps, so a mistake can be undone.

1. **Expunge.** A client expunges a message, moves it to another folder, or (in POP3) deletes it and quits. Sora marks the message deleted. Clients no longer see it.
2. **Removal.** The **cleanup worker** runs every `wake_interval` (1 hour by default). Once a body has been expunged for longer than `grace_period` (14 days by default), and no other message of the same account still uses it, the worker deletes the S3 object and then the message rows.

Removal only happens once you turn on message-body deletion; see [Turning on deletion](#turning-on-deletion) below.

| When (defaults) | What happens | Can you undo it? |
|---|---|---|
| Day 0 | The message is expunged and disappears from the folder. | Yes, restore it. |
| Day 14, at the next cleanup cycle | The S3 object and the message rows are deleted. | No. |
| Later | Each node's cached copy is dropped; the search index entry is removed. | No. |

Only one node runs the cleanup at a time. The others skip their turn.

### Restoring deleted messages

Within the grace period you can list and restore expunged messages:

```sh
sora-admin --config /etc/sora/config.toml messages list-deleted --email alice@example.com
sora-admin --config /etc/sora/config.toml messages restore --email alice@example.com ...
```

The Admin API has the same functions (`GET /admin/accounts/{email}/messages/deleted`, `POST /admin/accounts/{email}/messages/restore`). See [Admin Tool](Admin-Tool) and [Admin API](Admin-API) for the options. A restore recreates the folder if it was deleted. The restored message comes back as a new message, with a new UID, so mail clients see it arrive again.

### Deleting a folder

An IMAP `DELETE` of a folder returns at once. The next cleanup cycle expunges the folder's messages and removes it. The bodies then wait the normal grace period. While deletion is off, the folder stays hidden and is removed once you turn deletion on.

### Turning on deletion

Deleting a body from S3 cannot be undone, so Sora is careful about it:

- **One lock per body.** Uploads, copies, restores and deletes of the same body take a lock in PostgreSQL, so a delete can never remove a body that is being written.
- **Every delete is written down first.** Before Sora asks S3 to delete a body, it records the delete in the database. If the answer is lost (a timeout, an S3 error, a crash), the record stays and the body is **quarantined**: nothing uploads, copies or restores it until you check it and clear the record with `sora-admin verify body-deletions --reconcile`.
- **A switch.** Deletion is **off by default**. While it is off, mail is delivered, read and uploaded as usual, but nothing is removed: expunged mail, deleted folders and deleted accounts stay, and purges wait. S3 usage keeps growing.

To turn it on, set this on every backend and in the config `sora-admin` uses, and restart:

```toml
[s3]
body_deletion_protocol = "global-hash-v1"
```

On a new installation you can do this before the first start. If you upgrade from a release that locked bodies per account, first follow the upgrade steps in [OPERATIONS.md, Message-body deletion](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion): old and new versions must never delete at the same time. The design is in [STORAGE.md, How deletions are made safe](https://github.com/migadu/sora/blob/main/docs/STORAGE.md#95-how-deletions-are-made-safe).

## Retention

To delete old mail automatically, set `max_age_restriction`:

```toml
[cleanup]
max_age_restriction = "365d"
```

Each cleanup cycle then expunges every message older than that, in every folder of every account. Some things to know:

- The age counts from when Sora stored that copy. A COPY, a MOVE or a restore creates a new copy, so it starts the clock again. The message's `Date:` header does not matter.
- Expunging works even while deletion is off; only the later removal waits.
- Expunged mail then waits the normal grace period. Mail is gone for good about `max_age_restriction + grace_period` after it arrived.
- One cycle expunges for at most 30 seconds. A large backlog takes several cycles.

The search index has its own retention, `fts_retention`. See [Search](Search).

## When S3 is down

Sora is built to keep working through an S3 outage:

- **Mail keeps arriving.** Bodies wait in the staging directory.
- **Uploads pause.** After a round in which every upload failed, the upload worker waits 30 seconds, then longer each time, up to 10 minutes. The first successful upload ends the pause. Outage errors never count as failed attempts, so nothing is given up because of an outage.
- **Reading.** Bodies in the cache, and bodies still in staging on the same node, can be read. Others answer `NO [UNAVAILABLE]` and clients retry.
- **No mail is lost to the outage.** The cleanup worker does not give up on unuploaded mail while S3 is unhealthy. A delete of expired mail that S3 never received is simply tried again later. One that S3 may have received (it timed out) leaves its bodies quarantined until you check them; see [Turning on deletion](#turning-on-deletion).
- **After an hour**, each node logs `UploaderMonitor: ALERT - pending uploads are not reaching S3` once an hour.

When S3 returns, the queue drains by itself, oldest first.

The one thing to watch is the staging disk. Set `[uploader] max_staging_size` below its free space. When a node reaches the limit, LMTP answers `452 4.3.1 Insufficient system storage`, which makes your mail transfer agent keep the mail and retry later, instead of filling the disk.

## When uploads get stuck

An upload counts as a failed attempt only when something is wrong with the file itself: it is missing and S3 does not have it, or its size is wrong. After `max_attempts` (20 by default) such failures the upload is **parked**: Sora stops trying.

A parked upload needs you:

- On other nodes its messages read as empty.
- After the grace period (14 days after the message arrived) the cleanup worker deletes those messages.

Find and fix parked uploads with:

```sh
sora-admin --config /etc/sora/config.toml uploader status
sora-admin --config /etc/sora/config.toml uploader resolve --dry-run
sora-admin --config /etc/sora/config.toml uploader resolve
```

Run `resolve` **on the node that owns the uploads**. It marks a body as uploaded if S3 already has it, queues it again if the file is still on this node's disk, and deletes the messages only if the body is nowhere.

**A node that is down.** Its queued bodies are unreadable elsewhere until it comes back. If it comes back within `instance_liveness_threshold` (7 days by default) with the same instance ID and staging directory, it uploads them. If it never comes back, its unuploaded messages are deleted once they are older than the grace period and the node has been silent that long. The cleanup worker logs `Cleanup: Upload instance is gone` when this starts.

## Deleting accounts

### Soft delete

```sh
sora-admin --config /etc/sora/config.toml accounts delete --email alice@example.com --confirm
```

or `DELETE /admin/accounts/alice@example.com` on the Admin API.

The account stops working at once: no logins, no new mail (the sender gets `550 No such user here`). Its addresses stay reserved. You can undo it:

```sh
sora-admin --config /etc/sora/config.toml accounts restore --email alice@example.com
```

With the default 14-day grace period:

| When | What happens |
|---|---|
| Day 0 | The account is switched off. Restore brings everything back. |
| Day 14 | Its folders and messages are removed (messages are expunged). Sieve scripts and vacation records go. |
| Day 28 | Its message bodies are deleted from S3. Then the account and its addresses are deleted, and the addresses are free again. |

These stages run only while deletion is on. With deletion off, the account stays switched off and restorable.

### Purge

A purge deletes an account and all its mail now, with no grace period. It cannot be undone.

```sh
# one account
sora-admin --config /etc/sora/config.toml accounts delete --email alice@example.com --confirm --purge

# every account of a domain
sora-admin --config /etc/sora/config.toml accounts purge-domain --domain example.com --confirm
```

or `DELETE /admin/accounts/alice@example.com?purge=true` on the Admin API, which answers `202 Accepted`.

The request switches the account off and marks it. A **purge worker** on any backend picks it up within `purge_poll_interval` (30 seconds by default), or at once when you asked on a backend. If the purge cannot finish (for example because S3 refuses deletes), the account stays switched off and the worker tries again later, waiting up to an hour between tries. The `sora-admin` commands run the purge themselves, so they need the `[s3]` settings in the config.

While deletion is off, an Admin API purge request still switches the account off, but the purge waits; the `sora-admin` purge commands refuse to run.

Watch `sora_account_purge_oldest_pending_seconds`: if it keeps growing, purges are not being finished.

## What to back up

| What | Back it up? |
|---|---|
| PostgreSQL | **Yes.** See [Database](Database). |
| The S3 bucket | **Yes.** Use your provider's replication or versioning, or copy the bucket. |
| `[s3] encryption_key`, if you encrypt | **Yes**, stored apart from the bucket. |
| The config file and TLS keys | Yes. |
| The staging directory | Keep it on durable disk instead. It holds mail for seconds, or for hours during an S3 outage. Do not use `tmpfs`, or a `/tmp` that is cleared at boot (the default is `/var/spool/sora/uploads`). |
| The cache | No. |

PostgreSQL and S3 backups are taken separately. The cleanup worker deletes a body only `grace_period` after it was last expunged, so a database restored to a point within the last grace period still finds all its bodies in the bucket (except those of purged accounts). See [STORAGE.md, What to back up](https://github.com/migadu/sora/blob/main/docs/STORAGE.md#14-what-to-back-up).

## What to watch

| Signal | Healthy | Act when |
|---|---|---|
| `sora_queue_depth{queue_type="s3_upload_failed"}` | 0 | Above 0: parked uploads. Run `sora-admin uploader resolve` on the owning node. |
| `sora_queue_processing_lag_seconds{queue_type="s3_upload"}` | Seconds | Above an hour: this node's uploads are not reaching S3. |
| `sora_queue_depth{queue_type="s3_upload_pending"}` | Small | Growing steadily: uploads are not keeping up. |
| `sora_cache_operations_total{operation="get"}` by `result` | Mostly `hit` | Many misses: the cache may be too small. |
| `sora_account_purge_oldest_pending_seconds` | 0 | Growing: purges are not finishing. |
| Free space on the staging and cache disks | | Running low. |

Example alert rules are in [STORAGE.md, Monitoring](https://github.com/migadu/sora/blob/main/docs/STORAGE.md#15-monitoring). All metrics are on [Monitoring](Monitoring).

## Common problems

**Clients show "message temporarily unavailable" or keep retrying a message.**
The body is not readable from this node right now. Either S3 is unreachable, or the message arrived on another backend and is still waiting to be uploaded there. Check `sora_queue_processing_lag_seconds` on each backend and the `s3_storage` health check. It clears by itself once the upload finishes.

**Some messages open as empty.**
Their body is gone: S3 says the object does not exist, or the upload was parked. Look for `message marked uploaded but missing from S3` in the log, and run `sora-admin uploader status` for parked uploads.

**New mail is deferred with `452 4.3.1 Insufficient system storage`.**
The node reached `[uploader] max_staging_size`, or the staging disk is full or read-only. Usually S3 has been unreachable for a while. Fix S3, or make room; the queue drains by itself.

**`UploaderMonitor: ALERT - pending uploads are not reaching S3`.**
This node has had uploads waiting for over an hour. Look for the `Uploader: Upload or finalize failed` lines before it: they carry the S3 error (wrong credentials, a missing bucket, a provider outage).

**`Cleanup: Upload instance never reported liveness`.**
Queued uploads belong to an instance ID that no running node uses, usually after a hostname change. Start a node with that `[uploader] instance_id` and the old staging directory, and it uploads them.

**Expunged mail is never removed, and the bucket keeps growing.**
Message-body deletion is off. The cleaner logs `Cleanup: message bodies and their candidate rows retained while S3 deletion is paused`. See [Turning on deletion](#turning-on-deletion).

**Uploads, copies or restores of one message keep failing or waiting.**
Its body may be quarantined after a delete with an unknown outcome. List quarantined bodies with `sora-admin verify body-deletions` and resolve them as [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#body-deletions-that-stay-quarantined) describes.

**A deleted account's address cannot be used for a new account.**
`an account with this email is in deletion grace period`: the soft-deleted account still reserves it. Wait until the cleanup worker removes the account, or purge it.
