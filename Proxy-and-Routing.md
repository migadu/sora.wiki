This page explains how Sora's proxies work: what a proxy does with a client connection, how it picks a backend for each user, what the remote lookup API and named backend pools add, and what happens when a backend fails or is drained for maintenance. It is for operators who run, or plan to run, proxies in front of several Sora backends. The full reference, with every key, status code and log line, is [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md).

## Why proxies

A Sora backend is the server that stores mail. It holds the PostgreSQL metadata, the S3 bodies and a local upload spool. One backend can serve many users, but at some point you want several:

- to spread users over more machines;
- to take one machine out of service without bouncing mail or breaking clients;
- to keep groups of users on separate installations (separate databases), behind one set of host names.

Clients cannot be expected to know which backend they belong to. A **proxy** sits in front. It accepts the connection on the public name (`mail.example.com`), finds out who the user is, picks the backend, connects to it and then passes bytes back and forth. The proxy stores no mail.

```mermaid
flowchart LR
    C[Mail client] --> P[Sora proxy]
    MTA[Postfix] -->|LMTP| P
    P --> B1[Backend 1]
    P --> B2[Backend 2]
    P --> B3[Backend 3]
    P -. optional .-> API[Your lookup API]
    B1 & B2 & B3 --> DB[(PostgreSQL)]
    B1 & B2 & B3 --> S3[(S3)]
```

There is a proxy for every protocol: `imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `lmtp_proxy` and `user_api_proxy`. Each is a `[[server]]` block, so one node usually runs all of them. A node can run proxies and backend servers together, but most setups keep them on separate machines.

## What happens at login

For IMAP, POP3 and ManageSieve, a login through the proxy has two halves.

1. **The proxy checks the password.** It asks your lookup API if you have one, or PostgreSQL. Recent successful logins are remembered for a few minutes, so a client that reconnects often does not cause a check every time.
2. **The proxy logs in to the backend on the user's behalf.** It does not know the user's password in a reusable form, so it uses a shared secret: `master_sasl_username` and `master_sasl_password`. It sends SASL PLAIN with the user as the identity to act as, and the master credentials as proof. The backend has the same credentials and accepts.

Then the proxy forwards the backend's "OK" to the client and steps aside. From that point every command and response goes straight through, so the client sees the backend's capabilities and behaviour.

Before the login, the proxy answers the client itself. The IMAP proxy, for example, sends its own greeting and capability list (you can add tokens with `additional_caps`) and answers `ID` with the `id_*` settings of its block. After the login the client sees the backend's capabilities.

The LMTP proxy has no login. It answers `LHLO` and `MAIL` itself, and for each recipient (`RCPT TO`) it finds the recipient's backend, connects, and forwards the command. The User API proxy forwards each HTTP request to the user's backend, and the backend checks the JWT token.

## How a backend is picked

Every proxy uses the same order. The first step that gives an answer wins.

```mermaid
flowchart TD
    A[User known] --> B{Lookup API named<br/>a server?}
    B -- yes --> PIN[That server, and only that server]
    B -- no --> P[The pool: the one the API named,<br/>or the default pool]
    P --> AF{Affinity inside the pool?}
    AF -- yes --> GO[Connect]
    AF -- no --> H[Consistent hash of the username]
    H --> GO
    GO -- fails --> RR[Round robin over the pool]
```

**1. A pinned server.** Your lookup API can answer with a backend address. The proxy then connects to that backend and nothing else. If it is down, the login fails rather than land the user somewhere their mail is not.

**2. The pool.** Everything else happens inside one group of backends. Without named pools, that group is the proxy's `remote_addrs` list. With named pools, it is the pool the API named, or the pool marked `default = true` when it named none.

**3. Affinity.** Affinity remembers the backend a user was last connected to. It needs a cluster with `[cluster.affinity] enabled = true` ([Clustering](Clustering)): the proxies share the map by gossip, so every proxy node knows it. Affinity is used only if the proxy block says `enable_affinity = true`, and only if that backend is still in the user's pool, healthy and not in maintenance. A proxy also looks at the user's affinity for other protocols, so that delivery, POP3 and IMAP of one user reach the same machine and its cache.

**4. Consistent hashing.** The username is hashed onto a ring made from the pool's backends. Every proxy with the same backends puts the same user on the same backend, without talking to each other. Adding or removing a backend moves only a share of the users.

**5. Round robin.** If the chosen backend cannot be reached, or every backend the hash would choose is marked unhealthy, the proxy walks the pool in turn and takes the first that answers.

Most users never get past step 4. Affinity matters after a failure: when a user's hash backend was down and they moved, affinity keeps them on the new backend after the old one recovers, so their mail client does not jump back and forth.

## The remote lookup API

Without a lookup API, a proxy checks passwords in PostgreSQL, and every user lives somewhere in `remote_addrs`. That is enough when all backends share one database.

A lookup API is an HTTPS endpoint you run. For each login (and each LMTP recipient) the proxy sends a `GET` with the address in the URL, and your API answers with JSON:

```json
{"address": "anna@example.com", "password_hash": "$2a$12$...", "pool": "pool-a"}
```

- `address` is the account the user really is. The proxy logs in to the backend as this account, so you can resolve aliases and tokens here.
- `password_hash` is what the proxy checks the password against.
- `server` pins the user to one backend. `pool` puts the user in a named pool. Neither means "you choose": the proxy routes the user as in the steps above, in its default pool. This last case is called **auth-only** mode.

A `404` means "not a user here". With `lookup_local_users = true` the proxy then tries PostgreSQL, which lets you keep some users in the API and others in Sora. `401` and `403` mean "this account may not log in", and the login fails like a wrong password. Anything else that is not a usable `200` (a `5xx`, another `4xx`, a timeout, broken JSON, a missing field) means the API is unavailable; a circuit breaker stops calling an API that keeps failing.

When the API is unavailable, the answer is a temporary failure. Mail clients get a temporary error they can retry, and the attempt does not count as a failed login. Postfix gets `451 4.4.3`, so it keeps the message and retries. Plan your API's availability like your database's. [Proxies and Pools configuration](Config-Proxies-and-Pools#serverremote_lookup) lists the keys, and [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md#4-remote-lookup) the exact request and answer formats.

## Named backend pools

A pool is a named group of backends, declared once per node in a `[[pool]]` block and used by all the proxies of that node:

```toml
[[pool]]
name = "pool-a"
backends = ["10.0.1.21", "10.0.1.22"]
default = true

[[pool]]
name = "pool-b"
backends = ["10.0.2.21", "10.0.2.22"]
```

You need pools when one set of proxies fronts backends that do **not** share users, for example two Sora installations with their own databases, or a Sora installation next to an old server you are migrating from. The lookup API answers `"pool": "pool-b"` and the proxy routes the user inside `pool-b` with affinity, hashing and round robin. A pool with one backend behaves like a pinned server.

Pools are strict on purpose. If the API names a pool the proxy does not have, or names none and no pool is the default, the login fails with a temporary error. If the API is down, the proxy does not guess the default pool either. A user in the wrong pool would reach a backend whose database does not know them, or worse, holds another account under the same ID.

Each pool carries its own backend-leg settings (TLS, PROXY protocol and so on), and inherits nothing from the proxy blocks. Backends written without a port get each proxy's `remote_port`, so one pool serves the IMAP, POP3, ManageSieve, LMTP and User API proxies alike.

[Backend Pools setup](Setup-Backend-Pools) walks through a two-pool setup, including the order in which to roll pools out.

## When a backend fails

Proxies do not probe backends. They learn from their own connection attempts:

- three failed connections in a row mark a backend **unhealthy**, and new users are placed elsewhere;
- a minute later, hashing and round robin give it another try, and a successful connection marks it healthy again;
- affinity does not give it that try: users who moved away stay where they are until their affinity expires (24 hours by default).

Open sessions on a backend that dies are lost, and their clients reconnect. A pinned user (step 1) whose backend is down cannot log in until it is back.

Backend hostnames are re-resolved every 5 minutes (`remote_dns_refresh`) in the background. A name with several addresses becomes several backends. A name that stops resolving keeps its last addresses.

## Taking a backend out of service

Do not stop a backend outright. Mail it accepted waits in its local spool until its uploader sends it to S3, and no other node can do that for it. **Maintenance mode** drains it instead:

```sh
sora-admin --config /etc/sora/config.toml backends maintenance on --host backend2.example.com --reason "disk swap" --wait
```

Within a few seconds, every proxy with database access:

- sends new logins, deliveries and User API requests to other backends, also for users with affinity to it or pinned to it by the API;
- closes the backend's IMAP sessions gradually, never in the middle of a response, so a client never loses the result of an APPEND;
- drops an LMTP connection to it before the next message.

After 30 seconds the backend also refuses new sessions itself, for anything that reaches it some other way. `--wait` returns when it has nothing left to upload and no session open. Then you can stop it. `sora-admin backends maintenance off --host backend2.example.com` brings it back; users who moved keep their new backend until their affinity expires, so they do not all return at once.

Proxies read the maintenance list from PostgreSQL. A proxy node without a database connection does not honor maintenance, and logs a warning at startup. See [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md#9-backend-maintenance-mode) and [Admin Tool](Admin-Tool).

## Passing the client's address to the backend

The backend sees connections from the proxy, not from the client. For logs, rate limits and Sieve rules it needs the real address. The proxy can send it three ways:

| Setting | How | Protocols |
|---|---|---|
| `remote_use_proxy_protocol` | a PROXY protocol v2 header at the start of the connection | all |
| `remote_use_id_command` | an IMAP `ID` command with `x-originating-ip` | IMAP |
| `remote_use_xclient` | an `XCLIENT` command | POP3, LMTP |

One is enough for the address. `ID` and `XCLIENT` also carry a few fields the PROXY header does not, such as a loop counter and the proxy's name, so by default the proxy sends every command you turn on. If your backends do not need those fields, `remote_skip_forwarding_with_proxy_protocol = true` leaves out IMAP `ID` and POP3 `XCLIENT` on connections that already send a PROXY header.

The backend accepts any of them only from addresses in its `[servers] trusted_networks`, which is empty by default. List the proxies there, and only the proxies. A backend listener with `proxy_protocol = true` then requires the header on every connection.

**Following one session.** Each proxy session has an ID, logged as `session=...` on the proxy. The proxy passes it to the backend (in the PROXY header, and in IMAP `ID` or POP3 `XCLIENT`), and the backend logs it as `proxy_session=...`. Search both logs for it to follow one client end to end. [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md#84-proxy-protocol) has the details.

## Caches a proxy keeps

| Cache | Where | What it saves | Lost on restart |
|---|---|---|---|
| Lookup cache | memory, per proxy server | Lookup API calls and database queries for users who logged in during the last 5 minutes | yes |
| Auth cache (`[auth_cache]`) | SQLite file | Database queries for password checks, after a restart | no |
| Affinity cache (`[cluster.affinity] cache_path`) | SQLite file | The affinity map, so a restarted proxy routes users as before | no |

A password change, credential removal or account deletion in Sora's database stops the old credentials at the proxies within seconds, whichever node or tool makes it: every node with a database connection reads the changes from the database (normally every five seconds) and drops the account's entries from both caches. While a node cannot read those changes, it does not use its caches at all. A password changed in your lookup API's own system reaches a proxy when its lookup cache entry expires, up to 5 minutes later.

## Proxy nodes and the database

A node whose proxies all check users through the lookup API, none with `lookup_local_users = true`, does not need PostgreSQL to check users. Without a database connection:

- the proxies can only check users through the lookup API;
- backend maintenance is not honored;
- the auth cache is not used.

A proxy node usually runs an `http_admin_api` server too: the proxies' view of backend health lives in that process, and `sora-admin health status --backends` reads it through the Admin API. The Admin API needs the database, so such a node connects to PostgreSQL (and then honors maintenance). [Proxy and Backends setup](Setup-Proxy-and-Backends) does this.

The User API proxy needs the database only when its lookup has `lookup_local_users = true`.

## What to watch

- `sora_proxy_backend_connections_total{result="failure"}` rising: backends refusing or timing out.
- `sora_proxy_routing_method_total`: how users are routed. A jump in `roundrobin` means hashed backends are failing.
- `sora_proxy_pool_route_total{result!="routed"}`: the API names pools a proxy does not know, or no default exists.
- `sora_remote_lookup_result_total{result="transient_error_rejected"}`: the lookup API is failing.
- `sora_backend_maintenance_poll_failures_total`: a proxy cannot read the maintenance list.
- Logs: `Backend marked unhealthy after consecutive failures`, `No backend pool for route`, `Circuit breaker state changed`.

[Monitoring](Monitoring) covers alerts. `sora-admin health status --backends` shows each proxy's backends with their health, failure counts and maintenance state; the Admin API's `/admin/proxy/backends` also names each backend's pool.

## Related pages

- [Proxies and Pools configuration](Config-Proxies-and-Pools): every key.
- [Proxy and Backends setup](Setup-Proxy-and-Backends): one proxy node in front of two backends.
- [Backend Pools setup](Setup-Backend-Pools): pools and a lookup API.
- [Clustering](Clustering): affinity gossip and cluster-wide connection limits.
- [Authentication](Authentication): master credentials and password schemes.
