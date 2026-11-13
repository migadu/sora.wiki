This page covers the three HTTP server types: `http_admin_api` (the Admin API for operators and automation), `http_user_api` (the User API for mail users and their apps) and `user_api_proxy` (a proxy that spreads User API requests over several backends). For each it shows a working block and every key with its default. How to use the APIs is on [Admin API](Admin-API) and [User API](User-API); the full references are [ADMIN_API.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_API.md) and [USER_API.md](https://github.com/migadu/sora/blob/main/docs/USER_API.md).

## How these blocks are read

Each API is a `[[server]]` block in the config file, like the mail servers. See
[Configuration Overview](Configuration-Overview) for the file as a whole.

- `type`, `name` and `addr` are required. A block missing any of them is not started.
- Each type needs its secret: `api_key` for the Admin API, `jwt_secret` for the other two.
  With the secret empty, Sora skips that server and logs a line saying so. With a secret that
  is too short or is a placeholder from `config.toml.example`, Sora refuses to start.
- `http_admin_api` and `http_user_api` need `[database]`; Sora refuses to start without it.
  `user_api_proxy` does not, unless its remote lookup uses `lookup_local_users`.
- A key Sora does not know is ignored, with a warning at start-up that names it.
- Durations: the `token_duration` key and the `[server.lookup_cache]` durations of these
  servers use Go syntax (`"90m"`, `"24h"`, `"168h"`). Days such as `"7d"` are not understood
  there, and the default is used.

On SIGHUP, these keys are applied without a restart:

| Type | Reloaded keys |
|---|---|
| `http_admin_api` | `api_key`, `allowed_hosts` |
| `http_user_api` | `jwt_secret`, `allowed_origins`, `allowed_hosts` |
| `user_api_proxy` | `jwt_secret` |

An empty `api_key` or `jwt_secret` in the reloaded file keeps the old value. A value that
fails the length check is refused, the old one stays in use, and the reload is logged as
failed. For every other changed key, Sora logs that a restart is needed.

## http_admin_api

The Admin API manages accounts, credentials, deleted mail, sessions, ACLs and mail injection,
and reports health and queue state. One key unlocks all of it.

```toml
[[server]]
type = "http_admin_api"
name = "admin-api"
addr = "127.0.0.1:8080"
api_key = "paste-the-output-of-openssl-rand-hex-32"
allowed_hosts = ["127.0.0.1", "10.0.0.0/24"]
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `type` | string | required | `"http_admin_api"`. |
| `name` | string | required | Name in logs. |
| `addr` | string | required | Listen address, such as `":8080"` or `"127.0.0.1:8080"`. |
| `api_key` | string | none | Bearer token for every request. At least 16 characters. Empty: the server is skipped. |
| `allowed_hosts` | list | `[]` | Client IP addresses and CIDR blocks allowed to connect. Empty allows everyone. Host names never match. |
| `max_connections` | int | `0` | Most concurrent connections; `0` is no limit. |
| `max_message_size` | size | `"50mb"` | Largest request to `POST /admin/mail/deliver`. |
| `tls` | bool | `false` | Serve HTTPS. |
| `tls_cert_file` | string | none | Certificate file, when there is no `[tls]` certificate manager. |
| `tls_key_file` | string | none | Key file for it. |
| `tls_default_domain` | string | none | Certificate name for clients without SNI, with the `[tls]` manager. |
| `tls_verify` | bool | `false` | Require client certificates (checked against the system's trusted roots). |

**Advanced: Sieve redirects during mail delivery.** `POST /admin/mail/deliver` runs the
recipient's Sieve script. These keys, in a `[server.limits]` table under the block, bound its
redirects:

| Key | Type | Default | What it does |
|---|---|---|---|
| `redirect_rate_limit` | int | `100` | Redirects per account per window; `0` is unlimited. |
| `redirect_rate_window` | duration | `"1h"` | The window. |
| `max_redirect_hops` | int | `2` | How often one message may be redirected before Sora stops redirecting it; `0` is unlimited. |

Vacation replies and redirects go out through the global `[relay]` settings, see
[Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing).

Advice:

- Bind to a loopback or private address and always set `allowed_hosts`.
- Use `tls = true` when callers are on another machine, unless the network between them is
  trusted. Certificates: [TLS configuration](Config-TLS).
- Run it on a mail node (one with IMAP, POP3 or LMTP servers). Kicks, mail delivery and the
  cache endpoints act on the node that answers. See [Admin API](Admin-API#pick-the-right-node).
- `sora-admin` reaches this server through `[admin_cli] addr` and `api_key`; see
  [Admin Tool](Admin-Tool).
- `proxy_protocol` has no effect here: the Admin API never reads a PROXY header. Do not put a
  PROXY-protocol load balancer in front of it.

## http_user_api

The User API serves users' own mailboxes over HTTP with JSON Web Tokens.

```toml
[[server]]
type = "http_user_api"
name = "user-api"
addr = ":8081"
jwt_secret = "paste-the-output-of-openssl-rand-base64-48"
token_duration = "24h"
allowed_origins = ["https://webmail.example.com"]
tls = true
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `type` | string | required | `"http_user_api"`. |
| `name` | string | required | Name in logs and in the login rate limiter. |
| `addr` | string | required | Listen address. |
| `jwt_secret` | string | none | Key that signs and checks tokens (HS256). At least 32 bytes. Empty: the server is skipped. |
| `token_duration` | duration | `"24h"` | Token lifetime. Go syntax only; at most `"168h"` (larger values are cut, with a warning). |
| `token_issuer` | string | `"sora-mail-api"` | Written into tokens and required when checking them. |
| `allowed_origins` | list | `[]` | Origins browsers may call from (CORS). `["*"]` allows any origin without credentials. Empty sends no CORS headers. |
| `allowed_hosts` | list | `[]` | Client IP addresses and CIDR blocks allowed to connect. Empty allows everyone. Use only IPs and CIDRs: one invalid entry makes the whole list compare as plain text, and CIDR blocks then stop matching. |
| `max_connections` | int | `0` | Most concurrent connections; `0` is no limit. |
| `proxy_protocol` | bool | `false` | Read a PROXY protocol header on each connection, from the addresses in `[servers] trusted_networks`. |
| `proxy_protocol_timeout` | duration | `"5s"` | How long to wait for that header. |
| `tls` | bool | `false` | Serve HTTPS. |
| `tls_cert_file`, `tls_key_file` | string | none | Certificate files, when there is no `[tls]` certificate manager. |
| `tls_default_domain` | string | none | Certificate name for clients without SNI, with the `[tls]` manager. |
| `tls_verify` | bool | `false` | Require client certificates. |

**Login rate limiting.** A `[server.auth_rate_limit]` table under the block with
`enabled = true` turns on blocking and progressive delays for failed logins. It is off by default. The keys are on
[Authentication and Limits configuration](Config-Authentication-and-Limits).

**Advanced: `[server.lookup_cache]`.** Remembers successful logins for a short time, so a
client that logs in again with the same password skips the password check. Off by default.

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `false` | Turn it on. |
| `positive_ttl` | duration | `"5m"` | How long a success stays cached. |
| `negative_ttl` | duration | `"1m"` | How long a failure stays cached (a cached failure never refuses a login). |
| `max_size` | int | `10000` | Most entries. |
| `cleanup_interval` | duration | `"5m"` | How often expired entries are removed. |
| `positive_revalidation_window` | duration | `"30s"` | A cached success is used only while younger than this. After a password change, the old password can work for up to this long. |

Advice:

- Pick `token_duration` by how long a lost token may stay usable: tokens cannot be revoked
  one by one, only by changing `jwt_secret`. Clients refresh before expiry.
- List exact origins in `allowed_origins`. Avoid `"*"` in production.
- Run it on a mail node. To serve message bodies it needs S3, which Sora sets up only on a node
  with an IMAP, POP3 or LMTP server.
- Behind a User API proxy, set `proxy_protocol = true` here and `remote_use_proxy_protocol =
  true` on the proxy, and list the proxies in `[servers] trusted_networks`. The User API does
  not read `X-Forwarded-For`.
- Search requests through this API are not rate limited; the `[server.limits]` search keys do
  not apply to it.

## user_api_proxy

The User API proxy checks each request's token, works out which backend holds the user's
account, and forwards the request there. It routes like the other Sora proxies; the shared
routing keys (`[server.remote_lookup]`, `[[pool]]`, `[backend_maintenance]`) are on
[Proxies and Pools configuration](Config-Proxies-and-Pools), and the mechanism on
[Proxy and Routing](Proxy-and-Routing).

```toml
[[server]]
type = "user_api_proxy"
name = "user-api-proxy"
addr = ":8443"
tls = true
remote_addrs = ["10.0.0.21:8081", "10.0.0.22:8081"]
jwt_secret = "the-same-secret-as-the-backends"
remote_use_proxy_protocol = true
max_connections_per_ip = 100
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `type` | string | required | `"user_api_proxy"`. |
| `name` | string | required | Name in logs; the Admin API lists it as `UserAPI-{name}`. |
| `addr` | string | required | Listen address. |
| `jwt_secret` | string | none | Must equal the backends' secret. At least 32 bytes. Empty: the proxy is skipped. |
| `remote_addrs` | list | none | Backend `host:port` list. Required unless `[[pool]]` blocks are configured. |
| `remote_port` | int | none | Port for backends written without one. |
| `remote_tls` | bool | `false` | Use HTTPS to the backends. |
| `remote_tls_verify` | bool | `false` | Check the backends' certificates against the system roots (a pool's own `remote_tls_ca_file` for its members). |
| `remote_use_proxy_protocol` | bool | `false` | Send a PROXY protocol v2 header with the client's address to the backends. |
| `connect_timeout` | duration | `"30s"` | Time allowed to open a backend connection. |
| `remote_dns_refresh` | duration | `"5m"` | How often backend host names are resolved again. `"0"` keeps the addresses found at start-up. |
| `remote_health_checks` | bool | `true` | Check backend health and avoid failing backends. |
| `max_connections` | int | `0` | Most concurrent client connections on this node. |
| `max_connections_per_ip` | int | `0` | Most connections per client address, on this node. Addresses in `[servers] trusted_networks` are exempt. |
| `proxy_protocol` | bool | `false` | Read a PROXY protocol header from a load balancer in `[servers] trusted_networks`. |
| `proxy_protocol_timeout` | duration | `"5s"` | How long to wait for it. |
| `tls` | bool | `false` | Serve HTTPS. Without `tls_cert_file`, the `[tls]` certificate manager is used; with neither, Sora fails at start-up. |
| `tls_cert_file`, `tls_key_file` | string | none | Certificate files. |
| `tls_verify` | bool | `false` | Require client certificates; only with `tls_cert_file`. |
| `tls_default_domain` | string | none | Certificate name for clients without SNI, with the `[tls]` manager. |
| `[server.remote_lookup]` | table | off | Ask an HTTP service which backend or pool serves a user. Here it only routes; the backend checks passwords. |
| `[server.lookup_cache]` | table | off | Caches lookup answers; same keys and defaults as for `http_user_api` above. |

Advice:

- Use the same `jwt_secret` on the proxy and every backend, and the same `token_issuer` on the
  backends.
- Turn on `remote_use_proxy_protocol` here and `proxy_protocol` on the backends, or the
  backends' login rate limiters see one client: the proxy.
- With named pools, a user the routing cannot place gets `503`, never a backend of another
  pool. That is deliberate: backends trust the account id in the token.
- Affinity (sending a user back to the backend they used last) is on whenever `[cluster]` is
  enabled. See [Cluster configuration](Config-Cluster).
- The proxy sends no CORS headers and answers `401` to a preflight for any path outside
  `/user/auth/`. Serve browser apps from the proxy's own origin.

## Keys that have no effect here

These keys are accepted in these blocks but do nothing:

| Server type | Keys |
|---|---|
| `http_admin_api` | `proxy_protocol`, `proxy_protocol_timeout` (but `proxy_protocol = true` still requires `[servers] trusted_networks` at start-up), `[server.auth_rate_limit]`, `allowed_origins` |
| `http_user_api` | `max_message_size`, `[server.limits]` |
| `user_api_proxy` | `allowed_hosts`, `allowed_origins`, `token_duration`, `token_issuer`, `enable_affinity`, `remote_tls_ca_file` (use a pool's), `max_connections_per_user`, `[server.auth_rate_limit]` (the backends limit logins) |

There is no `proxy_protocol_trusted_proxies` key; Sora warns that it is unknown and ignores
it. PROXY protocol on these servers trusts the addresses in `[servers] trusted_networks`.
