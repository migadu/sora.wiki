This page lists the configuration of Sora's proxies: the `[[server]]` keys of the `imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `lmtp_proxy` and `user_api_proxy` types, the `[server.remote_lookup]` and `[server.lookup_cache]` tables inside them, the top-level `[[pool]]` blocks, `[auth_cache]` and `[backend_maintenance]`. It is for operators writing the config of a proxy node. [Proxy and Routing](Proxy-and-Routing) explains how the pieces work together, and the full reference is [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md).

Durations are written as strings like `"30s"`, `"5m"`, `"24h"`, or as whole days (`"7d"`).

## A minimal proxy

```toml
[servers]
trusted_networks = ["10.0.0.30/32"]   # the MTA that delivers to the LMTP proxy

[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_addrs = ["10.0.0.21:143", "10.0.0.22:143"]
remote_use_proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "a-long-random-secret"

[[server]]
type = "lmtp_proxy"
name = "lmtp-proxy"
addr = "10.0.0.10:24"
remote_addrs = ["10.0.0.21:24", "10.0.0.22:24"]
remote_use_proxy_protocol = true
```

The backends must be set up to trust the proxy. That is on the backend side: see [Backend side](#backend-side) below.

## Proxy server keys

These go in a `[[server]]` block whose `type` ends in `_proxy`. Every block needs `type`, `name` and `addr`.

### Backends and routing

| Key | Type | Default | What it does |
|---|---|---|---|
| `remote_addrs` | list | none | The backends: `"host:port"`, `"host"`, `"10.0.0.21"`, `"[2001:db8::21]:143"`. Required unless the file has `[[pool]]` blocks; forbidden when it has them. |
| `remote_port` | integer | none | Port for backends written without one. Required when `[[pool]]` backends have no port. |
| `enable_affinity` | bool | `false` | Use the cluster's affinity map when picking a backend. Has no effect without `[cluster]` and `[cluster.affinity] enabled = true`. |
| `remote_health_checks` | bool | `true` | Mark a backend unhealthy after 3 failed connections in a row, and skip it for a minute. `false` treats every backend as healthy. |
| `remote_dns_refresh` | duration | `"5m"` | How often backend hostnames are re-resolved. `"0"` keeps the startup addresses. |
| `connect_timeout` | duration | `"30s"` | Limit for one connection to a backend, including TLS. Also limits reading the backend greeting and the proxy's own backend login. The IMAP and ManageSieve proxies cap a whole attempt, with its fallbacks, at 4 times this (8 times with implicit TLS). |
| `master_sasl_username` | string | none | The name the proxy logs in to backends with (IMAP, POP3, ManageSieve). Must equal the backends' `master_sasl_username`. |
| `master_sasl_password` | string | none | Its password. Must equal the backends'. Sora refuses to start with a username and no password. |
| `master_username`, `master_password` | string | none | Lets an operator log in as `user@example.com@MASTER` with this password. See [Authentication](Authentication). |

When to change them: `remote_dns_refresh` if your backends change address often (containers) or you want them fixed; `connect_timeout` lower (for example `"5s"`) on a fast private network, so a dead backend is skipped sooner; `remote_health_checks = false` only while debugging.

### Talking to the backends

These keys say how the proxy speaks to backends listed in `remote_addrs`. With `[[pool]]` blocks, each pool has its own copy of them instead.

| Key | Type | Default | What it does |
|---|---|---|---|
| `remote_tls` | bool | `false` | Use TLS to the backends. |
| `remote_tls_use_starttls` | bool | `false` | Connect in plaintext and upgrade with STARTTLS (IMAP, LMTP, ManageSieve) or STLS (POP3) after the greeting. Needs `remote_tls = true`. Not for `user_api_proxy`, which uses TLS from the start. |
| `remote_tls_verify` | bool | **`false`** | Check the backend's certificate. Off unless you set it here; in `[[pool]]` and `[server.remote_lookup]` it is on by default. |
| `remote_tls_ca_file` | path | system roots | CA certificates (PEM) to check backends against. |
| `remote_use_proxy_protocol` | bool | `false` | Send the client's address in a PROXY protocol v2 header. |
| `remote_use_id_command` | bool | `false` | IMAP: send the client's address in an `ID` command. |
| `remote_use_xclient` | bool | `false` | POP3 and LMTP: send the client's address in `XCLIENT`. |
| `remote_use_utf8` | bool | `false` | POP3: advertise `UTF8` and `LANG` before login, and pass a client's `UTF8` on to the backend. Turn on only if every backend is Sora: some Outlook versions abort a download when a backend rejects `UTF8`. |
| `remote_skip_forwarding_with_proxy_protocol` | bool | `false` | IMAP and POP3: leave out the `ID` or `XCLIENT` command on connections that already send a PROXY header. Only when your backends do not need the extra fields those commands carry. Sora warns at startup when it can have no effect. |

Advice: on a private network you trust, plaintext backend connections are common. Across networks you do not control, set `remote_tls = true` and `remote_tls_verify = true`.

### Listener, limits and timeouts

These keys work as on backend servers; [Protocol Servers configuration](Config-Protocol-Servers), [TLS configuration](Config-TLS) and [Authentication and Limits configuration](Config-Authentication-and-Limits) have the details. The defaults for proxies:

| Key | Default |
|---|---|
| `tls`, `tls_cert_file`, `tls_key_file`, `tls_use_starttls`, `tls_default_domain` | off |
| `tls_verify` | `false`. `true` makes the listener demand a client certificate, which mail clients do not send. Leave it off. |
| `insecure_auth` | `false`; plaintext logins are allowed anyway on a listener without TLS |
| `auth_idle_timeout` | `"2m"` before login (LMTP: before the first recipient) |
| `timeouts.command_timeout` | IMAP `"30m"`, POP3 `"10m"`, ManageSieve `"3m"` |
| `timeouts.absolute_session_timeout` | `"24h"`, LMTP `"5m"` |
| `timeouts.min_bytes_per_minute` | `0` (off) |
| `max_connections`, `max_connections_per_ip` | `0` (unlimited) |
| `max_connections_per_user`, `max_connections_per_user_per_ip` | `0`; IMAP, POP3 and ManageSieve proxies only, and only with `[cluster]` ([Cluster configuration](Config-Cluster)). The LMTP and User API proxies ignore them with a warning. |
| `limits.max_auth_errors` | `2`: protocol errors before login (unknown or malformed commands) before the connection is closed. Wrong passwords do not count. |
| `auth_rate_limit` | off. Also on the User API proxy, where it limits every login that passes. |
| `listen_backlog` | `1024` |
| `max_message_size` | LMTP: `"50mb"`, announced as `SIZE`. `0` means the default. |
| `additional_caps` | IMAP: extra capability tokens in the proxy's own greeting and `CAPABILITY` reply, before login. Set them on the backends too: after login the client sees the backend's list. |
| `id_name`, `id_version`, `id_vendor`, `id_support_url` | IMAP: what the proxy answers to `ID` before login. |
| `debug` | `false` |

`proxy_protocol` and `proxy_protocol_timeout` accept a PROXY header from a load balancer in front of the proxy. The load balancer's address must be in `[servers] trusted_networks`.

The LMTP proxy accepts connections only from addresses in `[servers] trusted_networks`: add your MTA there.

### User API proxy

`user_api_proxy` reads only some of the keys above: `addr`, `remote_addrs`, `remote_port`, `enable_affinity`, `remote_tls`, `remote_tls_verify`, `remote_tls_ca_file`, `remote_use_proxy_protocol`, `remote_health_checks`, `remote_dns_refresh`, `connect_timeout`, `max_connections`, `max_connections_per_ip`, `proxy_protocol`, `proxy_protocol_timeout`, `tls`, `tls_cert_file`, `tls_key_file`, `tls_verify`, `tls_default_domain`, `remote_lookup` and `lookup_cache`, plus `jwt_secret`, which it needs to start, `allowed_origins` and `auth_rate_limit`. [HTTP APIs configuration](Config-HTTP-APIs) covers it.

## `[server.remote_lookup]`

The remote lookup is your HTTPS API that checks passwords and says where users live. It belongs to one proxy server block: write it after that block's keys, and repeat it for every proxy that should use it.

```toml
[[server]]
type = "imap_proxy"
name = "imap-proxy"
# ...

[server.remote_lookup]
enabled = true
url = "https://lookup.example.com/sora?email=$email"
auth_token = "a-long-random-token"
timeout = "5s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `false` | Use the API. |
| `url` | string | none | Required. `$email` is replaced by the URL-encoded address; `$ip` by the client's IP address (the address from the PROXY header when the proxy accepts PROXY protocol). Must be `https://` unless the host is `localhost` or loopback. |
| `auth_token` | string | none | Sent as `Authorization: Bearer <token>`. |
| `timeout` | duration | `"5s"` | Limit for the whole request, connecting included. |
| `lookup_local_users` | bool | `false` | When the API answers 404 (or a 3xx, since redirects are not followed), check the user in PostgreSQL. Also makes a proxy-only node connect to PostgreSQL. |
| `user_not_found_response` | string | `"reject"` | LMTP only: `"reject"` answers `550 5.1.1`, `"tempfail"` answers `450 4.1.1` for a recipient the API does not know (when `lookup_local_users` is off). |
| `restrict_to_pool` | bool | `false` | Refuse a `server` answer that is not one of this proxy's backends. Use it when the API could be tampered with. |
| `remote_port` | integer | none | Port for a `server` answer without one. Without it, the proxy uses a port of its own protocol: the proxy block's `remote_port`, or the protocol's standard port. |
| `remote_tls` | bool | `false` | TLS to a pinned `server`. |
| `remote_tls_use_starttls` | bool | `false` | STARTTLS to a pinned `server`. Needs `remote_tls`. |
| `remote_tls_verify` | bool | `true` | Check a pinned `server`'s certificate. |
| `remote_use_proxy_protocol` | bool | `false` | PROXY header to a pinned `server`. |
| `remote_use_id_command` | bool | `false` | IMAP `ID` to a pinned `server`. |
| `remote_use_xclient` | bool | `false` | `XCLIENT` to a pinned `server`. |
| `remote_use_utf8` | bool | `false` | POP3 `UTF8` to a pinned `server`. |
| `remote_skip_forwarding_with_proxy_protocol` | bool | `false` | Leave out `ID` or `XCLIENT` to a pinned `server` that gets a PROXY header. |

The `remote_*` keys here apply only to a backend the API pins with `server`. Users the API puts in a pool use the pool's settings; auth-only users use the proxy block's settings. The User API proxy uses its block's settings for pins too.

Sora refuses to start, and `sora-admin config validate` refuses the file, when the lookup cannot be set up: an `http://` URL to a host other than `localhost`, a URL that does not parse or has `$email` in its host, or a duration it cannot read. This holds with `lookup_local_users` too. Credentials written into the URL are masked in the logs.

### `[server.remote_lookup.circuit_breaker]`

The circuit breaker stops calling an API that keeps failing. While it is open, lookups fail at once.

| Key | Default | What it does |
|---|---|---|
| `failure_ratio` | `0.6` | Share of failed requests that opens the breaker. `0` or less, or more than `1`, means 0.6. |
| `min_requests` | `3` | Requests needed before the ratio counts. `0` or less means 3. |
| `interval` | `"0s"` | Clear the counts this often while closed. `"0s"` keeps them until the state changes. |
| `timeout` | `"30s"` | How long the breaker stays open before it lets requests try again. |
| `max_requests` | `3` | Requests let through while trying again. The first success closes the breaker; a failure opens it. |

Failures are 5xx, 408 and 429 answers, timeouts, connection errors, other non-200 2xx answers and broken 200 answers. A 3xx, 401, 403, 404 or any other 4xx is not a failure. (Other 4xx answers still make the login a temporary failure; they just do not open the breaker, so one client cannot open it for everybody.) With `interval = "0s"`, a long run of successes takes a long run of failures to outweigh; set `interval` (for example `"60s"`) if you want the breaker to react to recent failures only.

### `[server.remote_lookup.transport]`

| Key | Default | What it does |
|---|---|---|
| `max_idle_conns` | `100` | Idle connections kept open in total. |
| `max_idle_conns_per_host` | `100` | Idle connections kept open per host. |
| `max_conns_per_host` | `0` | Connections per host; `0` is unlimited. |
| `idle_conn_timeout` | `"90s"` | How long an idle connection is kept. |
| `dial_timeout` | `"10s"` | TCP connect limit, DNS included. Only matters when shorter than `timeout`. |
| `tls_handshake_timeout` | `"10s"` | TLS handshake limit. Only matters when shorter than `timeout`. |
| `keep_alive` | `"30s"` | TCP keep-alive interval. |
| `expect_continue_timeout` | `"1s"` | Wait for `100 Continue`. |

The defaults suit almost everyone.

## `[server.lookup_cache]`

Each proxy server remembers recent successful logins (and failed ones, keyed to the password tried) in memory. A user who reconnects with the same password within `positive_ttl` needs no API call and no database query.

```toml
[server.lookup_cache]
enabled = true
positive_ttl = "5m"
negative_ttl = "1m"
```

| Key | Default | What it does |
|---|---|---|
| `enabled` | see below | Turn the cache on. |
| `positive_ttl` | `"5m"` | How long a successful login is remembered. Also how long a route change in your API takes to reach a user who keeps logging in. |
| `negative_ttl` | `"1m"` | How long a failed login is remembered. |
| `max_size` | `50000` | Entries per proxy server. The oldest is dropped when full. |
| `cleanup_interval` | `"5m"` | How often expired entries are removed. |
| `positive_revalidation_window` | `"30s"` | A different password on a successful entry younger than this is refused without a check; older, it is checked. |

**The default.** The IMAP, POP3, ManageSieve and LMTP proxies run the cache with the defaults. A table changes only the keys it sets: a table that only changes `positive_ttl` keeps the cache on. The User API proxy's cache is off unless the table says `enabled = true`.

When to change it: lower `positive_ttl` if password and route changes made in your API must apply sooner; raise it to spare a slow API.

## `[[pool]]`

Named backend pools, for proxies that front groups of backends that do not share users. They are top-level blocks, written once per node and used by every proxy server of the node. [Backend Pools setup](Setup-Backend-Pools) shows them in use.

```toml
[[pool]]
name = "pool-a"
backends = ["10.0.1.21", "10.0.1.22"]
default = true
remote_use_proxy_protocol = true

[[pool]]
name = "pool-b"
backends = ["10.0.2.21", "10.0.2.22"]
remote_use_proxy_protocol = true
remote_tls = true
remote_tls_ca_file = "/etc/sora/pool-b-ca.pem"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `name` | string | none | Required, unique, no spaces. Your lookup API answers it as `"pool"`. |
| `backends` | list | none | Required. Hosts or IPs, with or without a port. Without a port each proxy adds its `remote_port`, so one pool serves every protocol. Write IPv6 with a port as `"[2001:db8::21]:143"`; a bare IPv6 address is one host. |
| `default` | bool | `false` | Users without a pool name (auth-only answers, PostgreSQL users) go here. At most one pool. |
| `remote_tls` | bool | `false` | TLS to these backends. |
| `remote_tls_use_starttls` | bool | `false` | Plaintext connect, then STARTTLS. Needs `remote_tls`. The User API proxy uses TLS from the start. |
| `remote_tls_verify` | bool | `true` | Check certificates. |
| `remote_tls_ca_file` | path | system roots | CA certificates (PEM) for these backends. Needs `remote_tls`. Read at startup. |
| `remote_use_proxy_protocol` | bool | `false` | PROXY header with the client's address. |
| `remote_use_id_command` | bool | `false` | IMAP `ID` with the client's address. |
| `remote_use_xclient` | bool | `false` | POP3 and LMTP `XCLIENT`. |
| `remote_use_utf8` | bool | `false` | Pass a POP3 client's `UTF8` on (Sora backends only). |
| `remote_skip_forwarding_with_proxy_protocol` | bool | `false` | Leave out IMAP `ID` and POP3 `XCLIENT` on connections that send a PROXY header. |

A pool inherits nothing from the `[[server]]` blocks. Repeat every backend-leg setting you need in each pool.

Sora refuses to start when:

- a name is missing, repeated or contains spaces, or a pool has no backends;
- a backend appears twice, in one pool or in two (a backend without a port counts as its host on every port);
- `remote_tls_use_starttls` or `remote_tls_ca_file` is set without `remote_tls`;
- two pools say `default = true`;
- any proxy block lists `remote_addrs`;
- a pool backend has no port and a proxy block has no `remote_port`;
- no pool is the default, and a proxy has no enabled `remote_lookup` or sets `lookup_local_users = true`.

Pools are read at startup. Changing them needs a restart.

## `[auth_cache]`

A SQLite file of successful password checks against PostgreSQL. It lets the IMAP, POP3 and ManageSieve proxies answer the flood of logins after a restart without asking PostgreSQL for each. It is used only for logins checked in PostgreSQL (no lookup API, or `lookup_local_users`), and only on a node with a database connection.

```toml
[auth_cache]
enabled = true
path = "/var/lib/sora/auth_cache.db"
max_age = "12h"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `false` | Turn the cache on. |
| `path` | path | `"/var/cache/sora/auth_cache.db"` | The file, or an SQLite `file:` URI. Sora creates a missing directory. It must be a real file, not an in-memory database. |
| `max_age` | duration | `"24h"` | Entries older than this are not used. At most seven days; a longer value is capped. |
| `purge_unused` | duration | `"168h"` | Entries not used for this long are deleted. |
| `cleanup_interval` | duration | `"1h"` | How often old entries are deleted. |

The file holds password hashes; Sora gives it mode `0600`. A corrupt file is deleted and recreated. If it cannot be opened for another reason (permissions, read-only disk), Sora logs `AuthCache: Failed to initialize - continuing without auth cache` and runs without it.

**Password changes.** A password change, credential removal or account deletion in Sora's database removes the account's entries on every node within seconds: each node reads the changes from the database. While a node cannot read them, it does not use the cache. After restoring the database from a backup, delete the auth cache files before letting logins in ([Authentication](Authentication)).

## `[backend_maintenance]`

How proxies honor backends put in maintenance with `sora-admin backends maintenance on`, and when such a backend starts refusing sessions itself. See [Proxy and Routing](Proxy-and-Routing#taking-a-backend-out-of-service).

```toml
[backend_maintenance]
poll_interval = "5s"
kick_rate = 10
refuse_after = "30s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `poll_interval` | duration | `"5s"` | How often each proxy re-reads the maintenance list from PostgreSQL. Must be positive. |
| `kick_rate` | number | `10` | IMAP sessions per second each proxy closes on a backend in maintenance. |
| `refuse_after` | duration | `"30s"` | How long a backend in maintenance keeps accepting new sessions, so the proxies stop routing to it first. `"0"` refuses at once. Keep it well above `poll_interval`. |

Set it on both proxy nodes (`poll_interval`, `kick_rate`) and backend nodes (`refuse_after`). Changes need a restart. Proxies without a database connection do not honor maintenance.

## `[cluster.affinity]`

Affinity and its cache file are configured under `[cluster]`; see [Cluster configuration](Config-Cluster). Two facts that matter for proxies: affinity needs `[cluster]` with `[cluster.affinity] enabled = true`, and a proxy uses it only with `enable_affinity = true` in its block.

## Backend side

A backend behind a proxy needs, in its own config:

```toml
[servers]
trusted_networks = ["10.0.0.10/32"]        # the proxy nodes, nothing else

[[server]]
type = "imap"
name = "imap"
addr = "10.0.0.21:143"
proxy_protocol = true                      # when the proxy sends PROXY headers
master_sasl_username = "proxy"             # same as on the proxy
master_sasl_password = "a-long-random-secret"
master_sasl_allowed_networks = ["10.0.0.10/32"]
```

- `master_sasl_username` and `master_sasl_password` on the `imap`, `pop3` and `managesieve` blocks, equal to the proxy's.
- The proxy addresses in `[servers] trusted_networks`, so the backend believes the client address the proxy sends (PROXY header, `ID` or `XCLIENT`). The same list admits LMTP connections (when it is empty, the LMTP server admits private and loopback addresses).
- `proxy_protocol = true` on each backend block if the proxy sends PROXY headers. The backend then requires the header on every connection, and refuses to start if `trusted_networks` is empty.

## Reloading

On `SIGHUP`, proxies apply only these keys: `limits.max_auth_errors`, `auth_idle_timeout`, `timeouts.command_timeout`, `timeouts.absolute_session_timeout`, `timeouts.min_bytes_per_minute`, `master_sasl_username`, `master_sasl_password` (IMAP, POP3, ManageSieve proxies), `debug` (POP3, ManageSieve), `timeouts.absolute_session_timeout` and `max_message_size` (LMTP proxy), `jwt_secret` and `allowed_origins` (User API proxy). Everything else on this page needs a restart. See [Running in Production](Running-in-Production).
