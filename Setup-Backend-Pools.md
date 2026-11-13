This page sets up proxies in front of two separate Sora installations, each with its own backends, database and bucket, grouped as two named pools. A lookup API that you run tells the proxies which pool each user belongs to and checks their password. It is for operators who need one set of public host names in front of backends that do not share users: separate installations per customer group or region, or an old installation next to a new one. It assumes you have read [Proxy and Routing](Proxy-and-Routing) and know the single-pool setup in [Proxy and Backends setup](Setup-Proxy-and-Backends). The keys are in [Proxies and Pools configuration](Config-Proxies-and-Pools), and the full reference, including the lookup API's exact contract, is [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md#5-named-backend-pools).

## What you get

- `proxy1` (10.0.0.10), reachable as `mail.example.com`, with IMAP on 993, POP3 on 995, ManageSieve on 4190 and LMTP on 10.0.0.10:24.
- Pool `pool-a`: backends 10.0.1.21 and 10.0.1.22, with database `sora_a` and bucket `sora-a`.
- Pool `pool-b`: backends 10.0.2.21 and 10.0.2.22, with database `sora_b` and bucket `sora-b`.
- A lookup API at `https://lookup.example.com/sora` that answers, for each address, its password hash and its pool.
- Inside a pool, users are spread over the members by hash, with failover, exactly as in a single-pool setup. A user is never sent to the other pool: if the API names a pool the proxy does not know, or cannot be reached, the login or delivery fails instead.

```mermaid
flowchart LR
    C[Clients, MTA] --> P[proxy1]
    P -- "GET ?email=..." --> API[Lookup API]
    P --> A1[10.0.1.21] & A2[10.0.1.22]
    P --> B1[10.0.2.21] & B2[10.0.2.22]
    A1 & A2 --> DA[(sora_a + bucket sora-a)]
    B1 & B2 --> DB[(sora_b + bucket sora-b)]
```

What you give up: `proxy1` has no database of its own here, so it does not honor backend maintenance mode, and the auth cache does not apply (the API checks passwords). See [Limits of this setup](#limits-of-this-setup).

## Before you start

- Two working Sora installations, as in [Single Server setup](Setup-Single-Server), each with its own PostgreSQL database and S3 bucket. Here both databases are on 10.0.0.5 and both buckets on `s3.example.com`.
- The proxy host and four backend hosts with the same Sora build, on a private network.
- A certificate for `mail.example.com` on `proxy1` at `/etc/sora/tls/fullchain.pem` and `/etc/sora/tls/privkey.pem`.
- An HTTPS service you control for the lookup API, reachable from `proxy1`. The proxies refuse a plain `http://` lookup URL unless it points at `localhost`.
- Your MTA (Postfix at 10.0.0.30) able to reach 10.0.0.10:24.
- One master SASL password for both installations (`openssl rand -base64 32`), and a random token for the lookup API (`openssl rand -hex 32`). A proxy block has one master SASL credential, which it uses for every backend in every pool.

## Step 1: the lookup API

For each login, and each LMTP recipient, the proxy sends:

```
GET /sora?email=anna%40example.com HTTP/1.1
Host: lookup.example.com
Authorization: Bearer LOOKUP-TOKEN
```

Delivery lookups add `&route_only=true`: the proxy only needs the route, not the password.

Your API answers:

| Case | Status | Body |
|---|---|---|
| Known user | `200` | `{"address": ..., "password_hash": ..., "pool": ...}` |
| Known user, `route_only=true` | `200` | `password_hash` may be left out |
| Unknown address | `404` | any |
| Account blocked | `403` | any |
| Your service is broken | `5xx` | any |

A tiny answer for a user in `pool-b`:

```json
{"address": "anna@example.com", "password_hash": "$2a$12$...", "pool": "pool-b"}
```

(`$2a$12$...` stands for the user's full bcrypt hash.)

- `address` is the account the proxy logs in to on the backend. Return the primary address when someone logs in with an alias.
- `password_hash` is the user's password hash, in a scheme Sora verifies (bcrypt, SSHA512 or SHA512; see [Authentication](Authentication)).
- `pool` must be exactly the `name` of a `[[pool]]` block on every proxy.

Your API may also answer `"server": "10.0.2.21:143"` to pin a user to one backend, but pools are easier to run: a pinned user whose backend is down cannot log in, while a pool user moves to another member.

Test it from `proxy1`:

```sh
curl -s -H "Authorization: Bearer LOOKUP-TOKEN" "https://lookup.example.com/sora?email=anna%40example.com"
```

## Step 2: configure the backends

Each installation is set up as in [Proxy and Backends setup](Setup-Proxy-and-Backends#step-1-configure-the-backends), with its own database and bucket. The full file for `10.0.1.21` in `pool-a`:

```toml
[database]
[database.write]
hosts = ["10.0.0.5"]
port = 5432
user = "sora_a"
password = "DATABASE-A-PASSWORD"
name = "sora_a"

[database.read]
hosts = ["10.0.0.5"]
port = 5432
user = "sora_a"
password = "DATABASE-A-PASSWORD"
name = "sora_a"

[s3]
endpoint = "s3.example.com"
access_key = "S3-A-ACCESS-KEY"
secret_key = "S3-A-SECRET-KEY"
bucket = "sora-a"

[uploader]
path = "/var/lib/sora/uploads"

[local_cache]
path = "/var/lib/sora/cache"

[servers]
trusted_networks = ["10.0.0.10/32"]

[[server]]
type = "imap"
name = "imap"
addr = "10.0.1.21:143"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "pop3"
name = "pop3"
addr = "10.0.1.21:110"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "managesieve"
name = "managesieve"
addr = "10.0.1.21:4190"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "lmtp"
name = "lmtp"
addr = "10.0.1.21:24"
proxy_protocol = true
```

- `10.0.1.22`: the same file, with `10.0.1.22` in the `addr` lines.
- `10.0.2.21` and `10.0.2.22`: database `sora_b`, bucket `sora-b` and their own keys, their own address in the `addr` lines. The `master_sasl_*` lines and `trusted_networks` are the same as in `pool-a`.

## Step 3: configure the proxy

`/etc/sora/config.toml` on `proxy1`:

```toml
# The MTA may connect to the LMTP proxy.
[servers]
trusted_networks = ["10.0.0.30/32"]

# The two pools. No port: each proxy adds its remote_port.
# No default = true: every user must come with a pool name from the API.
[[pool]]
name = "pool-a"
backends = ["10.0.1.21", "10.0.1.22"]
remote_use_proxy_protocol = true

[[pool]]
name = "pool-b"
backends = ["10.0.2.21", "10.0.2.22"]
remote_use_proxy_protocol = true

# Prometheus metrics, for the checks below.
[[server]]
type = "metrics"
name = "metrics"
addr = "127.0.0.1:9100"
path = "/metrics"

[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_port = 143
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[server.remote_lookup]
enabled = true
url = "https://lookup.example.com/sora?email=$email"
auth_token = "LOOKUP-TOKEN"

[[server]]
type = "pop3_proxy"
name = "pop3-proxy"
addr = ":995"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_port = 110
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[server.remote_lookup]
enabled = true
url = "https://lookup.example.com/sora?email=$email"
auth_token = "LOOKUP-TOKEN"

[[server]]
type = "managesieve_proxy"
name = "managesieve-proxy"
addr = ":4190"
tls = true
tls_use_starttls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_port = 4190
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[server.remote_lookup]
enabled = true
url = "https://lookup.example.com/sora?email=$email"
auth_token = "LOOKUP-TOKEN"

[[server]]
type = "lmtp_proxy"
name = "lmtp-proxy"
addr = "10.0.0.10:24"
remote_port = 24
connect_timeout = "5s"

[server.remote_lookup]
enabled = true
url = "https://lookup.example.com/sora?email=$email"
auth_token = "LOOKUP-TOKEN"
user_not_found_response = "reject"
```

What matters here:

- **No `remote_addrs`.** With `[[pool]]` blocks, no proxy block may list `remote_addrs`; Sora refuses to start otherwise.
- **`remote_port` on every proxy.** The pool backends have no port, so each proxy adds its own. That is what lets two pool blocks serve four protocols.
- **The pools carry the backend-leg settings.** `remote_use_proxy_protocol` is in the pool, not in the proxy block. A pool inherits nothing from the proxy blocks. Repeat in each pool whatever you need (TLS, `remote_use_xclient`, ...).
- **A `[server.remote_lookup]` table under every proxy block.** Each table belongs to the `[[server]]` block above it. Without a default pool, Sora refuses to start a proxy that has no enabled lookup.
- **No database.** This node runs only proxies and none sets `lookup_local_users`, so it never connects to PostgreSQL. That is fine: the API checks passwords. It also means no maintenance mode and no auth cache here, and no Admin API (which would need a database connection).
- `user_not_found_response = "reject"` makes the LMTP proxy answer `550 5.1.1 User unknown` for an address your API answers `404`. Use `"tempfail"` (`450 4.1.1`) while your API's data is incomplete.

Start the proxy:

```sh
sudo systemctl restart sora
```

Point `mail.example.com` at `proxy1`, and Postfix at `lmtp:inet:10.0.0.10:24` ([Postfix Delivery setup](Setup-Postfix-Delivery)).

## Check that it works

**Both pools are routed.** Log in once with a `pool-a` user and once with a `pool-b` user:

```sh
openssl s_client -quiet -crlf -connect mail.example.com:993
a LOGIN anna@example.com PASSWORD
```

Each login answers `a OK`. In the proxy log, the `authentication complete` line names a backend of the right pool. Then:

```sh
curl -s http://127.0.0.1:9100/metrics | grep sora_proxy_pool_route_total
```

shows `result="routed"` counts for `pool="pool-a"` and `pool="pool-b"`.

**An unknown pool is refused, not misrouted.** Make your API answer `"pool": "pool-c"` for a test user and log in. The client gets `NO [UNAVAILABLE] Backend server temporarily unavailable`, the proxy logs `No backend pool for route - refusing to route elsewhere`, and the metric counts `pool="unknown"` with `result="unknown_pool"`. Put the answer back.

**Delivery follows the pool.** Send mail to a `pool-b` user. The proxy logs `account lookup successful` and the message appears in that user's mailbox on `pool-b`.

**The API being down is a temporary failure for mail.** Stop the API briefly and send a message: Postfix gets `451 4.4.3` and keeps the message. (Mail clients get a failed login meanwhile; see [Common problems](#common-problems).)

## Moving from one pool to two

If you run [Proxy and Backends setup](Setup-Proxy-and-Backends) today (proxies with `remote_addrs`, passwords in PostgreSQL), introduce pools in this order. Each step is safe on its own, and you can stop between steps.

1. **Run a build with pool support on every proxy node.**
2. **Turn `remote_addrs` into a default pool.** On every proxy node, remove `remote_addrs` from every proxy block, add `remote_port` to each, and add:

   ```toml
   [[pool]]
   name = "pool-a"
   backends = ["10.0.0.21", "10.0.0.22"]
   default = true
   remote_use_proxy_protocol = true
   ```

   Move any `remote_tls*` and `remote_use_*` keys from the proxy blocks into the pool. Restart the proxies. Nothing changes for users: everyone without a pool name goes to `pool-a`.
3. **Add the new pool everywhere.** Add the `pool-b` block to every proxy node and restart. Nothing routes to it yet.
4. **Turn on the lookup API, with a fallback.** Add `[server.remote_lookup]` to every proxy block with `lookup_local_users = true`. Users your API answers `404` are checked in the proxy node's database as before and go to the default pool; users your API knows go where it says. (`lookup_local_users` also keeps the node's database connection, so maintenance mode keeps working for `pool-a`.)
5. **Name pools in the API.** Answer `"pool": "pool-b"` for the users who live there, and `"pool": "pool-a"` for the others as you add them. Watch `sora_proxy_pool_route_total{result="unknown_pool"}`: it means a proxy that lacks a pool your API names.
6. **Drop the fallbacks.** When your API knows every user, remove `lookup_local_users` and then `default = true`. Sora refuses to start a proxy without a default pool unless it has an enabled lookup without `lookup_local_users`, so these checks catch a proxy you missed.

Two things to avoid:

- **Naming pools before every proxy knows them.** A proxy still on `remote_addrs` ignores the `pool` field (it logs `Lookup answer names a pool but this proxy has no [[pool]] blocks - using remote_addrs`) and routes the user into `remote_addrs`, which may be the wrong installation. A proxy with pools that lacks the named pool refuses the login.
- **Moving a user's answer before moving their mail.** Changing the pool in your API changes only where the user is routed, at their next login that misses the proxy's lookup cache (up to 5 minutes later; sessions already open stay where they are). Sora does not copy mail between installations. Move the mailbox first ([Migrate from Dovecot](Setup-Migrate-from-Dovecot) and [Admin Tool](Admin-Tool) cover export and import), then change the answer.

## Limits of this setup

- **Maintenance mode.** Proxies read the maintenance list from their own database, and a backend checks its own. In this setup the proxies have none, so `sora-admin backends maintenance` does not redirect their traffic; a backend in maintenance only starts refusing new sessions itself after `refuse_after`, and clients see temporary failures until it is back. With proxies connected to one installation's database (as in step 4 above), maintenance works for that installation's backends only.
- **No Admin API on the proxy node** without a database connection, so no `sora-admin health status --backends` there. Use the metrics: `sora_proxy_backend_connections_total{result="failure"}` and the `Backend marked unhealthy` log line.
- **Affinity** needs a cluster of proxy nodes ([Cluster setup](Setup-Cluster)) and `enable_affinity = true`; it then works inside each pool. An affinity that points outside a user's pool is dropped at their next login.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Sora refuses to start: `remote_addrs cannot be combined with [[pool]] blocks` | A proxy block still lists `remote_addrs`. | Remove it; list those backends in a pool. |
| Sora refuses to start: `remote_port is required, since pool backend ... has no port` | A proxy block has no `remote_port`. | Add `remote_port` to every proxy block. |
| Sora refuses to start: `without remote_lookup every user comes with no pool name, which needs a pool with default = true` | A proxy block has no enabled `[server.remote_lookup]`. | Add the table under that block, or mark a pool `default = true`. |
| Sora refuses to start: `backend ... already belongs to pool ...` | One host is in two pools, or once with and once without a port. | Each backend in one pool only. |
| Sora refuses to start: `remotelookup.url must use https://` | The lookup URL is `http://` to a non-loopback host. | Serve the API over HTTPS. |
| Login fails with `NO [UNAVAILABLE] Backend server temporarily unavailable`; log `No backend pool for route` | The API named a pool this proxy lacks, or named none with no default pool. | Fix the API answer, or add the pool to every proxy. |
| Every login fails with `NO Authentication failed`; log `remotelookup transient error - service unavailable` | The API is down, slow (over `timeout`, default 5 seconds) or answering 5xx. The circuit breaker may be open (log `Circuit breaker state changed`). | Fix the API. Mail clients see a failed login, not a temporary error, and the failures count toward auth rate limits. |
| Every login fails; log `remotelookup returned invalid response` | The API answers `200` without `address` or `password_hash`, or with broken JSON. | Fix the answer. |
| Logins to `pool-b` fail with `Backend server authentication failed` | `pool-b`'s backends have other `master_sasl_*` values than the proxy. | One master SASL credential for all pools. |
| A user lands on the wrong installation | A proxy without pools got a `pool` answer and used `remote_addrs`. | Roll pools out to every proxy before the API names them. |
| POP3 or ManageSieve logins reach port 143 | The API answers `"server": "host"` without a port, and `[server.remote_lookup] remote_port` is not set. A bare host gets 143 whatever the protocol. | Answer `host:port`, set `remote_port` in that proxy's `[server.remote_lookup]`, or use pools. |
