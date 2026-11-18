This page covers the three HTTP server types: `http_admin_api` (the Admin API for operators and automation), `http_user_api` (the User API for mail users and their apps) and `user_api_proxy` (a proxy that spreads User API requests over several backends). For each it shows a working block and every key with its default. How to use the APIs is on [Admin API](Admin-API) and [User API](User-API); the full references are [ADMIN_API.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_API.md) and [USER_API.md](https://github.com/migadu/sora/blob/main/docs/USER_API.md).

## How these blocks are read

Each API is a `[[server]]` block in the config file, like the mail servers. See
[Configuration Overview](Configuration-Overview) for the file as a whole.

- `type`, `name` and `addr` are required.
- Each type needs its secret: `api_key` for the Admin API, `jwt_secret` for the other two.
  With the secret empty, Sora skips that server and logs a line saying so. With a secret that
  is too short or is a placeholder from `config.toml.example`, Sora refuses to start.
- `http_admin_api` and `http_user_api` need `[database]`; Sora refuses to start without it.
  `user_api_proxy` does not, unless its remote lookup uses `lookup_local_users`.
- A key Sora does not know is ignored, with a warning at start-up that names it.
- Durations take Go units (`"90m"`, `"24h"`) or whole days (`"7d"`), `token_duration` and the
  `[server.lookup_cache]` durations included.

On SIGHUP, these keys are applied without a restart:

| Type | Reloaded keys |
|---|---|
| `http_admin_api` | `api_key`, `read_only_api_key`, `allowed_hosts` |
| `http_user_api` | `jwt_secret`, `allowed_origins`, `allowed_hosts` |
| `user_api_proxy` | `jwt_secret`, `allowed_origins` |

An empty `api_key` or `jwt_secret` in the reloaded file keeps the old value. A value that
fails the length check is refused, the old one stays in use, and the reload is logged as
failed. On the Admin API the two keys change together: if either new key is refused, both old
keys stay in use. An empty `allowed_hosts` or `allowed_origins` in the reloaded file means what
it means at start-up (everyone allowed; no origin allowed). For every other changed key, Sora
logs that a restart is needed.

## http_admin_api

The Admin API manages accounts, credentials, deleted mail, sessions, ACLs, affinity and mail
injection, and reports health and queue state. `api_key` unlocks all of it; the optional
`read_only_api_key` unlocks only the `GET` endpoints.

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
| `read_only_api_key` | string | none | Optional second key for tools that only read, such as monitoring. Accepted for `GET` requests only; any other method gets `403 API key is read-only`. Same rules as `api_key`, and it must differ from it. Removing it on a reload revokes it. |
| `allowed_hosts` | list | `[]` | Client IP addresses and CIDR blocks allowed to connect. Empty allows everyone. Host names never match. |
| `max_connections` | int | `0` | Most concurrent connections; `0` is no limit. |
| `max_message_size` | size | `"50mb"` | Largest request to `POST /admin/mail/deliver`. |
| `tls` | bool | `false` | Serve HTTPS. |
| `tls_cert_file` | string | none | Certificate file, when there is no `[tls]` certificate manager. |
| `tls_key_file` | string | none | Key file for it. |
| `tls_default_domain` | string | none | Certificate name for clients without SNI, with the `[tls]` manager. |
| `tls_verify` | bool | `false` | Require client certificates (checked against the system's trusted roots). |
| `proxy_protocol` | bool | `false` | Read a PROXY protocol header on each connection, from the addresses in `[servers] trusted_networks`. The client address in it is then checked against `allowed_hosts`. |
| `proxy_protocol_timeout` | duration | `"5s"` | How long to wait for that header. |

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
| `token_duration` | duration | `"24h"` | Token lifetime, such as `"12h"` or `"7d"`; at most `"168h"` (larger values are cut, with a warning). Negative values are rejected. |
| `token_issuer` | string | `"sora-mail-api"` | Written into tokens and required when checking them. |
| `allowed_origins` | list | `[]` | Origins browsers may call from (CORS). `["*"]` allows any origin without credentials. Empty sends no CORS headers. |
| `allowed_hosts` | list | `[]` | Client IP addresses and CIDR blocks allowed to connect. Empty allows everyone. |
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

**No login cache.** The User API reads every login's password from the primary database, so
a password change takes effect at the next login. A `[server.lookup_cache]` table here has no
effect; Sora warns about it at start-up.

Advice:

- Pick `token_duration` by how long a lost token may stay usable: tokens cannot be revoked
  one by one, only by changing `jwt_secret`. Clients refresh before expiry.
- List exact origins in `allowed_origins`. Avoid `"*"` in production.
- It needs S3 to serve message bodies.
- Behind a User API proxy, rate limit logins on the proxy and leave `[server.auth_rate_limit]`
  off here.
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
| `allowed_origins` | list | `[]` | CORS origins for the errors the proxy answers itself. Set it to the backends' list. |
| `remote_addrs` | list | none | Backend `host:port` list. Required unless `[[pool]]` blocks are configured. |
| `remote_port` | int | none | Port for backends written without one. |
| `remote_tls` | bool | `false` | Use HTTPS to the backends. |
| `remote_tls_verify` | bool | `false` | Check the backends' certificates: a pool member against its pool's `remote_tls_ca_file`, any other backend against this block's `remote_tls_ca_file`, or the system roots when that is unset. |
| `remote_tls_ca_file` | string | none | CA certificate file for checking backends that are not in a pool. |
| `remote_use_proxy_protocol` | bool | `false` | Send a PROXY protocol v2 header with the client's address to the backends. |
| `connect_timeout` | duration | `"30s"` | Time allowed to open a backend connection. |
| `remote_dns_refresh` | duration | `"5m"` | How often backend host names are resolved again. `"0"` keeps the addresses found at start-up. |
| `remote_health_checks` | bool | `true` | Check backend health and avoid failing backends. |
| `enable_affinity` | bool | `false` | Send a user back to the backend they used last. Needs `[cluster]` with `[cluster.affinity] enabled = true`. |
| `max_connections` | int | `0` | Most concurrent client connections on this node. |
| `max_connections_per_ip` | int | `0` | Most connections per client address, on this node. Addresses in `[servers] trusted_networks` are exempt. |
| `proxy_protocol` | bool | `false` | Read a PROXY protocol header from a load balancer in `[servers] trusted_networks`. |
| `proxy_protocol_timeout` | duration | `"5s"` | How long to wait for it. |
| `tls` | bool | `false` | Serve HTTPS. Without `tls_cert_file`, the `[tls]` certificate manager is used; with neither, Sora fails at start-up. |
| `tls_cert_file`, `tls_key_file` | string | none | Certificate files. |
| `tls_verify` | bool | `false` | Require client certificates. |
| `tls_default_domain` | string | none | Certificate name for clients without SNI, with the `[tls]` manager. |
| `[server.remote_lookup]` | table | off | Ask an HTTP service which backend or pool serves a user. Here it only routes; the backend checks passwords. |
| `[server.auth_rate_limit]` | table | off | Login rate limiting for every login through the proxy. Keys on [Authentication and Limits configuration](Config-Authentication-and-Limits). |
| `[server.lookup_cache]` | table | off | Caches lookup answers. Without the table there is no cache; with it the cache is on unless `enabled = false`. Not used when the lookup URL contains `$ip`. |

The `[server.lookup_cache]` keys on the proxy:

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `true` | Turn the cache off with `false`. |
| `positive_ttl` | duration | `"5m"` | How long a route (a backend or a pool) stays cached. |
| `negative_ttl` | duration | `"1m"` | How long "the lookup does not know this user" stays cached. |
| `max_size` | int | `50000` | Most entries. |
| `cleanup_interval` | duration | `"5m"` | How often expired entries are removed. |

`positive_revalidation_window` does not apply here (the proxy checks no passwords); Sora warns
about it.

Advice:

- Use the same `jwt_secret` on the proxy and every backend, and the same `token_issuer` on the
  backends.
- Turn on `remote_use_proxy_protocol` here and `proxy_protocol` on the backends, so the
  backends see the client's address instead of the proxy's.
- Rate limit logins here (`[server.auth_rate_limit]`), not on the backends.
- The proxy does not filter clients by address (`allowed_hosts` has no effect); use a
  firewall or the load balancer in front of it.
- With named pools, a user the routing cannot place gets `503`, never a backend of another
  pool. That is deliberate: backends trust the account id in the token.
- Affinity (sending a user back to the backend they used last) is used with
  `enable_affinity = true` when the cluster runs its affinity store (`[cluster.affinity]
  enabled = true`). See [Cluster configuration](Config-Cluster).
- CORS preflights need no token at the proxy: they are answered with the backend's CORS
  headers, so browser apps on another origin work through it.

## Keys that have no effect here

These keys are accepted in these blocks but do nothing:

| Server type | Keys |
|---|---|
| `http_admin_api` | `[server.auth_rate_limit]`, `[server.lookup_cache]`, `allowed_origins`, `max_connections_per_ip`, `max_connections_per_user` |
| `http_user_api` | `max_message_size`, `[server.limits]`, `[server.lookup_cache]`, `max_connections_per_ip`, `max_connections_per_user` |
| `user_api_proxy` | `allowed_hosts`, `token_duration`, `token_issuer`, `max_connections_per_user`, `remote_tls_use_starttls`, the `[server.remote_lookup]` `remote_*` backend keys (a backend the lookup names is dialed with the block's own `remote_tls`, `remote_tls_verify` and `remote_use_proxy_protocol`), `[server.lookup_cache] positive_revalidation_window` |

Sora logs a warning at start-up for each of these that is set.

There is no `proxy_protocol_trusted_proxies` key; Sora warns that it is unknown and ignores
it. PROXY protocol on these servers trusts the addresses in `[servers] trusted_networks`.
