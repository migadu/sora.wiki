This page sets up one Sora proxy node in front of two Sora backends that share one PostgreSQL database and one S3 bucket. Mail clients and your MTA talk only to the proxy; the proxy spreads users over the backends, checks passwords in PostgreSQL, and lets you drain a backend for maintenance. It is for operators who already run a single Sora server ([Single Server setup](Setup-Single-Server)) and want to grow past one machine. [Proxy and Routing](Proxy-and-Routing) explains the mechanism, [Proxies and Pools configuration](Config-Proxies-and-Pools) lists every key, and the full reference is [PROXY.md](https://github.com/migadu/sora/blob/main/docs/PROXY.md).

## What you get

- `proxy1` (10.0.0.10), reachable as `mail.example.com`, serving IMAP on 993, POP3 on 995 (both TLS from the first byte), ManageSieve on 4190 (STARTTLS), and LMTP on 10.0.0.10:24 for your MTA.
- Two backends, `backend1` (10.0.0.21) and `backend2` (10.0.0.22), serving IMAP, POP3, ManageSieve and LMTP on the private network only.
- Each user is placed on one backend by a hash of their address, the same for every protocol. If a backend fails, its users are served by the other one until it is back.
- The backends see the real client address (sent with the PROXY protocol), for their logs and rate limits.
- A backend can be drained with `sora-admin backends maintenance on` and stopped without losing mail.
- The proxy keeps successful logins in a local file (the auth cache), so a restart does not flood PostgreSQL.

The connection between proxy and backends is plaintext on the private network. [Common problems](#common-problems) shows how to add TLS.

## Before you start

- A working Sora setup for the backends: PostgreSQL with Sora's schema at 10.0.0.5, an S3 bucket `sora-mail` at `s3.example.com`, at least one account. [Single Server setup](Setup-Single-Server) and [Database](Database) cover this.
- Three Linux hosts on a private network 10.0.0.0/24 with the same Sora binary, run as the `sora` user by a service file ([Running in Production](Running-in-Production)).
- A certificate for `mail.example.com` on `proxy1`, at `/etc/sora/tls/fullchain.pem` and `/etc/sora/tls/privkey.pem`, readable by `sora`.
- Your MTA (here Postfix at 10.0.0.30) able to reach 10.0.0.10:24.
- Firewall: from the internet only to `proxy1` ports 993, 995, 4190; from 10.0.0.30 to `proxy1` port 24; from `proxy1` to both backends on 143, 110, 4190 and 24; from all three Sora hosts to PostgreSQL and S3.

Generate two secrets once:

```sh
openssl rand -base64 32   # master SASL password: the proxy's key to the backends
openssl rand -hex 32      # Admin API key on the proxy node
```

The master SASL password lets anyone who can reach a backend log in as any user. Keep it out of shared files, make `/etc/sora/config.toml` readable only by `sora`, and keep the backend ports closed to everything but the proxy.

## Step 1: configure the backends

`/etc/sora/config.toml` on `backend1`:

```toml
[database]
[database.write]
hosts = ["10.0.0.5"]
port = 5432
user = "sora"
password = "DATABASE-PASSWORD"
name = "sora_mail_db"

[database.read]
hosts = ["10.0.0.5"]
port = 5432
user = "sora"
password = "DATABASE-PASSWORD"
name = "sora_mail_db"

[s3]
endpoint = "s3.example.com"
access_key = "S3-ACCESS-KEY"
secret_key = "S3-SECRET-KEY"
bucket = "sora-mail"

[uploader]
path = "/var/lib/sora/uploads"

[local_cache]
path = "/var/lib/sora/cache"

# Only the proxy may send client addresses, PROXY headers and LMTP.
[servers]
trusted_networks = ["10.0.0.10/32"]

[[server]]
type = "imap"
name = "imap"
addr = "10.0.0.21:143"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "pop3"
name = "pop3"
addr = "10.0.0.21:110"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "managesieve"
name = "managesieve"
addr = "10.0.0.21:4190"
proxy_protocol = true
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"
master_sasl_allowed_networks = ["10.0.0.10/32"]

[[server]]
type = "lmtp"
name = "lmtp"
addr = "10.0.0.21:24"
proxy_protocol = true
```

On `backend2`, use the same file with `10.0.0.22` in the four `addr` lines.

What matters here:

- `master_sasl_username` and `master_sasl_password` are how the proxy logs in for a user. They must be the same on proxy and backends. `master_sasl_allowed_networks` accepts that login only from the proxy.
- `proxy_protocol = true` makes each listener read the PROXY header the proxy sends, so the backend sees the client's address. The header is then required on every connection to that port, and only accepted from `trusted_networks`.
- The backend listeners have no TLS, so they accept plaintext logins. They are on private addresses only; keep it that way.
- The `[s3]`, `[uploader]` and `[local_cache]` keys are explained in [Storage configuration](Config-Storage).

Create the directories and start the backends:

```sh
sudo install -d -o sora -g sora /var/lib/sora/uploads /var/lib/sora/cache
sudo systemctl restart sora
```

Each backend logs `Resolved instance ID` at startup, with its uploader instance ID (its hostname, unless you set `[uploader] instance_id`). Note it: you need it for maintenance.

## Step 2: configure the proxy node

`/etc/sora/config.toml` on `proxy1`:

```toml
# The proxy checks passwords in PostgreSQL and reads the maintenance list there.
[database]
[database.write]
hosts = ["10.0.0.5"]
port = 5432
user = "sora"
password = "DATABASE-PASSWORD"
name = "sora_mail_db"

[database.read]
hosts = ["10.0.0.5"]
port = 5432
user = "sora"
password = "DATABASE-PASSWORD"
name = "sora_mail_db"

# The MTA may connect to the LMTP proxy.
[servers]
trusted_networks = ["10.0.0.30/32"]

# Successful logins, kept on disk across restarts.
[auth_cache]
enabled = true
path = "/var/lib/sora/auth_cache.db"
max_age = "12h"

# For sora-admin on this node.
[admin_cli]
addr = "http://127.0.0.1:8080"
api_key = "ADMIN-API-KEY"

# Local Admin API: it opens the database connection on this node, and it is
# where sora-admin reads the proxies' view of the backends.
[[server]]
type = "http_admin_api"
name = "admin-api"
addr = "127.0.0.1:8080"
api_key = "ADMIN-API-KEY"
allowed_hosts = ["127.0.0.1"]

[[server]]
type = "imap_proxy"
name = "imap-proxy"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_addrs = ["10.0.0.21:143", "10.0.0.22:143"]
remote_use_proxy_protocol = true
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[[server]]
type = "pop3_proxy"
name = "pop3-proxy"
addr = ":995"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_addrs = ["10.0.0.21:110", "10.0.0.22:110"]
remote_use_proxy_protocol = true
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[[server]]
type = "managesieve_proxy"
name = "managesieve-proxy"
addr = ":4190"
tls = true
tls_use_starttls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
remote_addrs = ["10.0.0.21:4190", "10.0.0.22:4190"]
remote_use_proxy_protocol = true
connect_timeout = "5s"
master_sasl_username = "proxy"
master_sasl_password = "MASTER-SASL-PASSWORD"

[[server]]
type = "lmtp_proxy"
name = "lmtp-proxy"
addr = "10.0.0.10:24"
remote_addrs = ["10.0.0.21:24", "10.0.0.22:24"]
remote_use_proxy_protocol = true
connect_timeout = "5s"
```

What matters here:

- **The `[database]` and the Admin API go together.** A node that runs only proxies connects to PostgreSQL only if it also runs an Admin API or User API server (or a proxy with `lookup_local_users`). Without that connection the proxies could not check passwords, the auth cache would be unused, and maintenance would not be honored. The Admin API is bound to 127.0.0.1, and it is also how `sora-admin health status --backends` sees the proxies' view of the backends.
- `trusted_networks` lists the MTA. The LMTP proxy accepts connections only from that list; it is empty by default.
- `remote_addrs` is the same pair of backends in every proxy, with each protocol's port. Every proxy hashes a user to the same backend.
- `connect_timeout = "5s"` lets a dead backend be skipped quickly on a fast private network (the default is 30 seconds).
- Do not set `tls_verify` on the listeners: it would demand client certificates.
- `max_age = "12h"` bounds how long an old password keeps working through the auth cache after a password change. See [Proxies and Pools configuration](Config-Proxies-and-Pools#auth_cache).

Create the cache directory and start the proxy:

```sh
sudo install -d -o sora -g sora /var/lib/sora
sudo systemctl restart sora
```

## Step 3: point mail at the proxy

Point `mail.example.com` at `proxy1`'s public address, so clients reach it on 993, 995 and 4190.

Tell Postfix to deliver to the LMTP proxy, in `/etc/postfix/main.cf` (or your transport map):

```
virtual_transport = lmtp:inet:10.0.0.10:24
```

[Postfix Delivery setup](Setup-Postfix-Delivery) covers recipient checks and what Sora answers.

## Check that it works

**A login reaches a backend.** From any host, with a test account:

```sh
openssl s_client -quiet -crlf -connect mail.example.com:993
```

Type `a LOGIN anna@example.com PASSWORD`. You should get `a OK` from the backend. On `proxy1`, the log has a line `authentication complete` with the user's `address`, the `backend` (10.0.0.21:143 or 10.0.0.22:143) and `routing` (`consistent_hash`). The backend's log lines for that session show the client's own address, not 10.0.0.10.

**Every protocol picks the same backend.** Log in by POP3 on port 995 with the same account. The proxy's log names the same backend as for IMAP.

**Delivery works.** Send a message to the test account. The proxy logs `account lookup successful` for the recipient, and the message appears in the mailbox.

**The proxy sees both backends.** On `proxy1`:

```sh
sora-admin --config /etc/sora/config.toml health status --backends
```

It lists each proxy server (`IMAP-imap-proxy`, `POP3-pop3-proxy`, ...) with both backends as `HEALTHY`.

**Failover.** Stop Sora on `backend2` and log in as a user that was on it. The first attempts may take up to `connect_timeout`; after three failed connections `backend2` shows as `UNHEALTHY` and new logins go to `backend1` at once. Start `backend2` again: within a minute it takes new users again. (Users who failed over stay on `backend1` only if the proxies have affinity, which needs a cluster.)

**Maintenance.** Drain a backend, using the IP the proxies know it by and the instance ID it logged:

```sh
sora-admin --config /etc/sora/config.toml backends maintenance on --host 10.0.0.22 --instance backend2 --reason "kernel update" --wait
```

When it returns, `backend2` has nothing left to upload and no session open. Stop it, do the work, start it, then:

```sh
sora-admin --config /etc/sora/config.toml backends maintenance off --host 10.0.0.22
```

Run these on the proxy node or a backend: any host whose config reaches the database.

## Going further

- **Two or more proxy nodes.** Give each the same proxy config (with its own `addr` for LMTP) and put them behind DNS or a load balancer that passes TCP through. The load balancer must not send PROXY headers: the mail proxies do not read them. Join the proxy nodes in a cluster ([Cluster setup](Setup-Cluster)) and set `enable_affinity = true` in every proxy block; users who failed over then stay put, and per-user connection limits apply across nodes.
- **TLS to the backends.** On each backend block set `tls = true` with a certificate (and `tls_use_starttls = true` if you want STARTTLS on the same port). On each proxy block set `remote_tls = true`, `remote_tls_verify = true` (and `remote_tls_use_starttls = true` for STARTTLS). For a private CA, `remote_tls_ca_file` works only on `pop3_proxy`; for the other proxies use a `[[pool]]` block with `remote_tls_ca_file` instead of `remote_addrs`.
- **More backends.** Add the backend to `remote_addrs` of every proxy and restart the proxies. About a third of the users move to the new backend when a third backend joins; their mail is in the shared database and bucket, so nothing has to be copied.
- **Users in your own system, or backends with separate databases.** Use a lookup API and named pools: [Backend Pools setup](Setup-Backend-Pools).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Every IMAP, POP3 or ManageSieve login fails; the proxy logs `session panic recovered` and, at startup, `Skipping database initialization` | The proxy node has no database connection. | Add the `http_admin_api` server (or `lookup_local_users`) as in step 2. |
| `NO [UNAVAILABLE] Backend server authentication failed`; proxy logs `Backend authentication failed` | `master_sasl_username` or `master_sasl_password` differ between proxy and backend, or the proxy is not in `master_sasl_allowed_networks`. | Make them equal; check the allowed networks. |
| `NO [UNAVAILABLE] Backend server temporarily unavailable`; proxy logs `Failed to connect to backend` | No backend reachable: firewall, wrong port, or Sora stopped on the backends. | Check `sora-admin health status --backends` and the firewall. |
| Backend logs `PROXY protocol: rejecting connection from TRUSTED peer` | The backend listener has `proxy_protocol = true` but the proxy does not send the header. | Set `remote_use_proxy_protocol = true` in that proxy block, or remove `proxy_protocol` from the backend. |
| Backend refuses to start: `proxy_protocol is enabled ... but [servers] trusted_networks is empty` | `proxy_protocol` without trusted networks. | Add the proxy addresses to the backend's `trusted_networks`. |
| Backend logs show 10.0.0.10 as the client address | The backend does not trust the proxy, or no client address is sent. | Add the proxy to the backend's `trusted_networks`; set `remote_use_proxy_protocol` on the proxy and `proxy_protocol` on the backend. |
| Postfix: `connection refused` or the connection closes at once; proxy logs `LMTP Proxy: Connection rejected - not from trusted network` | The MTA is not in the proxy node's `trusted_networks`. | Add it. |
| Proxy logs `Backend maintenance is not honored on this node` | No database connection on the proxy node. | As in the first row. |
| `sora-admin health status --backends` fails with `HTTP API address not configured (set http_api_addr in config)`, or with an authorization error | `[admin_cli]` is missing (the message names an old key; the keys are `[admin_cli] addr` and `api_key`), or its `api_key` differs from the Admin API server's. | Add `[admin_cli]` as in step 2, with the same key as the `http_admin_api` block. |
| Clients get a certificate error from a load balancer in front, or garbage at login | The load balancer sends PROXY headers to a mail proxy. | Turn PROXY headers off for those ports; the mail proxies do not read them. |
