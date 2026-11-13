This page is about Sora's configuration file as a whole. It shows how Sora finds the file, gives a small file that works for one backend node, and explains `[[server]]` blocks, defaults, the checks Sora runs at startup and what a reload changes. It ends with a map of all sections and the page that covers each. It is for operators who set up or change a Sora node. Every key, with its type and default, is listed in [docs/CONFIGURATION.md](https://github.com/migadu/sora/blob/main/docs/CONFIGURATION.md).

## The configuration file

Sora reads one file in TOML format. You name it on the command line:

```sh
sora -config /etc/sora/config.toml
```

`--config` works too. Without the flag, Sora looks for `config.toml` in its working directory. If that file does not exist, Sora goes on with its built-in defaults, which contain no listener, so it stops with `no servers configured`. If you name a file that does not exist, Sora stops with `configuration file '<path>' not found`.

The shipped service files pass the path for you: `/etc/sora/config.toml` in the systemd unit (`dist/sora.service`) and `/usr/local/etc/sora/config.toml` in the FreeBSD rc script (`dist/sora.rc`). See [Running in Production](Running-in-Production).

Other flags:

| Flag | Effect |
|---|---|
| `-version`, `-v` | Prints `sora version <version> (commit: <commit>, built at: <date>)` and exits. |
| `-h` | Prints the flags and exits. |

The repository has a long commented example, [config.toml.example](https://github.com/migadu/sora/blob/main/config.toml.example). Use it to see what exists, but do not copy it unchanged: it sets many keys to values other than the defaults, and it enables features you may not want (for example `[auth_cache] enabled = true`). Start from the small file below and add what you need.

`sora-admin`, the admin tool, reads the same file. It needs `--config` too. See [Admin Tool](Admin-Tool).

## A minimal backend node

A backend node stores mail. It needs a PostgreSQL database, an S3 bucket for message bodies, and at least one listener. This file serves IMAP to clients and accepts mail from a local mail transfer agent over LMTP:

```toml
[logging]
output = "stderr"
format = "console"
level = "info"

[database.write]
hosts = ["127.0.0.1"]
port = 5432
user = "sora"
password = "change-me"
name = "sora_mail_db"

[s3]
endpoint = "s3.example.com"
access_key = "AKIAEXAMPLE"
secret_key = "change-me-too"
bucket = "sora-mail"

[local_cache]
path = "/var/cache/sora"

[uploader]
path = "/var/spool/sora/uploads"

[[server]]
type = "imap"
name = "imap"
addr = "10.0.0.5:143"

[[server]]
type = "lmtp"
name = "lmtp"
addr = "127.0.0.1:24"
```

Notes on this file:

- **No `[database.read]`.** Without it, reads go to the write database. Add it when you have read replicas: see [Database configuration](Config-Database).
- **Do not leave the database at the built-in values.** If `[database.write]` ends up with exactly `hosts = ["localhost"]`, `user = "postgres"` and `name = "sora_mail_db"`, Sora treats it as "no database", whatever the port and password (that is how proxy-only nodes run). A backend then stops with `database is required for configured servers but not configured in [database.write] or [database.read]`. This file avoids it with `user = "sora"`; changing any one of the three works.
- **Set the two paths.** `[uploader] path` holds new message bodies until they reach S3, and is their only copy until then. The defaults are under `/tmp/sora`, which many systems clear on reboot. The shipped systemd unit also gives Sora a private `/tmp` that is emptied on every restart, and lets it write only to `/var/spool/sora`, `/var/cache/sora` and `/var/log/sora`, which is why this file uses those. See [Storage configuration](Config-Storage).
- **No TLS here.** Without `tls = true`, the IMAP listener accepts passwords in plain text. That is fine on a private network behind a Sora proxy, but not on the internet. Sora warns at startup when a plaintext listener is on a public address. See [TLS configuration](Config-TLS).
- **Everything else has defaults.** Message size limits, timeouts, cache size and so on. See the topic pages.

Start it and look for these messages:

| Message | Fields to check |
|---|---|
| `Loaded configuration` | `path` is the file you meant. |
| `Found configured servers` | `count=2` for this file. |
| `IMAP server listening` | `name=imap addr=10.0.0.5:143 tls=false` |
| `lmtp server listening` | `name=lmtp addr=127.0.0.1:24 tls=false` |

The first two are printed to standard error before logging is set up. The others follow `[logging]`.

On its first start against an empty database, Sora creates the schema itself. See [Database](Database). For a complete walk-through with accounts and a mail client, see [Local Try-Out](Setup-Local-Try-Out) and [Single Server setup](Setup-Single-Server).

## Server blocks

Each listener is one `[[server]]` block. Every block needs these three keys:

| Key | Meaning |
|---|---|
| `type` | What the listener serves. |
| `name` | A name, unique in the file. Logs and metrics use it. |
| `addr` | Listen address, such as `":993"` or `"10.0.0.5:143"`. |

A block without one of the three is skipped silently. Check that the `Found configured servers` count is what you expect.

The types:

| `type` | What it is | Configured on |
|---|---|---|
| `imap`, `pop3`, `lmtp`, `managesieve` | The mail protocols, served from this node's storage | [Protocol Servers configuration](Config-Protocol-Servers) |
| `imap_proxy`, `pop3_proxy`, `lmtp_proxy`, `managesieve_proxy` | The same protocols, forwarded to a backend chosen per user | [Proxies and Pools configuration](Config-Proxies-and-Pools) |
| `http_admin_api`, `http_user_api`, `user_api_proxy` | The HTTP APIs | [HTTP APIs configuration](Config-HTTP-APIs) |
| `metrics` | The Prometheus endpoint | [Logging and Metrics configuration](Config-Logging-and-Metrics) |

You can have several blocks of one type, for example IMAP on port 143 with STARTTLS and on port 993 with implicit TLS:

```toml
[[server]]
type = "imap"
name = "imap-starttls"
addr = ":143"
tls = true
tls_use_starttls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"

[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
```

Some settings of a block are tables of their own. Write them right after the block they belong to, as `[server.limits]`, `[server.timeouts]`, `[server.auth_rate_limit]`, `[server.lookup_cache]` or `[server.remote_lookup]`:

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"

[server.timeouts]
command_timeout = "30m"

[server.limits]
session_memory_limit = "200mb"
```

The server types decide what else runs on the node:

- An `imap`, `pop3` or `lmtp` block makes the node a backend. It starts the S3 client, the local cache, the uploader, the cleaner and the search indexer, and it needs `[s3]` and a database.
- Sora connects to the database only for those blocks, for `http_admin_api` and `http_user_api`, and for a proxy whose remote lookup has `lookup_local_users = true`. Run `managesieve` and proxies that check passwords in the database on a node that also has one of these.
- A node with only proxies can run without `[database]` and `[s3]`. See [Proxy and Routing](Proxy-and-Routing).

### Files with `[servers.imap]` tables

`[servers]` (plural) holds one key, `trusted_networks`. Some configuration files define listeners as `[servers.imap]` tables with `start = true`. Sora does not read those tables. It warns about their keys as unknown and, finding no `[[server]]` block, refuses to start. Rewrite each as a `[[server]]` block.

## Writing values

- **Durations** are strings such as `"30s"`, `"5m"`, `"2h"` or `"1h30m"`. Most keys also take whole days, `"14d"`. A few take Go syntax only, without `d`: the `[server.lookup_cache]` times, the `[server.auth_rate_limit]` durations, `token_duration`, `proxy_protocol_timeout`, and `renew_before` and `sync_interval` in `[tls.letsencrypt]`. Use hours there (`"168h"`).
- **Sizes** are strings such as `"512kb"`, `"25mb"`, `"1gb"`. Write them in lower case: `"25MB"` is rejected. A plain number is bytes. `"1.5gb"` and `"10m"` are rejected.
- **Booleans** are `true` or `false`, unquoted.
- **Networks** are CIDR blocks or single addresses: `["192.0.2.10/32", "10.0.0.7"]`.

## Defaults

A key you leave out keeps its default. The defaults are listed in [docs/CONFIGURATION.md](https://github.com/migadu/sora/blob/main/docs/CONFIGURATION.md) and on each Config page. Three rules help when you read them:

- A boolean you leave out is `false`, with a few documented exceptions such as `remote_health_checks`.
- For many numbers, `0` means "use the default", not "off". The pages say where `0` means "no limit".
- A table you write is used as written. For example, if you add `[server.lookup_cache]` to change one TTL, also write `enabled = true`, or the cache is off.

## Mistakes and how Sora reports them

| Mistake | What happens |
|---|---|
| Misspelt or unknown key | Ignored, with `WARNING: Configuration file '<path>' contains unknown keys that will be ignored:` and the key name. The key keeps its default. |
| Same key twice in one table | Warning; Sora uses the first one. |
| Syntax error, wrong type, `yes` instead of `true` | Sora stops, with a hint. |
| Unknown server `type` | Sora stops: `invalid server type '<type>', must be one of: ...` |
| `master_username` without `master_password` | Sora stops. An empty master password would let anyone log in as any user. |
| Two blocks with the same `name` or `addr` | Sora stops. |
| `proxy_protocol = true` with an empty `trusted_networks` | Sora stops. |
| `[[pool]]` blocks that do not fit together | Sora stops with a `[[pool]]` error. See [Proxies and Pools configuration](Config-Proxies-and-Pools). |
| A key on a server type that does not use it | Warning: `Server <name> (type: <type>) has '<key>' configured, but ...` |

At startup the file is read before logging is set up, so these warnings and errors go to standard error, not to a log file. Read them after every change: under systemd, `journalctl -u sora` shows them.

To check a file without starting the server:

```sh
sora-admin --config /etc/sora/config.toml config validate
```

It parses the file and checks server types, master passwords and duplicate names and addresses. It does not check pools, `trusted_networks`, S3 or the database.

## Reloading

`systemctl reload sora` (or `kill -HUP`) reopens the log file and reads the configuration again. Each running server then takes the few settings it can change at runtime from its own block, matched by `name`. New sessions use the new values; open sessions keep theirs.

| Server type | Reloaded on SIGHUP |
|---|---|
| `imap`, `pop3` | `command_timeout`, `absolute_session_timeout`, `min_bytes_per_minute`, `session_memory_limit`, the `master_sasl_*` keys |
| `managesieve` | `command_timeout`, `absolute_session_timeout`, `min_bytes_per_minute`, `max_script_size`, the `master_sasl_*` keys |
| `lmtp` | `max_message_size` |
| `imap_proxy` | `max_auth_errors`, `auth_idle_timeout`, `command_timeout`, `absolute_session_timeout`, `min_bytes_per_minute`, `master_sasl_username`, `master_sasl_password` |
| `pop3_proxy`, `managesieve_proxy` | as `imap_proxy`, plus `debug` |
| `lmtp_proxy` | `absolute_session_timeout`, `max_message_size` |
| `http_admin_api` | `api_key`, `allowed_hosts` |
| `http_user_api` | `jwt_secret`, `allowed_origins`, `allowed_hosts` |
| `user_api_proxy` | `jwt_secret` |

Everything else needs a restart:

- Any other key in a `[[server]]` block. Sora logs `Config reload: server settings changed but require restart to take effect` with the keys.
- New, removed or renamed `[[server]]` blocks. They are not started or stopped.
- Every global section. For `[logging] level`, `[cleanup]`, `[shared_mailboxes]`, `[sieve]`, `[backend_maintenance]`, `[metadata]` and `trusted_networks`, Sora logs that a restart is needed. For the others (`[database]`, `[s3]`, `[tls]`, `[cluster]`, `[[pool]]` and the rest), it says nothing.

If the new file does not parse, Sora logs `Config reload failed - keeping current config` and changes nothing. The signals and the shutdown order are described in [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md).

## Map of sections

| Section | What it is for | Page |
|---|---|---|
| `bcrypt_cost` (top level) | Cost of new password hashes | [Authentication and Limits configuration](Config-Authentication-and-Limits) |
| `[logging]` | Where logs go | [Logging and Metrics configuration](Config-Logging-and-Metrics#logging) |
| `[database]`, `[database.write]`, `[database.read]` | PostgreSQL | [Database configuration](Config-Database) |
| `[s3]` | Object storage for message bodies | [Storage configuration](Config-Storage) |
| `[local_cache]` | Local cache of message bodies | [Storage configuration](Config-Storage) |
| `[uploader]` | Staging and upload of new bodies | [Storage configuration](Config-Storage) |
| `[cleanup]` | Deletion, retention, account purge | [Storage configuration](Config-Storage) |
| `[metadata]` | IMAP METADATA limits | [Storage configuration](Config-Storage) |
| `[shared_mailboxes]` | Shared folders and ACLs | [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing) |
| `[sieve]` | Sieve extensions and time budget | [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing) |
| `[relay]`, `[relay.queue]` | Outbound mail for redirects and vacation | [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing) |
| `[spam_training]` | Spam filter training | [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing) |
| `[tls]`, `[tls.letsencrypt]` | Shared certificates, Let's Encrypt | [TLS configuration](Config-TLS) |
| `[cluster]` and its sub-tables | Gossip cluster | [Cluster configuration](Config-Cluster) |
| `[auth_cache]` | Login cache on disk for proxies | [Proxies and Pools configuration](Config-Proxies-and-Pools) |
| `[backend_maintenance]` | Draining backends | [Proxies and Pools configuration](Config-Proxies-and-Pools) |
| `[[pool]]` | Named groups of backends | [Proxies and Pools configuration](Config-Proxies-and-Pools) |
| `[servers]` | `trusted_networks` | [Authentication and Limits configuration](Config-Authentication-and-Limits), [Protocol Servers configuration](Config-Protocol-Servers) |
| `[timeout_scheduler]` | Connection timeout checker | [Logging and Metrics configuration](Config-Logging-and-Metrics#timeout-scheduler) |
| `[admin_cli]` | How `sora-admin` reaches the admin API | [Logging and Metrics configuration](Config-Logging-and-Metrics#admin-tool) |
| `[[server]]` mail protocols | `imap`, `pop3`, `lmtp`, `managesieve` | [Protocol Servers configuration](Config-Protocol-Servers) |
| `[[server]]` proxies | `*_proxy`, `[server.remote_lookup]` | [Proxies and Pools configuration](Config-Proxies-and-Pools) |
| `[[server]]` HTTP APIs | `http_admin_api`, `http_user_api`, `user_api_proxy` | [HTTP APIs configuration](Config-HTTP-APIs) |
| `[[server]]` metrics | `metrics` | [Logging and Metrics configuration](Config-Logging-and-Metrics#metrics-server) |
| `[server.limits]`, `[server.timeouts]`, `[server.auth_rate_limit]` | Per-server limits, timeouts and login rate limits | [Authentication and Limits configuration](Config-Authentication-and-Limits), [Protocol Servers configuration](Config-Protocol-Servers) |

## Settings that have no effect

Sora accepts these keys without a warning but does not act on them. Leave them out of new files:

- `[cluster.rate_limit_sync]` `enabled`, `sync_blocks`, `sync_failure_counts`. Login rate limits are counted per node, not shared across the cluster.
- `[cluster.affinity] enabled`. Cluster-wide affinity is on whenever the cluster is.
- `[local_cache] warmup_interval`. A user's cache is warmed at most once every 24 hours.
- `[spam_training] async`. Training is always sent in the background.
- `scheduler_shard_count` in `[server.timeouts]`. Use `[timeout_scheduler] shard_count`.
- `proxy_protocol` and `proxy_protocol_timeout` on the four mail proxies and on `http_admin_api`. These servers read no PROXY header. `proxy_protocol = true` there still needs a non-empty `trusted_networks`.
- `remote_tls_ca_file` in a `[[server]]` block of any proxy except `pop3_proxy`. Set it on a `[[pool]]` instead.
- `supported_extensions` on a `managesieve` backend, which uses `[sieve] enabled_extensions`.

## Before you go to production

- Read the startup warnings once with your final file. There should be no unknown keys.
- Set `[uploader] path` and `[local_cache] path` to directories that survive a reboot.
- Use TLS on every listener that faces the internet ([TLS configuration](Config-TLS)).
- Set `[servers] trusted_networks` to your proxies' addresses only ([Authentication and Limits configuration](Config-Authentication-and-Limits)).
- Add a `metrics` server on a private address with `allowed_hosts` ([Logging and Metrics configuration](Config-Logging-and-Metrics#metrics-server)), and set up the alerts on [Monitoring](Monitoring).
- Keep the file readable only by the user Sora runs as: it holds the database password, the S3 keys and API keys.
