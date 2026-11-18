This page collects, with their defaults, the keys an operator tunes for logins and abuse protection: `bcrypt_cost`, trusted networks, plaintext logins, master credentials, the login rate limiter, the login cache, connection limits, timeouts, memory and size limits, and the PROXY protocol. They live in different places in the file (top level, `[servers]`, and inside `[[server]]` blocks), so each section says where. The remaining listener keys (`type`, `addr`, capabilities and so on) are on [Protocol Servers configuration](Config-Protocol-Servers). For what the protections do and why, read [Authentication](Authentication) and [Security Features](Security-Features). The full reference is [AUTHENTICATION.md](https://github.com/migadu/sora/blob/main/docs/AUTHENTICATION.md) and [SECURITY.md](https://github.com/migadu/sora/blob/main/docs/SECURITY.md).

## Where the keys go

```toml
bcrypt_cost = 12                      # top level: before any [section]

[servers]
trusted_networks = ["10.20.0.5/32"]   # one list for all listeners

[[server]]                            # one block per listener
type = "imap"
name = "imap"
addr = ":993"
tls = true
max_connections = 2000                # plain keys of the block
max_connections_per_ip = 50

[server.auth_rate_limit]              # tables that belong to the block above
enabled = true

[server.limits]
session_memory_limit = "100mb"

[server.timeouts]
min_bytes_per_minute = 512
```

A `[server.xxx]` table belongs to the `[[server]]` block directly above it. The dotted form works too, inside the block: `auth_rate_limit.enabled = true`, `limits.max_auth_errors = 3`, `timeouts.command_timeout = "10m"`.

Value formats:

- **Durations** are strings such as `"30s"`, `"10m"`, `"2h"`, or whole days such as `"7d"`.
- **Sizes** are strings such as `"16kb"`, `"25mb"`, `"1gb"`, or a plain number of bytes. Units are binary (1 kb = 1024 bytes) and not case-sensitive: `"25MB"` is the same as `"25mb"`.
- **Address lists** take CIDRs (`"10.0.0.0/24"`) or bare IPs (`"10.0.0.5"`, one host).

Unknown keys, and keys set on a server type that never reads them, are ignored with a warning at startup, so check the log (or `sora-admin config validate`) for typos.

## bcrypt_cost

| Key | Type | Default | Meaning |
|---|---|---|---|
| `bcrypt_cost` | integer, top level | `12` | Cost of the bcrypt hashes the server and `sora-admin` write, and the target of the automatic rehash at login. Kept between 10 and 14: a smaller value becomes 10, a larger one 14. |

Read at startup only. Each step up doubles the CPU time of every bcrypt login. See [Authentication](Authentication#the-bcrypt-cost).

## Trusted networks

| Key | Type | Default | Meaning |
|---|---|---|---|
| `[servers] trusted_networks` | list | `[]` | Hosts allowed to pass on a client's address (PROXY protocol, IMAP ID forwarding, XCLIENT), exempt from the per-IP connection limit, and exempt from login rate limiting unless `exempt_networks` is set. Also the hosts allowed to connect to LMTP listeners. |

```toml
[servers]
trusted_networks = ["10.20.0.5/32", "10.20.0.6/32"]
```

When to change it: set it to the addresses of your own proxies and load balancers, and nothing wider. It must not be empty when any listener has `proxy_protocol = true` (Sora refuses to start). An `lmtp_proxy` with an empty list is reported at startup. An empty list on an `lmtp` backend accepts deliveries from localhost and the private ranges. Changes need a restart. Details: [Security Features](Security-Features#who-may-tell-sora-a-clients-address).

## Plaintext logins

In each `[[server]]` block of type `imap`, `pop3`, `managesieve`, `imap_proxy`, `pop3_proxy` or `managesieve_proxy`:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `insecure_auth` | bool | `false` | Allow logins before the connection is encrypted. |

The effective rule is: plaintext logins are allowed when `insecure_auth = true` **or** `tls = false`. So `insecure_auth` only matters on a STARTTLS port (`tls = true`, `tls_use_starttls = true`). Leave it `false`. The TLS keys are on [TLS configuration](Config-TLS).

## Master credentials

In `[[server]]` blocks of type `imap`, `pop3`, `managesieve` and their proxies:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `master_username` | string | empty | Log in as any user with `user@example.com@<master_username>` and `master_password`. Backends and proxies. |
| `master_password` | string | empty | Password for `master_username`. Must be set if `master_username` is, or Sora refuses to start. |
| `master_sasl_username` | string | empty | On a backend: the SASL PLAIN identity that may act as any user. On a proxy: the identity it uses to log in to backends. |
| `master_sasl_password` | string | empty | Password for `master_sasl_username`. Must be set if `master_sasl_username` is. |
| `master_sasl_allowed_networks` | list | `[]` (any source) | Backends only. Source addresses allowed to log in with a master secret, both master SASL and the master username form, checked against the real TCP peer. An invalid entry stops startup. |

Give every backend behind a proxy the same `master_sasl_username` and `master_sasl_password` as the proxy, and set `master_sasl_allowed_networks` to the proxy addresses. The three `master_sasl_*` keys reload on SIGHUP; `master_username` and `master_password` need a restart. See [Authentication](Authentication#master-users).

## Authentication rate limiting

The `auth_rate_limit` table of a `[[server]]` block of type `imap`, `pop3`, `managesieve`, `imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `http_user_api` or `user_api_proxy`. Off by default. Behind a `user_api_proxy`, turn it on on the proxy only.

```toml
[server.auth_rate_limit]
enabled = true
exempt_networks = ["10.20.0.30/32"]   # your webmail
```

With `enabled = true`, a key you leave out or set to `0` gets its default. You cannot turn one tier off, or remove a size cap, with `0`.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | bool | `false` | Turn rate limiting on for this listener. |
| `max_attempts_per_ip_username` | integer | `5` | Tier 1: failures of one login name from one IP before that pair is blocked. |
| `ip_username_block_duration` | duration | `"15m"` | How long a Tier 1 block lasts. |
| `ip_username_window_duration` | duration | `"10m"` | A Tier 1 count is forgotten after this long without a failure. |
| `max_attempts_per_ip` | integer | `50` | Tier 2: failures from one IP, any name, before the IP is blocked. |
| `ip_block_duration` | duration | `"30m"` | How long a Tier 2 block lasts. |
| `ip_window_duration` | duration | `"30m"` | A Tier 2 count is forgotten after this long without a failure. |
| `delay_start_threshold` | integer | `2` | Failures from an IP before its logins are delayed. |
| `initial_delay` | duration | `"1s"` | The first delay. |
| `delay_multiplier` | float | `2.0` | Each further failure multiplies the delay by this. |
| `max_delay` | duration | `"30s"` | The longest delay. |
| `exempt_networks` | list | not set | Addresses never counted, delayed or blocked. Not set: `[servers] trusted_networks` (for `http_user_api`: nobody). `[]`: nobody. An entry that is not an IP or CIDR stops startup. |

When to change them: lower `max_attempts_per_ip` if you see slow, many-account guessing from single addresses; raise it if many users share one address (a university, a mobile carrier) and get blocked together. Raise `max_attempts_per_ip_username` if users with many devices and an old password lock themselves out. Keep `exempt_networks` to hosts you run.

The limiter keeps its counts in memory, per listener. In cluster mode the IMAP, POP3 and ManageSieve proxies also share IP blocks and counts across nodes (`[cluster.rate_limit_sync]`, see [Cluster configuration](Config-Cluster#clusterrate_limit_sync)). The table is read at startup; a reload does not change it.

### Advanced

| Key | Type | Default | Meaning |
|---|---|---|---|
| `max_attempts_per_username` | integer | `10` | Statistics only; shown in the limiter's stats, never blocks. |
| `username_window_duration` | duration | `"60m"` | How long the per-name statistics are kept. |
| `cleanup_interval` | duration | `"5m"` | How often expired entries are removed and the metrics updated. |
| `max_ip_username_entries` | integer | `100000` | Size cap of the Tier 1 table. When full, the entry with the oldest first failure is dropped, preferring entries that are not blocked. |
| `max_ip_entries` | integer | `50000` | Size cap of the Tier 2 table. Making room never removes an active block. |
| `max_username_entries` | integer | `50000` | Size cap of the statistics table. |

## Login cache

Each backend and proxy listener caches recent logins in memory to spare the database. The `lookup_cache` table of a `[[server]]` block tunes it. On a backend:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | bool | `true` | Set `false` to turn the cache off. Keys you leave out of the table keep their defaults. |
| `positive_ttl` | duration | `"5m"` | How long a successful login is kept. |
| `negative_ttl` | duration | `"1m"` | How long a failed login is kept. |
| `max_size` | integer | `10000` | Entries per listener. `0` or less gives 10000. |
| `cleanup_interval` | duration | `"5m"` | How often expired entries are removed. |
| `positive_revalidation_window` | duration | `"30s"` | On a backend, a cached success answers a login only while it is younger than this and only for the same password. |

On a backend, a cached failure never refuses a login, and a different password drops the cached success and asks the database. No cache answers a login until the node has read the credential change feed, and a password or account change drops the account's entries on every node within about 5 seconds ([Authentication](Authentication#password-changes-and-caches)). The User API has no login cache and ignores a `lookup_cache` table, with a warning. The proxies use the same keys with other rules and defaults; see [Proxies and Pools configuration](Config-Proxies-and-Pools). The persistent SQLite cache of the proxies, `[auth_cache]`, is there too.

## Connection limits

In each `[[server]]` block:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `max_connections` | integer | `0` (no limit); `lmtp`: `1000` | Open connections on this listener. On `lmtp`, `0` or less gives 1000. |
| `max_connections_per_ip` | integer | `0` (no limit) | Open connections from one client address. Not applied to trusted networks. With `proxy_protocol = true`, the client the PROXY header names is counted. On the IMAP, POP3 and ManageSieve proxies with `[cluster]`: counted across the cluster. |
| `max_connections_per_user` | integer | `0` (no limit) | Logged-in sessions of one account. On proxies: across the cluster, and only with `[cluster]` enabled (without it, Sora warns and does not apply it). On `imap`, `pop3` and `managesieve` backends: per listener. `lmtp_proxy` ignores it, with a warning. |
| `max_connections_per_user_per_ip` | integer | `0` (no limit) | Logged-in sessions of one account from one address. Same scopes as above. On an `imap` backend behind proxies, the address is the client's real address, as the proxy forwards it. |

Connections over `max_connections` or `max_connections_per_ip` are closed before any greeting. When to set them: on every listener that faces the internet. Size `max_connections_per_ip` for your largest shared address (an office or a carrier gateway), and set per-user limits on the proxies.

`listen_backlog` (TCP accept queue, default 1024) is on [Protocol Servers configuration](Config-Protocol-Servers).

## Timeouts

`auth_idle_timeout` is a plain key of the `[[server]]` block; the others are in its `timeouts` table.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `auth_idle_timeout` | duration | `"2m"` | Idle time allowed before login. On `lmtp_proxy`, idle time allowed per read until the first recipient is accepted, and while message data is relayed. |
| `timeouts.command_timeout` | duration | IMAP and IMAP proxy `"30m"`, POP3 and POP3 proxy `"10m"`, ManageSieve and ManageSieve proxy `"3m"` | Close a connection silent for this long. On `pop3` and `managesieve` backends `"0"` gives the library default (10 or 30 minutes); elsewhere `"0"` turns it off. IMAP values of 35 minutes or more are capped at 35. |
| `timeouts.absolute_session_timeout` | duration | `"24h"`; `lmtp_proxy`: `"5m"` | Close a connection this long after it opened. `"0"` turns it off. |
| `timeouts.min_bytes_per_minute` | integer | `0` (off) | The slow-client guard: close a connection that, for two one-minute windows in a row, sent fewer bytes than this without completing a command. `512` is a good value. IMAP, POP3, ManageSieve and their proxies. |
| `proxy_protocol_timeout` | duration | `"5s"` | Plain key: how long to wait for a PROXY header. |

The `lmtp` backend closes a connection after 5 minutes without data from the client, counted per read (message data included), and allows 2 minutes per write. `command_timeout`, `absolute_session_timeout` and `min_bytes_per_minute` reload on SIGHUP for IMAP, POP3 and ManageSieve listeners and their proxies; `auth_idle_timeout` reloads on the three proxies. Reloaded values apply to connections opened afterwards.

### Advanced: per-command time limits

Hard limits on how long one command may run, in the `timeouts` table. `"0"` turns one off. Keys and defaults:

| Table | Keys and defaults |
|---|---|
| `timeouts.imap_command_timeouts` | `search`, `sort`, `thread`, `multi_search`, `copy`, `move`: `"30s"`; `store`: `"15s"`; `rename`: `"60s"`; `fetch`: `"0"` (none) |
| `timeouts.pop3_command_timeouts` | `stat`, `list`, `uidl`, `dele`: `"10s"`; `retr`, `top`: `"30s"`; `quit`: `"15s"` |
| `timeouts.managesieve_command_timeouts` | `listscripts`, `getscript`, `putscript`, `checkscript`, `setactive`, `deletescript`, `renamescript`, `havespace`: `"10s"` |
| `timeouts.lmtp_command_timeouts` | `rcpt`: `"10s"`; `data`: `"60s"` |

Logins are never capped this way. See [Protocol Support](Protocol-Support).

## Resource limits

The `limits` table of a `[[server]]` block:

| Key | Type | Default | Applies to | Meaning |
|---|---|---|---|---|
| `session_memory_limit` | size | `"100mb"` | `imap`, `pop3` | Message data one session may hold. `"0"` for no limit. Keep it above the LMTP `max_message_size` (Sora warns otherwise). Reloads on SIGHUP. |
| `max_auth_errors` | integer | `2` | `imap_proxy`, `pop3_proxy`, `managesieve_proxy` | Protocol errors before login (unknown commands, logins refused without TLS) before the proxy closes the connection. Wrong passwords do not count. `0` or less gives 2. Reloads on SIGHUP. |
| `search_rate_limit_per_min` | integer | `60` | `imap` | Expensive searches per window and account. `0` turns it off. |
| `search_rate_limit_window` | duration | `"1m"` | `imap` | The window. |
| `search_rate_limit_burst` | integer | the per-minute value | `imap` | Searches allowed back to back. |
| `thread_max_messages` | integer | `50000` | `imap` | Most messages one `THREAD` may process. `0` or less gives the default. |

The POP3 backend (4 errors) and the ManageSieve backend (10 errors) have fixed per-connection error limits. The search keys are explained on [Search](Search).

Other per-account limits are documented with their feature: the `FETCH PREVIEW` download limits (`preview_s3_per_min`, default 300; `preview_s3_burst`; `preview_s3_node_per_min`, default 3000; `preview_s3_max_size`) on [Protocol Servers configuration](Config-Protocol-Servers), and the Sieve redirect limits (`redirect_rate_limit`, default 100 per `redirect_rate_window` of 1 hour; `max_redirect_hops`, default 2) on [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing).

## Size limits

Plain keys of the `[[server]]` block:

| Key | Type | Default | Applies to | Meaning |
|---|---|---|---|---|
| `append_limit` | size | `"25mb"` | `imap` | Largest message a client may `APPEND`. `"0"` also gives 25 MiB. Advertised as `APPENDLIMIT`. |
| `max_message_size` | size | `"50mb"` | `lmtp`, `lmtp_proxy` | Largest message delivered. `"0"` also gives 50 MiB. The LMTP proxy advertises it as `SIZE` and refuses a `MAIL` that declares more; the backend enforces its own limit on the data. Reloads on SIGHUP on the backend. |
| `max_script_size` | size | `"16kb"` | `managesieve` | Largest Sieve script. |

## PROXY protocol

Plain keys of the `[[server]]` block, for `imap`, `pop3`, `managesieve`, `lmtp`, `imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `lmtp_proxy`, `http_admin_api`, `http_user_api` and `user_api_proxy`:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `proxy_protocol` | bool | `false` | Require a PROXY header (v1 or v2) on every connection. Connections from outside `trusted_networks` are closed. |
| `proxy_protocol_timeout` | duration | `"5s"` | How long to wait for the header. |

There is no `proxy_protocol_trusted_proxies` key; Sora always uses `trusted_networks`. The proxies' outgoing PROXY headers (`remote_use_proxy_protocol`) are on [Proxies and Pools configuration](Config-Proxies-and-Pools).

## Related keys on other pages

- The metrics endpoint's `allowed_hosts` and `api_key`: [Logging and Metrics configuration](Config-Logging-and-Metrics).
- The Admin API's `api_key` and `allowed_hosts`, and the User API's `jwt_secret`: [HTTP APIs configuration](Config-HTTP-APIs).
- `[s3] encrypt` and `encryption_key`: [Storage configuration](Config-Storage).
- `[auth_cache]` and the proxies' `lookup_cache`: [Proxies and Pools configuration](Config-Proxies-and-Pools).
- `tls`, `tls_use_starttls` and certificates: [TLS configuration](Config-TLS).

## A complete example

A public IMAP proxy and its private backend:

```toml
[servers]
trusted_networks = ["10.20.0.5/32"]          # the proxy

# On the proxy node
[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/certs/fullchain.pem"   # or use a global [tls] section
tls_key_file = "/etc/sora/certs/privkey.pem"
remote_addrs = ["10.20.1.10:143"]
master_sasl_username = "proxyuser"
master_sasl_password = "a-long-random-secret"
max_connections = 5000
max_connections_per_ip = 100

[server.auth_rate_limit]
enabled = true

[server.timeouts]
min_bytes_per_minute = 512

# On the backend node
[[server]]
type = "imap"
name = "imap-backend"
addr = "10.20.1.10:143"
master_sasl_username = "proxyuser"
master_sasl_password = "a-long-random-secret"
master_sasl_allowed_networks = ["10.20.0.5"]

[server.limits]
session_memory_limit = "200mb"
```

The backend listens without TLS on a private address, so plaintext logins are allowed there; only the proxy should be able to reach it. Routing keys such as `remote_addrs` are explained on [Proxies and Pools configuration](Config-Proxies-and-Pools).
