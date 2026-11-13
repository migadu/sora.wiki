This page covers the settings of the four mail protocol servers: the `[servers]` section and the `[[server]]` blocks of type `imap`, `pop3`, `lmtp` and `managesieve`. It is for operators who set up listeners, tune limits and timeouts, or work around client bugs. Each group of keys has a table with the type, the default and what the key does, then advice. The full reference, with every reply text and edge case, is [PROTOCOLS.md](https://github.com/migadu/sora/blob/main/docs/PROTOCOLS.md); what clients see is explained on [Protocol Support](Protocol-Support).

Proxy server types (`imap_proxy` and the others) are on [Proxies and Pools configuration](Config-Proxies-and-Pools). Certificates are on [TLS configuration](Config-TLS), and login checks and rate limits on [Authentication and Limits configuration](Config-Authentication-and-Limits).

## How server blocks work

Each listener is one `[[server]]` block. You can have as many as you need, including several of the same type, for example IMAP on 993 with TLS and on 143 with STARTTLS.

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true
```

- `type`, `name` and `addr` are required. A block missing any of them is **skipped without an error**, so check the startup log for each server's "listening" line.
- `name` must be unique on the node. It appears in logs, in the `server_name` label of metrics, and in `sora-admin` connection listings. A reload matches blocks by name.
- `addr` must be unique on the node. Use `host:port`, or `:port` for every interface.
- Sub-settings use dotted keys, such as `timeouts.command_timeout = "30m"` or `limits.thread_max_messages = 50000`. In TOML, write all dotted keys of a block before any `[[server.client_filters]]` or `[server.lookup_cache]` header: keys after such a header belong to that sub-table.
- A key Sora does not know is ignored and listed in a startup warning (`contains unknown keys that will be ignored`). Read those warnings after every change: a typo leaves the default in place.
- Durations are Go durations (`30s`, `5m`, `1h30m`) or a whole number of days (`7d`). Sizes are `b`, `kb`, `mb` or `gb`, in binary multiples (`25mb` is 26,214,400 bytes).

## `[servers]`

```toml
[servers]
trusted_networks = ["10.0.0.5/32", "10.0.0.6/32"]
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `trusted_networks` | list of CIDR | `[]` | The hosts allowed to tell Sora a client's real address, and to skip some limits. |

On the protocol servers, a host in `trusted_networks` may:

- send a PROXY protocol header (required on listeners with `proxy_protocol = true`);
- send XCLIENT (POP3, LMTP) or the forwarding fields of the IMAP `ID` command;
- skip the `max_connections_per_ip` limit (`max_connections` still applies);
- skip auth rate limiting, unless `auth_rate_limit.exempt_networks` says otherwise;
- deliver over LMTP.

Advice:

- List only your proxies and load balancers, as single addresses where you can. A host in this list can claim any client address and is exempt from per-IP limits.
- Sora warns at startup when the list holds a whole private range such as `10.0.0.0/8`, and refuses to start when a listener has `proxy_protocol = true` while the list is empty.
- An empty list suits a single server with no proxy or load balancer in front. LMTP then accepts delivery from loopback and the private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.

## A complete example

One host serving all four protocols, with certificates from files. Clients use 993, 995 and 4190; Postfix on the same host delivers over LMTP on loopback.

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
max_connections = 5000
max_connections_per_ip = 50
max_connections_per_user = 20
timeouts.min_bytes_per_minute = 512

[[server]]
type = "pop3"
name = "pop3s"
addr = ":995"
tls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"
max_connections = 1000
max_connections_per_ip = 20

[[server]]
type = "managesieve"
name = "sieve"
addr = ":4190"
tls = true
tls_use_starttls = true
tls_cert_file = "/etc/sora/tls/fullchain.pem"
tls_key_file = "/etc/sora/tls/privkey.pem"

[[server]]
type = "lmtp"
name = "lmtp"
addr = "127.0.0.1:24"
max_message_size = "50mb"
```

At startup each server logs a line such as `IMAP server listening with TLS` with its name and address. A full single-host walkthrough is on [Single Server setup](Setup-Single-Server).

## Listener and TLS

| Key | Type | Default | Meaning |
|---|---|---|---|
| `tls` | bool | `false` | Use TLS on this listener. |
| `tls_use_starttls` | bool | `false` | With `tls = true`: a plaintext port that offers STARTTLS (STLS on POP3) instead of TLS from the first byte. Ignored, with a warning, without `tls = true`. |
| `tls_cert_file`, `tls_key_file` | path | none | PEM files when you do not use the global `[tls]` section. |
| `tls_default_domain` | string | none | Certificate name for clients that send no SNI, with the global `[tls]` section. |
| `tls_verify` | bool | `false` | Has no effect: these servers never ask for client certificates. |
| `insecure_auth` | bool | `false` | Allow login before STARTTLS. Only matters on a STARTTLS listener. |

Plaintext login is allowed whenever `tls = false`, whatever `insecure_auth` says. That suits a backend that only your proxies reach over a private network. Sora logs `plaintext authentication is allowed without TLS on a publicly reachable address` when such a listener binds to a public address. On a STARTTLS listener with `insecure_auth = false`, IMAP shows `LOGINDISABLED` and POP3 and ManageSieve refuse login until the client upgrades.

When both the global `[tls]` section and per-server files are set, IMAP and POP3 use the global certificate, while LMTP and ManageSieve use the files. Everything else about certificates is on [TLS configuration](Config-TLS).

## PROXY protocol

| Key | Type | Default | Meaning |
|---|---|---|---|
| `proxy_protocol` | bool | `false` | Require a PROXY protocol header (v1 or v2) on every connection. |
| `proxy_protocol_timeout` | duration | `5s` | How long to wait for the header. |

Turn this on when a load balancer such as HAProxy, or a Sora proxy with `remote_use_proxy_protocol`, sits in front of the listener. Every connection must then come from a host in `trusted_networks` and start with a header; anything else is closed. Sora uses the address in the header for logs and limits. Do not turn it on for a listener that clients reach directly: their connections would all be refused.

## Connection limits

| Key | Type | Default | Applies to | Meaning |
|---|---|---|---|---|
| `max_connections` | int | `0` (no limit); LMTP `1000` | all | Open connections on this listener. |
| `max_connections_per_ip` | int | `0` (no limit) | IMAP, POP3, ManageSieve | Open connections from one address. Hosts in `trusted_networks` are exempt. Off when `proxy_protocol = true`. LMTP ignores it. |
| `max_connections_per_user` | int | `0` (no limit) | IMAP | Logged-in sessions of one account on this server. |
| `max_connections_per_user_per_ip` | int | `0` (no limit) | IMAP | The same, from one address. |

- A connection over `max_connections` or `max_connections_per_ip` is closed at once, without a greeting.
- On IMAP, a login over a per-user limit gets `NO [LIMIT] Maximum connections reached`. On POP3 and ManageSieve the per-user keys are only counted, not enforced.
- The per-user limits on a backend count this one server only. Behind a proxy, the per-user-per-IP count sees the proxy's address, not the client's. Cluster-wide per-user limits belong on the proxies; see [Proxies and Pools configuration](Config-Proxies-and-Pools).
- Set `max_connections` with your memory and file-descriptor limits in mind. A modest `max_connections_per_ip` (tens) catches a runaway client without hurting an office behind one address.

The security side of these limits is on [Security Features](Security-Features).

## Timeouts

| Key | Type | Default | Meaning |
|---|---|---|---|
| `timeouts.command_timeout` | duration | IMAP `30m`, POP3 `10m`, ManageSieve `3m` | How long a client may stay silent between commands. Not read by LMTP, which uses a fixed 5 minutes. |
| `auth_idle_timeout` | duration | `2m` | How long a POP3 or ManageSieve client may stay silent before it logs in. Written at the top level of the block, not under `timeouts`. IMAP uses a fixed 30 seconds instead. |
| `timeouts.absolute_session_timeout` | duration | `24h` | Longest session, however active. `"0"` removes the limit. Not read by LMTP. |
| `timeouts.min_bytes_per_minute` | int | `0` (off) | Slow-client guard; see below. Not read by LMTP. |

Advice:

- Keep the IMAP and POP3 defaults. They are the minimums of RFC 3501 and RFC 1939, and clients that poll every 10 to 15 minutes rely on them.
- Keep IMAP `command_timeout` below `35m`. The IMAP library closes idle connections at 35 minutes on its own, silently; Sora warns at startup when the setting is at or above that.
- `min_bytes_per_minute = 512` is a reasonable value. A connection is closed after two one-minute windows in a row in which the client sent bytes, fewer than this, and no command completed. It starts two minutes after the connection opens. Quiet clients, polling clients and IMAP IDLE are not affected.

### Per-command timeouts

These cap the work one command may make the server do. They are safety nets well above normal run times. `"0"` turns one off.

| Key | Default |
|---|---|
| `timeouts.imap_command_timeouts.search`, `.sort`, `.thread`, `.multi_search` | `30s` each |
| `timeouts.imap_command_timeouts.fetch` | `0` (no cap: a FETCH lasts as long as a slow client takes to download) |
| `timeouts.imap_command_timeouts.store` | `15s` |
| `timeouts.imap_command_timeouts.copy`, `.move` | `30s` each |
| `timeouts.imap_command_timeouts.rename` | `60s` |
| `timeouts.pop3_command_timeouts.stat`, `.list`, `.uidl`, `.dele` | `10s` each |
| `timeouts.pop3_command_timeouts.retr`, `.top` | `30s` each (loading the body only, not sending it) |
| `timeouts.pop3_command_timeouts.quit` | `15s` (the deletions at QUIT) |
| `timeouts.managesieve_command_timeouts.listscripts`, `.getscript`, `.putscript`, `.checkscript`, `.setactive`, `.deletescript`, `.renamescript`, `.havespace` | `10s` each |
| `timeouts.lmtp_command_timeouts.rcpt` | `10s` (recipient lookup) |
| `timeouts.lmtp_command_timeouts.data` | `60s` (Sieve, storing and the database write, after the data has arrived) |

A command that runs out of time is cancelled and gets a temporary error, usually `NO [UNAVAILABLE]` on IMAP, `-ERR [SYS/TEMP]` on POP3, `NO (TRYLATER)` on ManageSieve and `451` on LMTP. The client or MTA can retry. Logins are not covered: the auth rate limiter paces them.

## Authentication keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `master_username`, `master_password` | string | none | A master login of the form `user@example.com@<master_username>` with the master password. |
| `master_sasl_username`, `master_sasl_password` | string | none | A master SASL identity that may log in as any user. This is how Sora proxies log in to backends. |
| `master_sasl_allowed_networks` | list of CIDR | none (any host) | The hosts allowed to use the master SASL identity. List your proxies. |
| `auth_rate_limit.*` | table | off | Delays and blocks after failed logins. Turn on with `auth_rate_limit.enabled = true`. |
| `lookup_cache.*` | table | on | In-memory cache of verified logins on this server. |

These apply to IMAP, POP3 and ManageSieve; LMTP has no login. Startup fails if a master user name is set without its password. All of them are explained on [Authentication and Limits configuration](Config-Authentication-and-Limits) and [Authentication](Authentication).

One trap: `lookup_cache` is on when you do not mention it. If you set any `lookup_cache` key, for example `lookup_cache.positive_ttl = "10m"`, also set `lookup_cache.enabled = true`, or the cache is turned off.

## IMAP keys

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true
append_limit = "50mb"
limits.session_memory_limit = "200mb"
limits.search_rate_limit_per_min = 120
enable_preview = true
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `append_limit` | size | `25mb` | Largest message a client may save (APPEND). Advertised as `APPENDLIMIT`. `"0"` also means 25 MiB. |
| `limits.session_memory_limit` | size | `100mb` | Memory one session may hold for message bodies, saved messages, search results and previews. `"0"` removes the limit. |
| `limits.search_rate_limit_per_min` | int | `60` | Expensive searches (body and header text, large SORT and THREAD, multi-folder search) one account may run per window. `0` turns the limit off. |
| `limits.search_rate_limit_window` | duration | `1m` | The window for the line above. |
| `limits.search_rate_limit_burst` | int | same as per-window value | Searches allowed back to back. |
| `limits.thread_max_messages` | int | `50000` | Most matching messages one THREAD may process. `0` or less keeps the default. |
| `enable_preview` | bool | `false` | Offer message previews (RFC 8970). |
| `limits.preview_s3_per_min` | int | `300` | Previews per account per minute that may download a body from S3. `0` removes the limit. |
| `limits.preview_s3_burst` | int | 200, or less if the per-minute value is lower | Such downloads allowed back to back. |
| `limits.preview_s3_node_per_min` | int | `3000` | The same for the whole server. `0` removes the limit. |
| `limits.preview_s3_max_size` | size | `[local_cache] max_object_size` | Largest message downloaded for a preview. |
| `id_name`, `id_version`, `id_vendor`, `id_support_url` | string | `Sora`, the build version, `Migadu-Mail GmbH`, `https://migadu.com` | The answer to the client's `ID` command. |

Advice:

- Raise `append_limit` together with the size limits of your SMTP submission server, so a message a user can send can also be saved to Sent.
- `session_memory_limit` must be at least as large as the biggest message users open, or such messages fail with `NO [UNAVAILABLE] Message too large for the session memory limit`.
- Search costs and the search limits are explained on [Search](Search).
- Turn previews on only if your webmail or clients use them. `PREVIEW (LAZY)` never touches S3; previews without LAZY can.

### Client filters and capability control

Some clients mishandle some IMAP extensions. Three keys change what the IMAP server advertises:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `disabled_caps` | list | none | Capabilities hidden from every client. |
| `additional_caps` | list | none | Extra tokens shown to every client, verbatim. |
| `client_filters` | array of tables | none | Capabilities hidden from matching clients only. |

A client filter matches by the name and version the client sends in its `ID` command, or by its JA4 TLS fingerprint:

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true

[[server.client_filters]]
client_name = "^ExampleMail$"
client_version = "^1\\."
disable_caps = ["CONDSTORE"]
reason = "ExampleMail 1.x mishandles MODSEQ"

[[server.client_filters]]
ja4_fingerprints = ["^t13d1516h2_8daaf6152771_"]
disable_caps = ["IDLE"]
reason = "A client with this TLS stack drops IDLE"
```

| Filter key | Meaning |
|---|---|
| `client_name` | Regular expression for the `ID` name. |
| `client_version` | Regular expression for the `ID` version. |
| `ja4_fingerprints` | List of regular expressions for the JA4 fingerprint. The key is plural and takes a list. |
| `disable_caps` | Capabilities to hide. |
| `reason` | A note for the log. |

How matching works:

- A filter matches when one of its JA4 patterns matches, **or** when its name and version patterns both match. A pattern left out counts as matching. A client that sends no `ID` never matches a name or version pattern.
- Every matching filter applies.
- The JA4 fingerprint comes from the TLS handshake (implicit TLS or STARTTLS), from a PROXY v2 header, or from a Sora proxy's `ID` forwarding. A JA4 filter therefore works before the client says anything, and even the greeting is filtered. A name filter applies when the client sends `ID`.
- A pattern that does not compile skips the whole filter, with only a debug log line. Test new patterns.
- When a filter applies, the session logs `capability filters applied` with the client and what was removed.

Things to know about `disabled_caps` and `disable_caps`:

- Only capabilities Sora lists itself can be removed: for example `IDLE`, `CONDSTORE`, `QRESYNC`, `ESEARCH`, `SORT`, `MOVE`, `NOTIFY`, `METADATA`, `LITERAL+`, `BINARY`, `PREVIEW`, `IMAP4rev2`. The full list is in [PROTOCOLS.md](https://github.com/migadu/sora/blob/main/docs/PROTOCOLS.md). `STARTTLS`, `LOGINDISABLED`, `AUTH=PLAIN`, `SASL-IR`, `UNSELECT`, `ENABLE`, `UTF8=ACCEPT`, `LIST-EXTENDED`, `ACL` and `APPENDLIMIT` cannot be removed.
- IMAP4rev2 includes `IDLE`, `ESEARCH`, `MOVE`, `NAMESPACE`, `UIDPLUS` and several others. A **client filter** that removes one of these also removes `IMAP4rev2` for that client, so it really loses the feature. **`disabled_caps` does not**: to hide one of these from everyone, list `IMAP4rev2` too, for example `disabled_caps = ["IMAP4rev2", "IDLE"]`.
- Never remove both `IMAP4rev1` and `IMAP4rev2`.

`additional_caps` exists for clients that switch features on by vendor token. For example, eM Client shows custom keywords as tags only for servers it believes are IceWarp, and `additional_caps = ["X-ICEWARP-SERVER"]` makes it believe so. Every client sees the token, so use it sparingly. Behind a proxy, set it on both the proxy and the backend blocks: the proxy shows its own before login, the backend's after.

Changes to these keys need a restart.

## POP3 keys

POP3 uses the common keys above and `limits.session_memory_limit` (default `100mb`). It has no keys of its own. The `EXPIRE` value it shows clients comes from `[cleanup] max_age_restriction` ([Storage configuration](Config-Storage)).

## LMTP keys

```toml
[[server]]
type = "lmtp"
name = "lmtp"
addr = "10.0.0.20:24"
max_message_size = "50mb"
limits.redirect_rate_limit = 100
```

| Key | Type | Default | Meaning |
|---|---|---|---|
| `max_message_size` | size | `50mb` | Largest incoming message. Larger ones get `552 5.3.4`. `"0"` also means 50 MiB. |
| `limits.redirect_rate_limit` | int | `100` | Sieve redirects one account may make per window. Over it, the redirect is skipped and the message kept. `0` removes the limit. |
| `limits.redirect_rate_window` | duration | `1h` | The window for the line above. |
| `limits.max_redirect_hops` | int | `2` | A message redirected this many times is not redirected again (a mail-loop guard). `0` turns this check off. |

Advice:

- Bind LMTP to a private or loopback address and keep it off the internet. Who may deliver is decided by `[servers] trusted_networks` (see above).
- Keep `max_message_size` at or above your MTA's own size limit, or the MTA accepts mail that Sora then refuses.
- The LMTP server does not read `command_timeout`, `absolute_session_timeout`, `min_bytes_per_minute`, `auth_idle_timeout`, `session_memory_limit`, `max_connections_per_ip`, the per-user limits or any login key. Its idle timeout is a fixed 5 minutes, and a whole message must arrive within 5 minutes.
- `debug = true` logs each message's headers before Sieve runs. Use it only to debug filters.

Sieve itself is configured in `[sieve]`; see [Config Sieve, Relay and Sharing](Config-Sieve-Relay-and-Sharing). Postfix setup is on [Postfix Delivery setup](Setup-Postfix-Delivery).

## ManageSieve keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `max_script_size` | size | `16kb` | Largest Sieve script a client may upload. Advertised as `MAXSCRIPTSIZE`. |

The Sieve extensions ManageSieve offers, and checks scripts against, come from `[sieve] enabled_extensions`. A `supported_extensions` key on a `managesieve` block is not read.

## Advanced

| Key | Type | Default | Meaning |
|---|---|---|---|
| `listen_backlog` | int | `1024` when `0` | Length of the kernel's queue of connections waiting to be accepted. Raise it (4096 or more) on busy servers, together with the kernel's own limit (`net.core.somaxconn` on Linux). |
| `debug` | bool | `false` | IMAP: writes the protocol conversation to the log, with passwords masked but message content included. LMTP: logs message headers before Sieve. No effect on POP3 and ManageSieve. Keep it off in production. |
| `limits.max_auth_errors` | int | | Not read by these servers; it applies to proxies. |
| `timeouts.scheduler_shard_count` | int | | Not read. The timeout checker is tuned with `[timeout_scheduler] shard_count`; see [Logging and Metrics configuration](Config-Logging-and-Metrics). |

For 30 seconds after an IMAP, POP3 or ManageSieve listener starts, it accepts at most one connection every 5 milliseconds, so a restart does not hit the database with every client at once. This is fixed.

## Reloading

On SIGHUP, Sora re-reads the file and gives each running server its block, matched by `name`. These keys take effect for connections accepted after the reload; every other changed key is logged as needing a restart:

| Type | Reloaded keys |
|---|---|
| `imap`, `pop3` | `timeouts.command_timeout`, `timeouts.absolute_session_timeout`, `timeouts.min_bytes_per_minute`, `limits.session_memory_limit`, `master_sasl_username`, `master_sasl_password`, `master_sasl_allowed_networks` |
| `managesieve` | the same timeouts, `max_script_size`, and the three master SASL keys |
| `lmtp` | `max_message_size` |

Adding or removing a server block needs a restart. More on signals is on [Running in Production](Running-in-Production).

## Related pages

- [Protocol Support](Protocol-Support): what clients see on each protocol.
- [Configuration Overview](Configuration-Overview): the file as a whole.
- [TLS configuration](Config-TLS), [Authentication and Limits configuration](Config-Authentication-and-Limits), [Proxies and Pools configuration](Config-Proxies-and-Pools).
- [Security Features](Security-Features): why the limits and timeouts exist.
