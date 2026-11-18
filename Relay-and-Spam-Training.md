This page explains the two ways Sora sends data out: the **relay**, which carries Sieve redirects and vacation replies to an SMTP server or HTTP endpoint you choose, through a retry queue on local disk; and **spam training**, which reports messages users move into or out of Junk to your spam filter. It covers how each works, what to configure, how to watch the queue and how to recover messages that failed. It is for operators. The full reference is [RELAY.md](https://github.com/migadu/sora/blob/main/docs/RELAY.md), and every key is listed on [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing).

## Why Sora needs a relay

Sora stores and serves mail. It does not deliver mail to other servers on the internet. But two Sieve actions create outgoing mail:

- a **redirect**, which forwards a message to another address;
- a **vacation reply**, the automatic out-of-office answer.

Sora hands both to one relay: usually your outbound SMTP server, or an HTTP API that sends mail for you. **Without a relay, redirects do not happen (the message is stored where the rest of the script puts it, or in INBOX) and vacation replies are not sent.** When and why Sieve asks for them is on [Sieve and Vacation](Sieve-and-Vacation).

## How a message travels

```mermaid
flowchart LR
    D[Delivery on a backend] -->|enqueue| P[(pending/)]
    P --> W[Relay worker]
    W -->|SMTP or HTTP| R[Your relay]
    R -->|accepted| X[Removed from the queue]
    R -->|temporary failure| P
    R -->|permanent failure or out of attempts| F[(failed/)]
    F -->|after failed_retention, 7 days by default| Y[Deleted]
    F -->|sora-admin relay requeue| P
```

1. The backend that delivers the message writes the redirect or reply to a queue directory on its own disk.
2. A worker on the same backend sends it to the relay. New messages go out right away; the worker also checks the queue every minute.
3. If the relay accepts, the files are removed.
4. If the relay says "try later" or cannot be reached, the worker tries again later, waiting longer each time.
5. If the relay refuses for good, or the attempts run out, the message moves to the failed directory. By default it stays there for 7 days, then is deleted.

The queue lives on the backend's disk only. It is not shared between nodes and not stored in PostgreSQL. For a redirect without `:copy`, the queue file is **the only copy** of the message, so keep the queue on persistent storage.

## Setting up an SMTP relay

```toml
[relay]
type = "smtp"
smtp_host = "smtp.example.com:587"
smtp_tls = true
smtp_use_starttls = true
smtp_tls_verify = true
smtp_helo_host = "mx1.example.com"

[relay.queue]
path = "/var/spool/sora/relay"
```

Put this on every node that delivers mail (the backends with an `lmtp` or `http_admin_api` server), then restart. Sora refuses to start when `smtp_host` is missing or is not a `host:port` with a valid port; `sora-admin config validate` reports the same.

Things to get right:

- **The relay must accept mail from Sora without a password.** Sora has no SMTP AUTH: there is no user name or password setting. Allow the backends' IP addresses on the relay, or give Sora a client certificate (`smtp_tls_cert_file` and `smtp_tls_key_file`).
- **Keep `smtp_tls` and `smtp_tls_verify` on.** Both default to `true`. Sora then checks the relay's certificate against the system's trusted roots and the host name in `smtp_host`. If you turn either off for a relay that is not on the same machine, Sora warns at startup.
- **TLS takes two switches.** `smtp_tls = true` alone means TLS from the first byte (port 465 style). Add `smtp_use_starttls = true` for STARTTLS on port 587 or 25. With `smtp_tls = false`, the connection is plain text whatever `smtp_use_starttls` says.
- **Set `smtp_helo_host`** to the backend's fully qualified name. Without it Sora uses the machine's hostname. With STARTTLS it is sent before and after the upgrade.
- **The relay must allow foreign senders.** A redirected message keeps its original sender address; Sora does not rewrite it (no SRS). If the relay checks that senders belong to your domains, it will refuse redirects. If it does SRS, receivers will check SPF against your domain instead of the original sender's.
- **Vacation replies have an empty envelope sender** (`<>`), so the relay must also accept null-sender mail from the backends.
- **Sign outgoing mail on the relay** (DKIM), as you would for any other mail from your domains.

## Setting up an HTTP relay

```toml
[relay]
type = "http"
http_url = "https://mailer.example.com/v1/send"
auth_token = "change-me"
```

Sora posts one JSON request per message and recipient, with `Authorization: Bearer <auth_token>`:

```json
{
  "from": "sender@example.org",
  "recipients": ["friend@example.net"],
  "message": "<the complete message, headers and body>"
}
```

`http_url` must be an absolute `http://` or `https://` URL, or Sora does not start; an `http://` URL to another machine is warned about, because the token then travels in plain text.

A `2xx` answer means sent. A `4xx` answer is a permanent refusal. Anything else, or no answer within 30 seconds, is retried. Redirects (`3xx`) are not followed: `http_url` must answer the `POST` itself.

A message that is not valid UTF-8 (8-bit text in another charset) cannot travel intact in the `message` string. For such messages Sora adds a field `message_base64` with every byte. Your endpoint should use `message_base64` when it is present, and must not refuse fields it does not know: a `4xx` for an unknown field makes the message fail for good.

## Retries

With the defaults, Sora tries right away, then waits 1 minute, 5 minutes, 15 minutes, 1 hour, 6 hours, and then 24 hours between the remaining attempts, for 10 attempts in all. That is about 4 days and 7 hours from the first attempt to the last. Change it with `max_attempts` and `retry_backoff` in `[relay.queue]`.

Which answers are retried:

| Relay answer | What Sora does |
|---|---|
| SMTP `4xx`, a network or TLS error, HTTP `3xx` or `5xx`, or no answer | Retries later. |
| SMTP `5xx`, HTTP `4xx` | Gives up at once: the message goes to the failed directory. |

### When the relay is down

Sora protects the relay with a **circuit breaker**. After 5 temporary failures in a row, it stops trying for 30 seconds and leaves the messages in the queue; these pauses do not use up attempts. Then it lets 3 test messages through: one success resumes normal sending, a failure pauses again. Failures count however long each attempt took, so a relay whose connections hang until they time out opens the breaker too.

## Watching the queue

### Metrics

| Metric | What to look for |
|---|---|
| `sora_relay_queue_depth{state="failed"}` | Anything above 0. These messages will be deleted after 7 days unless someone requeues them. |
| `sora_relay_queue_depth{state="pending"}` | Steady growth means the relay is down or refusing. |
| `sora_relay_delivery_total{result="permanent_failure"}` | The relay refuses messages, often over sender policy. |
| `sora_relay_delivery_total{result="circuit_breaker_blocked"}` | The relay has been failing in bursts. |
| `sora_relay_queue_age_seconds` | How long messages wait before an attempt. |

The `relay_queue` health check fails when more than 1000 messages are pending or more than 100 are being sent at once. See [Monitoring](Monitoring).

### Logs

Every cleanup pass (hourly by default) with something in the failed directory logs a warning:

```text
Relay: Permanently failed messages waiting in the failed queue - recover with sora-admin relay requeue
```

with the count, the oldest message's age, recipient and last error. When a failed message reaches its retention, Sora deletes it and logs:

```text
RelayQueue: Deleted permanently failed message after retention - no copy remains
```

Other useful lines: `RelayQueue: Enqueued message`, `Relay: Delivered message successfully`, `Relay: Temporary delivery failure (4xx/network), will retry`, `Relay: Permanent delivery failure (5xx), dropping message`.

### Looking inside with sora-admin

Run these on the backend that holds the queue:

```sh
sora-admin relay stats --config /etc/sora/config.toml
sora-admin relay list --config /etc/sora/config.toml --queue failed
sora-admin relay show --config /etc/sora/config.toml --queue failed --id <id>
```

Each queued message is two files, `<id>.msg` (the message) and `<id>.json` (sender, recipient, type, attempts, next attempt and the error of each attempt), in `pending/`, `processing/` or `failed/` under the queue path. `relay show` prints both. You may also see hidden files such as `.lease-<id>` and `.transaction-<id>.state`: Sora's locks and records of work in progress. Leave them alone; the details are in [RELAY.md](https://github.com/migadu/sora/blob/main/docs/RELAY.md#where-it-lives).

## Recovering failed messages

1. Find out why they failed: `sora-admin relay show ... --queue failed --id <id>` shows each attempt's error.
2. Fix the cause on the relay (allow the sender, fix the certificate, and so on).
3. Put them back in the queue:

   ```sh
   sora-admin relay requeue --config /etc/sora/config.toml --id all --confirm
   ```

   This resets the attempt count and the error history, and the worker picks the messages up within a minute.
4. If they should not be sent, delete them:

   ```sh
   sora-admin relay delete --config /etc/sora/config.toml --queue failed --id <id> --confirm
   ```

`delete` and `requeue` skip a message the worker is sending at that moment (`relay message <id> is busy`), and `delete --id all` leaves alone redirects whose delivery is still running.

Failed messages are deleted 7 days after their last attempt by default (`failed_retention`). Raise the value if you need more time to react, or set `failed_retention = "0"` to keep them until you delete or requeue them.

## After a crash or restart

Messages that were being sent when Sora stopped are moved back to the queue when it starts, and sent again. The relay may receive such a message twice. Half-written leftovers older than an hour are cleaned up automatically.

## Spam training

Spam training teaches your spam filter from what users do. When a user moves a message **into** Junk, Sora reports it as spam; when they move it **out of** Junk, as ham (not spam).

```toml
[spam_training]
enabled = true
endpoint = "https://spamfilter.example.com/train"
auth_token = "change-me"
timeout = "10s"
```

Put this on the IMAP backends and restart.

### When it triggers

- Only the IMAP `MOVE` command (and `UID MOVE`) triggers it. Clients that copy and then delete, the User API and Sieve filing do not.
- Junk and Trash are the folders marked with the `\Junk` and `\Trash` special-use attributes, whatever their names. A folder that is only *named* `Junk`, such as `Archive/Junk`, does not count.
- A move into Junk is reported as spam. A move out of Junk is reported as ham, except a move into Trash: deleting spam does not mean it was not spam.

### What your endpoint receives

For each message, a `POST` with JSON:

```json
{
  "type": "spam",
  "message": "<the message without attachments>",
  "user": "alice@example.com",
  "source_mailbox": "INBOX",
  "dest_mailbox": "Junk",
  "timestamp": "2026-01-15T10:30:00Z"
}
```

Sora removes attachments before sending: it keeps the plain-text and HTML parts wherever they sit in the message, each with headers that describe its content as sent. A message with no text part is sent with the placeholder body `[No text content - attachments stripped for spam training]`.

### What happens on failure

Reports go through a queue in memory served by 4 background workers (`workers`); the user's `MOVE` never waits, and moving many messages at once does not start one download per message. The queue holds 1000 reports (`queue_size`); a report that does not fit is dropped with the warning `spam training queue full - messages not submitted`. A message larger than `max_message_size` (10 MB by default) is skipped before its body is read. The body is read from the local cache, the upload staging area or S3, so a message moved right after delivery is still reported. A report that fails is logged as `Spam training submission failed` and dropped: there is no retry. After 5 failures in a row, Sora stops sending for 30 seconds (a circuit breaker), then tries again. `sora_spam_training_messages_total{result}` counts `submitted`, `failed`, `too_large` and `dropped` reports.

## Related pages

- [Sieve and Vacation](Sieve-and-Vacation): when Sieve redirects and replies, and when it does not.
- [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing): every key with its default.
- [Admin Tool](Admin-Tool): all `sora-admin relay` flags.
- [Running in Production](Running-in-Production): disks, backups and service files.
