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
- **The two local paths keep their defaults.** `[uploader] path` (default `/var/spool/sora/uploads`) holds new message bodies until they reach S3, and is their only copy until then. `[local_cache] path` (default `/var/cache/sora/cache`) holds a cache of bodies. Both defaults survive a reboot and are inside the directories the shipped systemd unit lets Sora write to (`/var/spool/sora`, `/var/cache/sora`, `/var/lib/sora`, `/var/log/sora`). Create them before the first start, or set other paths. See [Storage configuration](Config-Storage).
- **No TLS here.** Without `tls = true`, the IMAP listener accepts passwords in plain text. That is fine on a private network behind a Sora proxy, but not on the internet. Sora warns at startup when a plaintext listener is on a public address. See [TLS configuration](Config-TLS).
- **Everything else has defaults.** Message size limits, timeouts, cache size and so on. See the topic pages.

Start it and look for these messages:

| Message | Fields to check |
|---|---|
| `Loaded configuration` | `path` is the file you meant. |
| `Found configured servers` | `count=2` for this file. |
| `IMAP server listening` | `name=imap addr=10.0.0.5:143 tls=false` |
| `lmtp server listening` | `name=lmtp addr=127.0.0.1:24 tls=false` |

Sora logs the first two before logging is set up. It holds them and writes them to the `[logging]` output once that is open, so all four are in the same log.

On its first start against an empty database, Sora creates the schema itself. See [Database](Database). For a complete walk-through with accounts and a mail client, see [Local Try-Out](Setup-Local-Try-Out) and [Single Server setup](Setup-Single-Server).

## Server blocks

Each listener is one `[[server]]` block. Every block needs these three keys:

| Key | Meaning |
|---|---|
| `type` | What the listener serves. |
| `name` | A name, unique in the file. Logs and metrics use it. |
| `addr` | Listen address, such as `":993"` or `"10.0.0.5:143"`. |

A block without one of the three stops startup. To keep a block in the file without starting it, add `enabled = false`: Sora then skips it completely.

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
- Sora connects to the database for those blocks, for `managesieve`, `http_admin_api` and `http_user_api`, and for a proxy that looks users up in the database (no remote lookup, or `lookup_local_users = true`; for `user_api_proxy`, only with `lookup_local_users = true`). An `http_user_api` block also uses `[s3]`, to serve message bodies.
- A node whose only servers are proxies with remote lookup can run without `[database]` and `[s3]`. See [Proxy and Routing](Proxy-and-Routing).

### Files with `[servers.imap]` tables

`[servers]` (plural) holds one key, `trusted_networks`. Some configuration files define listeners as `[servers.imap]` tables with `start = true`. Sora does not read those tables. It warns about their keys as unknown and, finding no `[[server]]` block, refuses to start. Rewrite each as a `[[server]]` block.

## Writing values

- **Durations** are strings such as `"30s"`, `"5m"`, `"2h"` or `"1h30m"`, or whole days such as `"14d"`.
- **Sizes** are strings such as `"512kb"`, `"25mb"`, `"1gb"` or `"1tb"`, in any case (`"25MB"` works too). A plain number is bytes. `"1.5gb"` and `"10m"` are rejected.
- **Booleans** are `true` or `false`, unquoted.
- **Networks** are CIDR blocks or single addresses: `["192.0.2.10/32", "10.0.0.7"]`.

## Defaults

A key you leave out keeps its default. The defaults are listed in [docs/CONFIGURATION.md](https://github.com/migadu/sora/blob/main/docs/CONFIGURATION.md) and on each Config page. Three rules help when you read them:

- A boolean you leave out is `false`, with a few documented exceptions such as `remote_health_checks` and `[relay] smtp_tls`.
- For many numbers, `0` means "use the default", not "off". The pages say where `0` means "no limit".
- A table you write changes only the keys it names. For example, a `[server.lookup_cache]` table that sets one TTL keeps the cache on and the other keys at their defaults.

## Mistakes and how Sora reports them

| Mistake | What happens |
|---|---|
| Misspelt or unknown key | Ignored, with the warning `Configuration file '<path>': unknown key '<key>' will be ignored (a typo or a deprecated setting?)`. The key keeps its default. |
| Same key twice in one table | Warning; Sora uses the first one. |
| Syntax error, wrong type, `yes` instead of `true` | Sora stops, with a hint. |
| Unknown server `type` | Sora stops: `invalid server type '<type>', must be one of: ...` |
| A `[[server]]` block without `type`, `name` or `addr` | Sora stops, for example with `server address is required`. |
| An entry in `trusted_networks` that is not an address or a CIDR block | Sora stops and names the entry. |
| `[relay] type` other than `smtp` or `http` | Sora stops: `unsupported [relay] type ...` |
| `master_username` without `master_password` | Sora stops. An empty master password would let anyone log in as any user. |
| Two blocks with the same `name` or `addr` | Sora stops. |
| `proxy_protocol = true` with an empty `trusted_networks` | Sora stops. |
| `[[pool]]` blocks that do not fit together | Sora stops with a `[[pool]]` error. See [Proxies and Pools configuration](Config-Proxies-and-Pools). |
| A key on a server type that does not use it | Warning: `Server <name> (type: <type>) has '<key>' configured, but ...` |

At startup the file is read before logging is set up. Sora holds these warnings and writes them to the `[logging]` output once it is open, at its level, followed by the errors that stop startup, which are ERROR records there (`msg="Invalid configuration"`). Only a file that cannot be read or parsed, such as one with a syntax error, stops Sora before that: its error goes to standard error, whatever `output` says. Read them after every change: with `output = "stderr"` under systemd, `journalctl -u sora` shows them; with a log file, look in that file.

To check a file without starting the server:

```sh
sora-admin --config /etc/sora/config.toml config validate
```

It runs every check that startup runs, for the parts the node would run (servers, pools, `trusted_networks`, `[s3]`, `[database]`, `[cluster]`, `[tls]` and so on), and prints the warnings that follow from the file alone as `[WARN]` lines. It connects to nothing, so it cannot tell whether the database, S3 or a remote lookup can be reached.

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
| `http_admin_api` | `api_key`, `read_only_api_key`, `allowed_hosts` |
| `http_user_api` | `jwt_secret`, `allowed_origins`, `allowed_hosts` |
| `user_api_proxy` | `jwt_secret`, `allowed_origins` |

Everything else needs a restart:

- Any other key in a `[[server]]` block. Sora logs `Config reload: server settings changed but require restart to take effect` with the keys.
- New, removed, renamed or disabled (`enabled = false`) `[[server]]` blocks, and a changed `type`. Nothing is started or stopped; Sora reports them.
- Every global section. Sora logs one line, `Config reload: global settings changed but require restart to take effect`, with the names of the keys that changed. A change to `trusted_networks` is also logged on its own as a warning.

A reload also runs the startup checks on the new file and logs each problem as an error, so you learn at once if the next restart would fail.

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

## Before you go to production

- Read the startup warnings once with your final file. There should be no unknown keys.
- Make sure `[uploader] path` and `[local_cache] path` (by default under `/var/spool/sora` and `/var/cache/sora`) exist and survive a reboot.
- Use TLS on every listener that faces the internet ([TLS configuration](Config-TLS)).
- Set `[servers] trusted_networks` to your proxies' addresses only ([Authentication and Limits configuration](Config-Authentication-and-Limits)).
- Add a `metrics` server on a private address with `allowed_hosts` ([Logging and Metrics configuration](Config-Logging-and-Metrics#metrics-server)), and set up the alerts on [Monitoring](Monitoring).
- Keep the file readable only by the user Sora runs as: it holds the database password, the S3 keys and API keys.
