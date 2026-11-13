This page lists the protections Sora puts on every connection, what each one does by default, and what a client or an attacker sees when it triggers. It is for operators who put Sora on the internet. Logins, password schemes and the login rate limiter are on [Authentication](Authentication). The full reference, with every reply and log line, is [SECURITY.md](https://github.com/migadu/sora/blob/main/docs/SECURITY.md). The keys are listed with their defaults on [Authentication and Limits configuration](Config-Authentication-and-Limits).

## The protections at a glance

| Protection | Default | Turn on or change with |
|---|---|---|
| TLS on a listener | off | `tls`, `tls_use_starttls` ([TLS configuration](Config-TLS)) |
| Logins before TLS | refused on a TLS listener; allowed on a listener without TLS | `insecure_auth` |
| Trusting a host to name the client's address | nobody | `[servers] trusted_networks` |
| Login rate limiting | off | `auth_rate_limit` ([Authentication](Authentication#rate-limiting-slowing-down-password-guessing)) |
| Total connections per listener | no limit (LMTP: 1000) | `max_connections` |
| Connections per IP | no limit | `max_connections_per_ip` |
| Sessions per user | no limit | `max_connections_per_user`, `max_connections_per_user_per_ip` |
| Idle timeout | IMAP 30 min, POP3 10 min, ManageSieve 3 min | `timeouts.command_timeout` |
| Maximum session length | 24 h | `timeouts.absolute_session_timeout` |
| Guard against slow clients | off | `timeouts.min_bytes_per_minute` |
| Memory per IMAP or POP3 session | 100 MiB | `limits.session_memory_limit` |
| IMAP APPEND size | 25 MiB | `append_limit` |
| LMTP message size | 50 MiB | `max_message_size` |
| Expensive IMAP searches | 60 per minute per account | `limits.search_rate_limit_per_min` |
| Metrics endpoint | open | `allowed_hosts`, `api_key` |
| Encryption of mail in S3 | off | `[s3] encrypt` |

Most of these are set per `[[server]]` block, so each listener can have its own values.

## Encryption on the wire

Every login mechanism Sora offers sends the password as it is, so logins must run inside TLS. The rule for each listener is simple:

- With `tls = false`, logins in plaintext are always allowed. Use this only for listeners on a private network, such as a backend that only your proxies reach.
- With `tls = true`, logins are refused until the connection is encrypted. On an implicit-TLS port (993, 995) that is from the first byte. On a STARTTLS port (`tls_use_starttls = true`), the client must run STARTTLS first, unless you set `insecure_auth = true`.

```toml
[[server]]
type = "imap"
name = "imap-starttls"
addr = ":143"
tls = true
tls_use_starttls = true
# insecure_auth = false   (the default)
```

Before STARTTLS such a port advertises `LOGINDISABLED` (IMAP), leaves out `USER` (POP3), or shows `"SASL" ""` (ManageSieve). A login attempt gets `NO [PRIVACYREQUIRED] ...`, `-ERR Authentication requires TLS. Use STLS first`, or `NO "Authentication not permitted on insecure connection. Use STARTTLS first."`.

If a listener on a public address allows plaintext logins, Sora warns at startup:

```
plaintext authentication is allowed without TLS on a publicly reachable address; configure TLS or set insecure_auth=false
```

On a `tls = false` listener, only TLS fixes this. Certificates and Let's Encrypt are on [TLS configuration](Config-TLS) and [Let's Encrypt setup](Setup-Lets-Encrypt).

## Who may tell Sora a client's address

Behind a load balancer or a proxy, Sora sees the balancer's address, not the client's. `[servers] trusted_networks` names the hosts Sora believes when they pass on the client's address:

```toml
[servers]
trusted_networks = ["10.20.0.5/32", "10.20.0.6/32"]
```

It is empty by default: nobody is trusted. List only your own proxies and balancers. Sora warns at startup if an entry covers a whole private range such as `10.0.0.0/8`, because every host on that network could then fake addresses and skip rate limits.

What the list does:

| Effect | Detail |
|---|---|
| PROXY protocol | A listener with `proxy_protocol = true` takes connections only from these hosts. |
| Forwarded client address | IMAP ID forwarding and POP3 or LMTP XCLIENT are honoured only from these hosts. |
| Per-IP connection limit | These hosts do not count against `max_connections_per_ip`. |
| Rate limiting | These hosts are exempt, unless `auth_rate_limit.exempt_networks` is set. |
| LMTP backend | Only these hosts may deliver. **If the list is empty**, the LMTP backend accepts localhost and the private ranges instead. |
| LMTP proxy | Only these hosts may deliver. **If the list is empty, nobody can.** |

The list is read at startup. After a change, restart Sora; a reload only logs a warning.

**The PROXY protocol.** A load balancer such as HAProxy can send the client's address in front of each connection. Turn it on per listener:

```toml
[[server]]
type = "imap"
name = "imap"
addr = ":143"
proxy_protocol = true
proxy_protocol_timeout = "5s"
```

Then every connection must come from a trusted host and start with a PROXY header within 5 seconds, or Sora closes it. Sora refuses to start if `proxy_protocol` is on and `trusted_networks` is empty. It works on the `imap`, `pop3`, `managesieve` and `lmtp` backends and on the User API. The mail proxies (`imap_proxy`, `pop3_proxy`, `managesieve_proxy`, `lmtp_proxy`) do not read PROXY headers, so put them where they see the client's own address.

## Connection limits

| Key | Default | Counts |
|---|---|---|
| `max_connections` | no limit (LMTP: 1000) | open connections on the listener |
| `max_connections_per_ip` | no limit | open connections from one client address |
| `max_connections_per_user` | no limit | logged-in sessions of one account |
| `max_connections_per_user_per_ip` | no limit | logged-in sessions of one account from one address |

A connection over the total or per-IP limit is closed before any greeting, without a reason. This is on purpose: it does not tell a flooder where the limit is.

The per-user limits are where they matter most on proxies. There they count across the cluster and need [cluster mode](Clustering); without it they are not enforced. On the IMAP backend they count per listener and the client gets `NO [LIMIT] Maximum connections reached`; the POP3 and ManageSieve backends only log them. Behind proxies, a backend sees the proxy's address, so set the per-user limits on the proxies.

Trusted hosts do not count against the per-IP limit, and a listener with `proxy_protocol = true` does not apply it.

For 30 seconds after start, each IMAP, POP3 and ManageSieve backend and each mail proxy accepts about 200 connections per second at most, to spread the reconnect wave after a restart.

## Timeouts and slow clients

```toml
[[server]]
type = "imap"
name = "imap"
addr = ":993"
tls = true

[server.timeouts]
command_timeout = "30m"
absolute_session_timeout = "24h"
min_bytes_per_minute = 512
```

- **Idle timeout** (`command_timeout`): closes a connection that has been silent this long. Defaults: IMAP 30 minutes, POP3 10 minutes, ManageSieve 3 minutes. IMAP clients in IDLE are safe: the server sends `* OK Still here` every 2 minutes.
- **Session length** (`absolute_session_timeout`): closes any connection after this long. Default 24 hours (LMTP proxy: 5 minutes). `0` turns it off.
- **Before login** (`auth_idle_timeout`): how long a client may sit idle before it logs in. Default 2 minutes. The IMAP backend's own library allows only 30 seconds per command before login.
- **Slow clients** (`min_bytes_per_minute`): a "slowloris" attacker holds connections open by sending a command one byte at a time. With this set, a connection that, for two minutes in a row, sends a few bytes but never completes a command is closed. Clients that poll with a small command every few seconds are not affected. It is off by default; `512` is a good value for public listeners.

The client gets a goodbye before the close, such as `* BYE [UNAVAILABLE] Idle timeout, please reconnect` on IMAP. Watch `sora_connection_timeouts_total`, labelled with the reason (`idle`, `session_max`, `slow_throughput`).

On POP3 and ManageSieve backends, `command_timeout = "0"` does not turn the idle timeout off; the protocol library's own default (10 or 30 minutes) applies. On IMAP, values of 35 minutes or more are capped at 35 by the IMAP library, and Sora warns at startup.

LMTP backends use fixed limits: 5 minutes to read from the client and 2 minutes to write.

Expensive commands also have a hard time limit each, such as 30 seconds for a `SEARCH`; see [Protocol Support](Protocol-Support).

## Limits on failed logins

Besides the rate limiter, some listeners close a connection that fails too often:

| Listener | Limit |
|---|---|
| IMAP backend | none; the rate limiter paces logins |
| POP3 backend | 4 errors, including failed logins, then `-ERR Too many errors, closing connection`. Each error also waits 3 s times the number of errors so far. |
| ManageSieve backend | 10 errors, then `BYE "Too many errors, closing connection"` |
| IMAP, POP3 and ManageSieve proxies | `limits.max_auth_errors` (default 2) protocol errors before login, such as unknown commands. Wrong passwords do not count. |

## Memory and size limits

**Session memory.** `limits.session_memory_limit` (default `100mb`, `0` for no limit) caps the message data one IMAP or POP3 session may hold at once. A request that does not fit gets a temporary error such as `NO [UNAVAILABLE] Message too large for the session memory limit` (IMAP) or `-ERR [SYS/TEMP] Message too large to retrieve in this session` (POP3). Raise it if legitimate users with large messages hit it; `sora_session_memory_limit_exceeded_total` counts the cases.

**Message and script sizes.**

| Key | Applies to | Default | Over the limit |
|---|---|---|---|
| `append_limit` | IMAP | `25mb` | `NO [TOOBIG] ...` |
| `max_message_size` | LMTP | `50mb` | `552 5.3.4 message size exceeds maximum allowed size of ... bytes` |
| `max_script_size` | ManageSieve | `16kb` | `NO (QUOTA/MAXSIZE)` |

`0` does not mean "no limit" for `append_limit` or `max_message_size`: it gives the default. Write sizes in lower case (`25mb`); `25MB` does not parse.

## Search limits

IMAP searches through message text are expensive. Each account may run 60 of them per minute by default (`limits.search_rate_limit_per_min`); searches by flags, dates, sizes or UIDs are free. Over the limit, and for a search that matches more than 100,000 messages, the client gets `NO [LIMIT]`. See [Search](Search).

## The metrics endpoint and the APIs

The Prometheus endpoint shows per-domain activity and much internal state, and it is **open unless you restrict it**:

```toml
[[server]]
type = "metrics"
name = "metrics"
addr = "10.20.0.7:9090"
path = "/metrics"
allowed_hosts = ["10.20.0.50/32"]   # your Prometheus server
api_key = "a-long-random-token"      # sent as "Authorization: Bearer ..."
```

`allowed_hosts` is checked against the real TCP peer; forwarded headers are ignored. The endpoint is always plain HTTP. Sora warns at startup if it is open on a public address. See [Logging and Metrics configuration](Config-Logging-and-Metrics).

The Admin API refuses to start without an `api_key` of at least 16 characters, and the User API without a `jwt_secret` of at least 32 bytes. Keep the Admin API on a private address. See [HTTP APIs configuration](Config-HTTP-APIs).

## Encrypting stored mail

Sora can encrypt message bodies before it uploads them to S3:

```toml
[s3]
encrypt = true
encryption_key = "..."   # 64 hex characters: openssl rand -hex 32
```

Bodies in S3 are then AES-256-GCM ciphertext. The copies on the node's disk (waiting for upload, and the local cache) and the data in PostgreSQL stay unencrypted. **If you lose the key, the encrypted mail is gone.** Keep a copy away from the servers and use the same key on every node. See [Mail Storage](Mail-Storage) and [Storage configuration](Config-Storage).

## Per node or cluster-wide

| Protection | Scope |
|---|---|
| Login rate limits and blocks | each listener on each node; never shared |
| `max_connections`, `max_connections_per_ip` | each listener on each node |
| Per-user limits on proxies | the whole cluster |
| Per-user limits on backends | each listener |
| Search rate limit | each IMAP listener on each node |
| Timeouts, memory and error limits | each connection |

An attacker who spreads attempts over several nodes meets each node's limits separately. See [Clustering](Clustering).

## Startup warnings to look for

After each configuration change, read the startup log. Sora refuses to start for the worst mistakes (PROXY protocol without trusted networks, a master username without a password, weak API secrets) and warns about these:

- `plaintext authentication is allowed without TLS on a publicly reachable address; ...`
- `metrics endpoint is served without access control on a publicly reachable address; ...`
- `... master SASL enabled without master_sasl_allowed_networks; ...`
- `trusted_networks includes whole private ranges ...`
- `IMAP: command_timeout is at or above the protocol library's 35m read deadline; ...`

## A hardening checklist

1. Give every listener that clients reach `tls = true`, and keep `insecure_auth = false`.
2. Keep backend, LMTP and Admin API ports reachable only from your own hosts.
3. Set `trusted_networks` to your proxies and balancers only. Every node with an LMTP proxy needs it.
4. Turn on `auth_rate_limit` where clients log in.
5. Set `master_sasl_allowed_networks` on backends to your proxy addresses.
6. Set `max_connections` and `max_connections_per_ip` on public listeners; set per-user limits on the proxies.
7. Set `min_bytes_per_minute = 512` on public IMAP, POP3 and ManageSieve listeners.
8. Restrict the metrics endpoint.
9. Keep passwords in bcrypt.
10. If you encrypt S3, back up the key.
