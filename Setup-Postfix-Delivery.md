This page sets up Postfix to hand incoming mail to Sora over LMTP, the protocol a mail transfer agent uses to pass messages to the mail store. It covers the Sora listener, the network trust Sora needs, the Postfix `main.cf` and `master.cf` settings, rejecting unknown recipients while the sender is still connected, encrypting the LMTP leg, and delivering through an `lmtp_proxy` when you have several backends. It ends with what Sora answers in each case and how to fix common problems. It is for operators who already run Postfix for their domains. The LMTP server itself is described in [PROTOCOLS.md](https://github.com/migadu/sora/blob/main/docs/PROTOCOLS.md); its keys are on [Protocol Servers configuration](Config-Protocol-Servers).

## What you get

- Postfix accepts mail for `example.com` on port 25 as before, and hands every message for that domain to Sora on port 24 over LMTP.
- Postfix asks Sora whether each recipient exists before it accepts the message, so mail for unknown addresses is refused during the SMTP conversation instead of bounced later.
- Sora runs each user's Sieve filters at delivery. Spam marked with `X-Spam: Yes` lands in Junk, and `alice+news@example.com` lands in a `news` folder ([Sieve and Vacation](Sieve-and-Vacation)).
- Each delivered message carries a `Delivered-To:` header and a `Received:` header from Sora.

This page does not cover MX records, spam filtering, SPF, DKIM or DMARC, or submission from users' mail clients.

## Before you start

- A working Sora backend with an `lmtp` server, its database and S3 storage. See [Single Server setup](Setup-Single-Server).
- The accounts you want to receive mail for, created with `sora-admin accounts create` ([Admin Tool](Admin-Tool)).
- Postfix 3.x, receiving mail for your domains. The examples use these addresses:

  | Host | Address |
  |---|---|
  | Postfix (`mx1.example.com`) | `10.0.0.10` |
  | Sora backend (`sora1.example.com`) | `10.0.0.20` |

- Postfix must reach the Sora host on TCP port 24. LMTP has no login: protect the port with your firewall as well as with Sora's own check.
- The domains Sora stores must not be in Postfix's `mydestination`; they become virtual mailbox domains below.

## How Sora treats an LMTP client

Know these four facts before you configure Postfix:

1. **Sora accepts LMTP connections only from trusted networks.** These are the addresses in `[servers] trusted_networks`. When that list is empty, Sora's LMTP server accepts the private ranges and localhost instead (`127.0.0.0/8`, `::1`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). Any other client gets `451 4.0.0 LMTP connections only allowed from trusted networks` in reply to `LHLO`.
2. **One recipient per transaction.** Sora advertises `LIMITS RCPTMAX=1` and answers a second `RCPT TO` in the same transaction with `452 4.5.3 Maximum limit of 1 recipients reached`. Postfix would retry that recipient later; tell Postfix to send one recipient at a time instead.
3. **Messages up to 50 MB by default.** A larger message is refused after `DATA` with `552 5.3.4 message size exceeds maximum allowed size of <n> bytes`. Sora's `LHLO` answer lists `SIZE` without a number, so Postfix cannot learn the limit in advance.
4. **Internationalized addresses work.** Sora advertises `SMTPUTF8` and also accepts non-ASCII addresses from a client that does not use the parameter.

Postfix's LMTP client sends neither XCLIENT nor a PROXY protocol header, and it does not need to: Sora records the Postfix host as the client in its `Received:` header, and Postfix's own `Received:` header above it names the original sender. Keep `proxy_protocol` **off** on the listener Postfix uses, or Sora waits for a header Postfix never sends.

## Step 1: Open the LMTP listener on Sora

In the Sora configuration on the backend:

```toml
[servers]
trusted_networks = ["10.0.0.10"]   # the Postfix host

[[server]]
type = "lmtp"
name = "lmtp"
addr = "10.0.0.20:24"
max_message_size = "50mb"
```

- `trusted_networks` takes single addresses and CIDR ranges. **List only the hosts that deliver mail or act as proxies**: the same list also lets those hosts set the client address over PROXY protocol and XCLIENT, and exempts them from login rate limits, on every server of this node. Once you set it, the private-range default no longer applies.
- **Check every entry.** If one entry is not a valid address or range, Sora's LMTP server accepts no connection at all, and says so only in a debug-level log line (`failed to parse trusted networks`).
- `max_message_size` defaults to `50mb`. `0` also means 50 MB. A reload (`SIGHUP`) applies a new value; `trusted_networks` needs a restart.
- Sora accepts up to 1000 LMTP connections at once by default (`max_connections`). There is no per-address limit for LMTP.

Restart Sora and check the log for `lmtp server listening` with `addr` `10.0.0.20:24`.

## Step 2: Point Postfix at Sora

In `/etc/postfix/main.cf`:

```text
# The domains Sora stores mail for
virtual_mailbox_domains = example.com, example.org

# Hand their mail to Sora over LMTP
virtual_transport = lmtp:inet:[10.0.0.20]:24

# Sora takes one recipient per LMTP transaction
lmtp_destination_recipient_limit = 1
```

Your `/etc/postfix/master.cf` already has the `lmtp` service. It looks like this (the chroot column may say `y` on your system):

```text
# service type  private unpriv  chroot  wakeup  maxproc command + args
lmtp      unix  -       -       n       -       -       lmtp
```

Postfix's default `message_size_limit` is 10240000 bytes (about 10 MB), below Sora's 50 MB. If you raise it, keep it at or below Sora's `max_message_size`, so that Postfix refuses an oversized message at the door instead of accepting it and bouncing it later.

Reload Postfix:

```sh
postfix check && postfix reload
```

### If the `lmtp` service already delivers somewhere else

`lmtp_destination_recipient_limit` applies to every destination of the `lmtp` service. To keep Sora's settings apart, add a service of its own to `master.cf`:

```text
sora      unix  -       -       n       -       -       lmtp
```

and use its name in `main.cf`:

```text
virtual_transport = sora:inet:[10.0.0.20]:24
sora_destination_recipient_limit = 1
```

## Step 3: Refuse unknown recipients during SMTP

Without this step, Postfix accepts mail for any address in your domains and Sora refuses unknown ones afterwards with `550 5.1.1 No such user here`. Postfix then has to bounce the message, often to a forged sender.

Postfix's recipient address verification asks Sora instead, while the sender is still connected. Postfix connects to Sora, sends `MAIL FROM` and `RCPT TO`, and disconnects before `DATA`. Sora answers `RCPT TO` exactly as it would for real mail.

Add `reject_unverified_recipient` to your recipient restrictions, after `reject_unauth_destination`, in `main.cf`. For example:

```text
smtpd_recipient_restrictions =
    permit_mynetworks,
    reject_unauth_destination,
    reject_unverified_recipient

# Refuse unknown recipients permanently (Postfix's default is 450)
unverified_recipient_reject_code = 550
```

Keep any restrictions you already have; only add the `reject_unverified_recipient` line in that position.

Things to know:

- Postfix caches the answers. An address checked before its account existed can stay refused for a while. To avoid caching "no such user" answers, add `address_verify_negative_cache = no`.
- If Sora cannot answer (the database is unreachable, the backend is in maintenance), the check is inconclusive and Postfix tells the sender to try again later. No mail is lost.
- Sora strips a `+tag` before it looks the address up, so `alice+news@example.com` is accepted when `alice@example.com` exists.

## Step 4 (optional): Encrypt the LMTP connection

On a network you do not trust, use STARTTLS between Postfix and Sora.

On Sora, both `tls` and `tls_use_starttls` are needed; with `tls = true` alone the listener expects TLS from the first byte, which Postfix's LMTP client does not do:

```toml
[[server]]
type = "lmtp"
name = "lmtp"
addr = "10.0.0.20:24"
max_message_size = "50mb"
tls = true
tls_use_starttls = true
tls_cert_file = "/etc/sora/tls/sora1.example.com.crt"
tls_key_file = "/etc/sora/tls/sora1.example.com.key"
```

With a global `[tls]` section you can leave out the two file keys ([TLS configuration](Config-TLS)).

In Postfix's `main.cf`:

```text
lmtp_tls_security_level = encrypt
```

## Step 5 (several backends): Deliver through an lmtp_proxy

With several backends, each user's mail must reach the backend that holds that user. A Sora `lmtp_proxy` does the routing: Postfix talks to the proxy, and the proxy forwards each recipient to the right backend. How the proxy picks a backend is on [Proxy and Routing](Proxy-and-Routing); a full setup is on [Proxy and Backends setup](Setup-Proxy-and-Backends).

On the proxy node (`10.0.0.15`):

```toml
[servers]
trusted_networks = ["10.0.0.10"]   # the Postfix host

[[server]]
type = "lmtp_proxy"
name = "lmtp-proxy"
addr = "10.0.0.15:24"
remote_addrs = ["10.0.0.21:24", "10.0.0.22:24"]
remote_use_xclient = true
max_message_size = "50mb"
```

On each backend:

```toml
[servers]
trusted_networks = ["10.0.0.15"]   # the lmtp_proxy host
```

And in Postfix's `main.cf`, point at the proxy:

```text
virtual_transport = lmtp:inet:[10.0.0.15]:24
lmtp_destination_recipient_limit = 1
```

Differences from talking to a backend directly:

- **The proxy has no private-range default.** It accepts connections only from `[servers] trusted_networks`; with an empty list it accepts none. A refused client is disconnected before any greeting.
- **The backends must trust the proxy.** `remote_use_xclient = true` makes the proxy pass the real client's address and name to the backend over XCLIENT. The backend uses them only when the proxy's address is in its `trusted_networks`; otherwise its `Received:` header names the proxy.
- **The proxy looks up each recipient** in the database (or through `remote_lookup`) before it picks a backend, so it needs `[database]` access unless every user is answered by the lookup service.
- **Unknown recipients** get `550 5.1.1 User unknown`. When the proxy uses `remote_lookup` without falling back to the database, `user_not_found_response = "tempfail"` changes that to `450 4.1.1 User unknown (temporary failure)`. When the user is not in the proxy's database and no backend is healthy, the proxy answers `450 4.1.1` too, so mail is retried rather than bounced.
- The proxy advertises `SIZE` with its own `max_message_size`, so Postfix learns the limit before it sends.

## Check that it works

1. **From the Postfix host, talk to Sora by hand.** You should see Sora's greeting, and the `LHLO` answer should list `SMTPUTF8` and `LIMITS RCPTMAX=1`:

   ```sh
   nc 10.0.0.20 24
   ```

   ```text
   220 sora1.example.com LMTP Service Ready
   LHLO mx1.example.com
   ```

   Then try an existing and an unknown recipient. Sora answers `250` for the existing one and `550 5.1.1 No such user here` for the unknown one:

   ```text
   MAIL FROM:<test@example.org>
   RCPT TO:<alice@example.com>
   RSET
   MAIL FROM:<test@example.org>
   RCPT TO:<nobody@example.com>
   QUIT
   ```

2. **Send a test message through Postfix** to an existing user, and watch Postfix's log for the delivery to `lmtp` (or your `sora` service) with `status=sent` and Sora's `250` answer.

3. **Look at the message in the mailbox** with an IMAP client. Its first headers come from Sora:

   ```text
   Delivered-To: alice@example.com
   Received: from mx1.example.com ([10.0.0.10])
   	by sora1.example.com with LMTP id <id>
   	for <alice@example.com>; <date>
   ```

   `Delivered-To` is the account's primary address, also when the mail was sent to an alias.

4. **Check unknown recipients are refused at the door.** Send to `nobody@example.com` from an outside server; Postfix should refuse the `RCPT TO` with a `550` that quotes Sora's answer.

5. **Check Sora's side.** Sora logs `message delivered` with the folder for each delivery, and counts it in `sora_messages_throughput_total{protocol="lmtp", operation="delivered"}` ([Monitoring](Monitoring)).

## What Sora answers

| Situation | Answer | Postfix does |
|---|---|---|
| Client not in trusted networks | `451 4.0.0 LMTP connections only allowed from trusted networks` (to `LHLO`) | Defers and retries |
| Backend in maintenance | `451 4.3.2 Server in maintenance, try again later` (to `MAIL FROM`) | Defers and retries |
| Sender address not valid | `553 5.1.7 Invalid sender` | Bounces |
| Recipient address not valid | `513 5.0.1 Invalid recipient` | Bounces |
| No such user (or the account is deleted) | `550 5.1.1 No such user here` | Bounces, or refuses during SMTP with step 3 |
| Database unreachable during the user lookup | `451 4.4.3 Temporary failure, please try again later` | Defers and retries |
| Second recipient in one transaction | `452 4.5.3 Maximum limit of 1 recipients reached` | Retries that recipient later |
| Message over `max_message_size` | `552 5.3.4 message size exceeds maximum allowed size of <n> bytes` | Bounces |
| Empty message | `550 5.6.0 empty message rejected: a message must contain at least headers` | Bounces |
| Message in a Sieve redirect loop | `550 5.4.6 routing loop detected (Delivered-To)` | Bounces |
| Local spool full or read-only | `452 4.3.1 Insufficient system storage` | Defers and retries |
| Delivery took longer than the `DATA` time limit | `451 4.3.0 Message processing timed out, please try again later` | Defers and retries |
| Sora shutting down | `421 4.2.1 service shutting down` | Defers and retries |
| Delivered, filtered, or discarded by the user's Sieve script | `250` | Done |

A Sieve `reject` in a user's script is also answered `250`: Sora drops the message without a bounce.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Postfix logs `said: 451 4.0.0 LMTP connections only allowed from trusted networks (in reply to LHLO command)` | The Postfix host is not in `[servers] trusted_networks`, or the list is empty and Postfix is not on a private address. | Add the Postfix host's address and restart Sora. |
| Every LMTP connection is refused, though the Postfix host is listed | One entry of `trusted_networks` is not a valid address or range, so Sora trusts none. | Fix the entry and restart. With `level = "debug"` the log shows `failed to parse trusted networks`. |
| Postfix logs `lost connection ... while receiving the initial server greeting` from an `lmtp_proxy` | The proxy closes connections from hosts not in its `trusted_networks`; it has no private-range default. | Add the Postfix host to `trusted_networks` on the proxy node. |
| The same symptom from a backend | `proxy_protocol = true` on the LMTP listener: Sora waits for a PROXY header Postfix never sends. | Turn `proxy_protocol` off on the listener Postfix uses. |
| Mail to several users of one domain is slow, and Postfix logs `452 4.5.3 Maximum limit of 1 recipients reached` | Postfix sends several recipients per transaction. | Set `lmtp_destination_recipient_limit = 1` (or `<service>_destination_recipient_limit = 1` for your own service). |
| Large messages bounce with `552 5.3.4` | The message is above Sora's `max_message_size`. | Raise `max_message_size`, or lower Postfix's `message_size_limit` so Postfix refuses such mail during SMTP. |
| A new account's mail is refused with `550` by Postfix for a while after creation | Postfix cached an earlier "no such user" answer from address verification. | Set `address_verify_negative_cache = no`, or wait for the cache entry to be refreshed. |
| Mail is deferred with `451 4.3.2 Server in maintenance` | The backend is in maintenance mode. | Expected during maintenance; Postfix retries. See [Proxy and Routing](Proxy-and-Routing). |
| Mail is deferred with `452 4.3.1 Insufficient system storage` | The local upload spool is full or read-only, or uploads to S3 are not keeping up. | Check disk space and the uploader ([Mail Storage](Mail-Storage)). |
| The backend's `Received:` header names the proxy, not Postfix | The backend does not trust the proxy for XCLIENT, or `remote_use_xclient` is off. | Add the proxy's address to `trusted_networks` on the backends, and set `remote_use_xclient = true` on the proxy. |
| Spam is not filed into Junk | The spam filter does not add `X-Spam: Yes`, or a user's Sieve script files the message itself. | Make the filter add that header; check the user's script ([Sieve and Vacation](Sieve-and-Vacation)). |
