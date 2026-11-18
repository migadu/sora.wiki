This page covers the five config sections that decide how Sora stores mail: `[s3]` for the bucket, `[uploader]` for the queue that moves new mail to S3, `[local_cache]` for the cache on each backend, `[cleanup]` for deletion and retention, and `[metadata]` for the limits of IMAP METADATA. It is for operators setting up or tuning backends. How these parts work is explained on [Mail Storage](Mail-Storage); the full reference is [STORAGE.md](https://github.com/migadu/sora/blob/main/docs/STORAGE.md#16-configuration-reference).

## Before you start

- These sections matter only on **backends**: nodes that run an `imap`, `pop3` or `lmtp` server. A node with a User API also reads `[s3]`, to serve message bodies. Proxies ignore them.
- They are global: they apply to the whole node, not to one `[[server]]` block.
- They are read at startup. **Restart `sora` after you change them.** A SIGHUP does not apply them.
- `sora-admin` reads the same file. It needs `[s3]` for purges, imports and checks, `[uploader]` for the upload queue commands, and `[local_cache]` for the cache commands.
- Durations are written like `"30s"`, `"12h"` or `"14d"`. Sizes are written like `"5mb"` or `"20gb"` (1024-based). See [Configuration Overview](Configuration-Overview).

## A working example

A backend with its staging directory and cache on a persistent disk:

```toml
[s3]
endpoint = "s3.example.com"
access_key = "AKIAEXAMPLE"
secret_key = "change-me"
bucket = "sora-mail"
body_deletion_protocol = "global-hash-v1"   # a new installation; see below

[uploader]
path = "/var/lib/sora/uploads"
max_staging_size = "50gb"

[local_cache]
path = "/var/lib/sora/cache"
capacity = "20gb"

[cleanup]
grace_period = "14d"
```

Everything not shown keeps its default. `[metadata]` can be left out entirely.

## `[s3]`

Where message bodies are stored. Every backend, and every node with a User API, must have the endpoint and the bucket, or `sora` refuses to start. All backends of one deployment use the same bucket.

```toml
[s3]
endpoint = "s3.example.com"
access_key = "AKIAEXAMPLE"
secret_key = "change-me"
bucket = "sora-mail"
timeout = "30s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `endpoint` | string | none, required | The S3 endpoint: `host`, `host:port`, or a URL starting with `http://` or `https://`. |
| `bucket` | string | none, required | The bucket for message bodies. Sora does not create it. |
| `access_key` | string | none | Access key ID. Set it together with `secret_key`, or leave both out to use the AWS default credentials (environment, credentials file, instance role). |
| `secret_key` | string | none | Secret access key. |
| `region` | string | from the AWS environment, else `"us-east-1"` | The region requests are signed for. |
| `body_deletion_protocol` | string | `"paused"` | Whether Sora may delete message bodies. `"paused"` keeps everything; `"global-hash-v1"` turns deletion on. |
| `disable_tls` | bool | `false` | Use `http://` when `endpoint` has no scheme. Ignored when it has one. |
| `timeout` | duration | `"30s"` | Limit for one S3 request, including the transfer of the body. |
| `encrypt` | bool | `false` | Encrypt bodies before they leave Sora (AES-256-GCM). |
| `encryption_key` | string | none | The key: 64 hex characters. Required with `encrypt = true`. |
| `debug` | bool | `false` | Log every S3 request and response. Very verbose. |

**Advice**

- **Create the bucket first.** Sora does not create it and does not check it at startup. A wrong name or key shows up as failing uploads (`Uploader: Upload or finalize failed`) and a failing `s3_storage` health check.
- **Permissions.** The keys must be able to list the bucket, and get, put, copy and delete objects.
- **Addressing.** Sora always uses path-style URLs (`https://s3.example.com/sora-mail/<key>`). Set `region` if your provider checks it.
- **Credentials.** Without `access_key` and `secret_key`, Sora looks for credentials the way AWS tools do, once at startup, and stops with `no S3 credentials` if it finds none.
- **`body_deletion_protocol`.** Deletion of message bodies is off until you set `"global-hash-v1"`. While it is off nothing is removed: expunged mail, deleted folders and deleted accounts stay, and S3 grows. On a new installation, set it before the first start. When you upgrade from a release that locked bodies per account, follow [OPERATIONS.md, Message-body deletion](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion) first. See [Mail Storage](Mail-Storage#turning-on-deletion).
- **A local MinIO** for testing: `endpoint = "localhost:9000"` with `disable_tls = true`, or `endpoint = "http://localhost:9000"`.
- **`timeout`.** Raise it if large messages time out on a slow link. It also limits how long an IMAP client waits for one message body, retries included.
- **Encryption.** Decide before you store mail. There is one key, no rotation, and no way to convert existing objects: turning encryption on or off, or changing the key, makes every body already stored unreadable. Generate the key with `openssl rand -hex 32` and back it up apart from the bucket. The staging directory and the cache on local disk are not encrypted. See [Mail Storage](Mail-Storage#encryption).

## `[uploader]`

New mail is written to a local **staging directory** first and uploaded to S3 in the background. This section sets where that directory is and how the upload worker behaves.

```toml
[uploader]
path = "/var/lib/sora/uploads"
max_staging_size = "50gb"
# instance_id = "backend-1"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `path` | string | `"/var/spool/sora/uploads"` | The staging directory. Holds the only copy of mail until it reaches S3. |
| `max_staging_size` | size | no limit | The most bytes of mail this node may hold waiting for upload. Above it, LMTP answers `452 4.3.1` and APPEND answers `NO [UNAVAILABLE]`. |
| `instance_id` | string | the hostname | This node's name as owner of its queued uploads. |

**Advice**

- **Put `path` on a durable disk.** Never `tmpfs`, and not a `/tmp` that is cleared at boot. Losing this directory loses the mail that was waiting in it. Make its parent directory readable only by the user Sora runs as: files are created readable by everyone (`0644`).
- **Upgrading from an old release** whose default was `/tmp/sora/uploads`: with `path` left at the default, `sora` refuses to start while the old directory still holds mail. Drain it or set `path` to it; see [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#moving-off-the-old-tmpsora-defaults).
- **Use the same filesystem as `[local_cache] path`.** After an upload the file moves into the cache. On one filesystem that is a rename; across filesystems it is a full copy.
- **Set `max_staging_size`** below the free space of that disk. During a long S3 outage the limit makes your mail transfer agent queue the mail, instead of the disk filling up.
- **`instance_id`.** Each `sora` process that shares the database needs a different one, and it must not change between restarts: queued uploads belong to it. Set it when you run two Sora processes on one host, or in containers whose hostname changes. Before you change it on a running node, stop delivering to it and wait until `sora-admin uploader status` shows nothing queued. See [Architecture Overview](Architecture-Overview#node-names).

### Advanced

| Key | Type | Default | What it does |
|---|---|---|---|
| `concurrency` | int | `20` | Uploads in flight at once. |
| `batch_size` | int | `10` | Queued uploads taken from the database per query. Each body is still its own S3 request. |
| `max_attempts` | int | `20` | After this many failures caused by the file itself (missing everywhere, wrong size), the upload is parked and needs `sora-admin uploader resolve`. Outages never count. |
| `retry_interval` | duration | `"30s"` | How long a failed upload waits before it is tried again. Also the first pause when every upload of a round fails; the pause doubles up to 10 minutes. |
| `cleanup_grace_period` | duration | `"1h"` | How old a staging file must be before the cleanup of leftover files may remove it. Keep it longer than any database transaction. |

All five must be positive; `sora` and `sora-admin config validate` refuse zero or a negative value.

Raise `concurrency` if uploads cannot keep up and your S3 provider accepts more parallel requests. With encryption on, every upload in flight holds its message in memory.

## `[local_cache]`

Each backend keeps recently used message bodies on its own disk, so that opening a message does not always cost an S3 request. The cache is disposable: lose it, and Sora fetches the bodies from S3 again.

```toml
[local_cache]
path = "/var/lib/sora/cache"
capacity = "20gb"
max_object_size = "5mb"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `path` | string | `"/var/cache/sora/cache"` | The cache directory. |
| `capacity` | size | `"1gb"` | Total size the cache is kept within. |
| `max_object_size` | size | `"5mb"` | Largest body kept in the cache, after an upload or an S3 read. |
| `purge_interval` | duration | `"12h"` | How often the cache is trimmed to `capacity` and cleaned. Also runs at startup. |

**Advice**

- **`capacity`.** The default of 1 GB is small for a production backend. A larger cache means fewer S3 reads and faster opening of messages. Watch `sora_cache_operations_total` by `result` (hits and misses) to see how well it works.
- **Set `path` explicitly**, on the same filesystem as `[uploader] path`.

### Warmup

When a user logs in over IMAP, Sora can fetch their newest messages into the cache in the background.

| Key | Type | Default | What it does |
|---|---|---|---|
| `enable_warmup` | bool | `true` | Turn warmup on or off. |
| `warmup_mailboxes` | list of strings | `["INBOX"]` | Folders to warm. |
| `warmup_message_count` | int | `50` | Newest messages per folder to fetch. |
| `warmup_async` | bool | `true` | Warm in the background. With `false`, the login waits until warmup is done. |
| `warmup_timeout` | duration | `"5m"` | Longest time one warmup may take. |
| `warmup_interval` | duration | `"24h"` | Shortest time between two warmups of one account. |

Warmup costs one S3 request per message not yet cached. Turn it off if your S3 provider charges heavily for requests and users rarely open old mail on login.

### Advanced

| Key | Type | Default | What it does |
|---|---|---|---|
| `orphan_cleanup_age` | duration | `"30d"` | A cached body of deleted mail is dropped once nobody has read it for this long. |
| `metrics_interval` | duration | `"5m"` | How often the node writes its cache hit and miss counts to the database (shown by `sora-admin cache metrics`). |
| `metrics_retention` | duration | `"30d"` | How long those counts are kept. |

An invalid value in `[local_cache]` is logged as a warning and the default is used. A `purge_interval` or `metrics_interval` of zero or less is refused.

## `[cleanup]`

How long deleted mail stays restorable, how often the cleanup worker runs, and automatic retention. Only one backend runs the cleanup at a time; the others skip their turn.

```toml
[cleanup]
grace_period = "14d"
wake_interval = "1h"
max_age_restriction = ""        # empty: keep mail forever
purge_poll_interval = "30s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `grace_period` | duration | `"14d"` | How long expunged mail and soft-deleted accounts can be restored. |
| `wake_interval` | duration | `"1h"` | How often the cleanup worker runs. At least 1 minute. |
| `max_age_restriction` | duration | none | Expunge every message older than this, in every account. Empty turns it off. |
| `purge_poll_interval` | duration | `"30s"` | How often the purge worker looks for accounts to purge. At least 5 seconds. |

**Advice**

- **`grace_period`** is your safety net against mistakes: the time to restore a deleted message or account. Mail is removed from S3 only after it. It also sets other ages:
  - unuploaded mail is never removed before it is this old;
  - a soft-deleted account is removed after about twice this long.

  `"0"` removes expunged mail at the next cycle, with no way back.
- **`wake_interval`.** One cycle spends at most about 2 minutes deleting from S3. If expunged mail piles up faster than that, shorten the interval.
- **`max_age_restriction`** counts from when Sora stored each copy of a message: a COPY or MOVE starts a new clock. Expunged mail then waits `grace_period`, so mail is gone for good about `max_age_restriction + grace_period` after it arrived. See [Mail Storage](Mail-Storage#retention).

### Advanced

| Key | Type | Default | What it does |
|---|---|---|---|
| `instance_liveness_threshold` | duration | `"7d"` | How long a backend must be silent before the mail still waiting on its disk may be removed. Must be positive. |
| `fts_retention` | duration | none (keep) | How long the search index keeps an entry. See [Search](Search). |
| `health_status_retention` | duration | `"30d"` | Health status rows not updated for this long are deleted. `"0"` keeps them. |

Keep `instance_liveness_threshold` well above the longest time a backend might be down for maintenance. A backend that is only rebooting must never look gone: the mail on its disk exists nowhere else.

An invalid value in `[cleanup]` is logged as a warning and the default is used. A negative `grace_period`, `max_age_restriction`, `fts_retention` or `health_status_retention` is refused.

The removal steps of the cleanup (expired mail, failed uploads, deleted folders and accounts) run only with `[s3] body_deletion_protocol = "global-hash-v1"`. Retention with `max_age_restriction` expunges either way.

## `[metadata]`

Limits for IMAP METADATA (RFC 5464), the small key-value notes that clients attach to folders or to the account. Sora stores them in PostgreSQL. Only the IMAP server uses this section.

```toml
[metadata]
max_entry_size = 65536
max_entries_per_mailbox = 100
max_entries_per_server = 50
max_total_size = 1048576
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `max_entry_size` | int (bytes) | `65536` | Largest single value. |
| `max_entries_per_mailbox` | int | `100` | Most entries on one folder. If `0`, folder entries are limited by `max_entries_per_server` instead. |
| `max_entries_per_server` | int | `50` | Most account-wide entries (the ones a client sets on the empty folder name). |
| `max_total_size` | int (bytes) | `1048576` | Most bytes of values per account, folder and account entries together. |

A `SETMETADATA` command that would break a limit is refused with `NO` and stores nothing. Replacing an entry counts only the change in size, and deleting one frees its place. `0` turns a limit off. If you lower a limit below what an account already uses, the account can still delete, replace and shrink entries. Entry names are case-insensitive.

The defaults suit most clients. Raise them if a client you rely on stores more, for example a webmail that keeps its settings in METADATA.

## Common problems

**`sora` stops with `[s3]: endpoint is required ...` or `[s3]: bucket is required ...`.**
A backend, and a node with a User API, needs `endpoint` and `bucket`.

**`sora` stops with `access_key and secret_key must be set together`, or with `no S3 credentials`.**
Set both keys, or neither and provide credentials the AWS way (environment variables, credentials file, instance role).

**`sora` stops with `encryption_key must be 64 hex characters`.**
`encryption_key` must be exactly 64 hex characters. Generate one with `openssl rand -hex 32`.

**`sora` stops with `invalid body_deletion_protocol`.**
Only `"paused"` and `"global-hash-v1"` are accepted.

**Every upload fails right after setup.**
Look for `Uploader: Upload or finalize failed` in the log. The error names the cause: an unknown bucket, wrong keys, or a missing permission.

**Old messages open as empty or as garbage after a config change.**
`encrypt` or `encryption_key` was changed. Objects written before can only be read with the setting and key they were written with. Change it back.

**After a reboot, recent messages first answer "try again later", then open as empty.**
The staging directory was on a disk the reboot cleared (`tmpfs`, or a `/tmp` emptied at boot), and mail that had not reached S3 yet was lost with it. The uploads are parked after `max_attempts`. Move `[uploader] path` to a persistent disk.
