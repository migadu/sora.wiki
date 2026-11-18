This page lists the settings for Sieve filtering, the outbound relay and its queue, spam training and shared mailboxes: `[sieve]`, the Sieve-related keys of `[[server]]` blocks, `[relay]`, `[relay.queue]`, `[spam_training]` and `[shared_mailboxes]`. For each section it says what the section is for, gives a working example, lists every key with its type and default, and says when to change it. It is for operators writing a configuration file. How the features behave is explained on [Sieve and Vacation](Sieve-and-Vacation), [Relay and Spam Training](Relay-and-Spam-Training) and [Shared Mailboxes](Shared-Mailboxes). The full references are [SIEVE.md](https://github.com/migadu/sora/blob/main/docs/SIEVE.md), [RELAY.md](https://github.com/migadu/sora/blob/main/docs/RELAY.md) and [SHARED_MAILBOXES.md](https://github.com/migadu/sora/blob/main/docs/SHARED_MAILBOXES.md).

## Rules for all these sections

- Every section on this page is read **once, at startup**. To change a value, restart Sora. A reload (`SIGHUP`) applies nothing and logs `Config reload: global settings changed but require restart to take effect` with the changed keys. The one exception is `max_script_size` in a `managesieve` server block, which a reload applies.
- `sora-admin config validate` runs the same checks as startup, so run it before a restart.
- Durations use Go syntax (`"90s"`, `"1h30m"`) or whole days (`"7d"`). Sizes use units such as `"16kb"` or `"50mb"`.
- A key Sora does not know is ignored, with a warning at startup that names it. Check those warnings after editing.
- How the file is loaded as a whole is on [Configuration Overview](Configuration-Overview).

## [sieve]

Decides which Sieve extensions users' scripts may use, and how long a script may run. It applies everywhere scripts are checked or run: LMTP delivery, Admin API delivery, ManageSieve, the User API and `sora-admin sieve put`.

```toml
[sieve]
enabled_extensions = []      # empty: the default set of 23 extensions
max_execution_time = "2s"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled_extensions` | list of strings | `[]` | The extensions a script may `require`. Empty means the default set: everything Sora supports except `editheader`. A non-empty list **replaces** the default set. Names Sora does not support are dropped with a startup warning; if none remain, the default set is used. |
| `max_execution_time` | duration | `"2s"` | Longest a single script run may take, and longest a single regular-expression match may wait. Clamped to 100 ms – 60 s. An empty or invalid value means 2 s. A script that runs out of time is treated as failed, and the message is filed by the built-in rules. |

The default set: `fileinto`, `envelope`, `encoded-character`, `comparator-i;octet`, `comparator-i;ascii-casemap`, `comparator-i;ascii-numeric`, `comparator-i;unicode-casemap`, `imap4flags`, `variables`, `relational`, `vacation`, `copy`, `regex`, `date`, `index`, `mailbox`, `subaddress`, `body`, `mime`, `foreverypart`, `extracttext`, `reject`, `ereject`.

**When to change it:**

- To allow `editheader`, list the whole default set plus `editheader`:

  ```toml
  [sieve]
  enabled_extensions = [
    "fileinto", "envelope", "encoded-character",
    "comparator-i;octet", "comparator-i;ascii-casemap",
    "comparator-i;ascii-numeric", "comparator-i;unicode-casemap",
    "imap4flags", "variables", "relational", "vacation", "copy", "regex",
    "date", "index", "mailbox", "subaddress", "body",
    "mime", "foreverypart", "extracttext", "reject", "ereject",
    "editheader",
  ]
  ```

- To forbid an extension, list everything else. Keep `fileinto`, `envelope`, `mailbox`, `subaddress` and `variables`: the built-in script needs them, and without them the LMTP server does not start. Stored scripts that use a removed extension are skipped whole at delivery, so check them first.
- Raise `max_execution_time` only if users' legitimate scripts time out (look for `user sieve script evaluation error` in the logs). It bounds CPU per delivery.

## Sieve keys in [[server]] blocks

A few Sieve limits are set per server. They belong to the server blocks described on [Protocol Servers configuration](Config-Protocol-Servers) and [HTTP APIs configuration](Config-HTTP-APIs).

```toml
[[server]]
type = "lmtp"
name = "lmtp"
addr = ":24"
limits.redirect_rate_limit = 100
limits.redirect_rate_window = "1h"
limits.max_redirect_hops = 2

[[server]]
type = "managesieve"
name = "managesieve"
addr = ":4190"
max_script_size = "16kb"
```

| Key | In server types | Type | Default | What it does |
|---|---|---|---|---|
| `limits.redirect_rate_limit` | `lmtp`, `http_admin_api` | integer | `100` | Redirected addresses allowed per account per window. Over the limit, the redirect is skipped and the message kept. `0` means no limit. |
| `limits.redirect_rate_window` | `lmtp`, `http_admin_api` | duration | `"1h"` | The window for the limit above. Zero or negative stops startup (use `redirect_rate_limit = 0` to turn the limit off). A value that does not parse means 1 hour. |
| `limits.max_redirect_hops` | `lmtp`, `http_admin_api` | integer | `2` | How many times Sora may redirect one message, counted in its `X-Sora-Loop` header. `1` allows a single redirect. `0` means no limit; `Delivered-To` loop detection still applies. |
| `max_script_size` | `managesieve` | size | `"16kb"` | Largest script accepted over ManageSieve, advertised as `MAXSCRIPTSIZE`. The User API and `sora-admin` have a fixed 64 KB limit instead. |
| `supported_extensions` | `managesieve_proxy` | list of strings | the default set | What the ManageSieve proxy advertises before login. Keep it equal to `[sieve] enabled_extensions` on the backends. |

**When to change them:** lower `redirect_rate_limit` if accounts are used to forward spam; raise it for accounts that legitimately forward a lot. Leave `max_redirect_hops` at 2 unless you have long forwarding chains between your own accounts.

## [relay]

The relay is where Sora sends Sieve redirects and vacation replies. Without it, redirects do not happen (the message is stored where the rest of the script puts it, or in INBOX) and vacation replies are not sent. Set it on the nodes that deliver mail (those with `lmtp` or `http_admin_api` servers).

### SMTP

```toml
[relay]
type = "smtp"
smtp_host = "smtp.example.com:587"
smtp_tls = true
smtp_use_starttls = true
smtp_tls_verify = true
smtp_helo_host = "mx1.example.com"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `type` | string | `""` | `"smtp"` or `"http"`. Empty turns the relay and its queue off. Any other value stops startup with `unsupported [relay] type`. |
| `smtp_host` | string | none | The relay as `host:port`. Required for SMTP. Sora refuses to start without it, or when it has no host or no valid port. |
| `smtp_tls` | bool | `true` | Use TLS. `false` means plain text, and Sora warns at startup unless the relay is on the same machine. |
| `smtp_use_starttls` | bool | `false` | With `smtp_tls = true`, upgrade with STARTTLS instead of starting with TLS. Fails if the relay does not offer STARTTLS. |
| `smtp_tls_verify` | bool | `true` | Check the relay's certificate against the system roots and the host name in `smtp_host`. `false` is warned about at startup unless the relay is on the same machine. |
| `smtp_helo_host` | string | the machine's hostname | Name sent in `EHLO` (both of them, with STARTTLS). Set it to the node's fully qualified name. |

There is no user name or password: Sora does not use SMTP AUTH. Allow the backends on the relay by IP address, or use a client certificate.

**Advanced:**

| Key | Type | Default | What it does |
|---|---|---|---|
| `smtp_tls_cert_file` | string | none | Client certificate (PEM) for TLS client authentication. |
| `smtp_tls_key_file` | string | none | Its private key. If either file cannot be loaded, every message fails permanently. |

### HTTP

```toml
[relay]
type = "http"
http_url = "https://mailer.example.com/v1/send"
auth_token = "change-me"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `http_url` | string | none | Endpoint that receives one JSON `POST` per message. Required for HTTP. Must be an absolute `http://` or `https://` URL, or Sora does not start. It must answer the `POST` itself: redirects are not followed. |
| `auth_token` | string | none | Sent as `Authorization: Bearer <token>`. |

The request format and how answers are treated are on [Relay and Spam Training](Relay-and-Spam-Training#setting-up-an-http-relay).

## [relay.queue]

The queue on local disk that holds outgoing messages until the relay takes them. It exists whenever `[relay] type` is set; there is no switch to turn it off.

```toml
[relay.queue]
path = "/var/spool/sora/relay"
max_attempts = 10
retry_backoff = ["1m", "5m", "15m", "1h", "6h", "24h"]
failed_retention = "168h"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `path` | string | `"/var/spool/sora/relay"` | Directory of the queue. Sora creates `pending/`, `processing/` and `failed/` in it and stops at startup if it cannot. Put it on persistent storage: for a redirect without `:copy` it holds the only copy. |
| `max_attempts` | integer | `10` | Attempts before a message moves to `failed/`. `0` or less means 10. |
| `retry_backoff` | list of durations | `["1m", "5m", "15m", "1h", "6h", "24h"]` | Wait after the first, second, ... failed attempt. The last value repeats. An invalid entry means the default list, with a warning. |
| `failed_retention` | duration | `"168h"` | How long a failed message is kept, from its last attempt, before it is deleted for good. `"0"` keeps failed messages until someone deletes or requeues them. A negative or invalid value stops startup. |

With the defaults, the attempts span about 4 days and 7 hours.

**Advanced:**

| Key | Type | Default | What it does |
|---|---|---|---|
| `worker_interval` | duration | `"1m"` | How often the worker looks for due messages. New messages are sent at once anyway. `0` or less stops startup. A value that does not parse means 1 minute, with a warning. |
| `batch_size` | integer | `100` | Most messages sent in one pass. `0` or less means 100. |
| `concurrency` | integer | `5` | Most messages sent at the same time. `0` or less means 5. |
| `cleanup_interval` | duration | `"1h"` | How often old failed messages and crash leftovers are cleaned up. An invalid value stops startup. |
| `circuit_breaker_threshold` | integer | `5` | Temporary failures in a row that pause sending. `0` or less means 5. |
| `circuit_breaker_timeout` | duration | `"30s"` | How long sending pauses before test messages go out. An invalid value stops startup. |
| `circuit_breaker_max_requests` | integer | `3` | Test messages allowed after a pause. `0` or less means 3. |

**When to change it:** raise `failed_retention` if nobody can look at failed messages within a week. Raise `concurrency` only if the queue backs up while the relay is healthy.

## [spam_training]

Reports messages users move into Junk (spam) or out of Junk (ham) to an HTTP endpoint of your spam filter. Used by IMAP backends. Off by default.

```toml
[spam_training]
enabled = true
endpoint = "https://spamfilter.example.com/train"
auth_token = "change-me"
timeout = "10s"

[spam_training.circuit_breaker]
threshold = 5
timeout = "30s"
max_requests = 3
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `false` | Turns training on. It only takes effect when `endpoint` is set too. |
| `endpoint` | string | none | URL that receives one JSON `POST` per moved message. It must answer the `POST` itself: redirects are not followed. |
| `auth_token` | string | none | Sent as `Authorization: Bearer <token>`. |
| `timeout` | duration | `"10s"` | Time limit for one request. An invalid value leaves training off, with the warning `Failed to initialize spam training client`. |
| `max_message_size` | size | `"10mb"` | Larger messages are not submitted; Sora skips them before reading the body. |
| `workers` | integer | `4` | Background workers that read and send reports. `0` or less means 4. |
| `queue_size` | integer | `1000` | Reports that may wait for a worker; a report that does not fit is dropped. `0` or less means 1000. |

**Advanced** (`[spam_training.circuit_breaker]`):

| Key | Type | Default | What it does |
|---|---|---|---|
| `threshold` | integer | `5` | Failed requests in a row that pause training. `0` or less means 5. |
| `timeout` | duration | `"30s"` | How long training pauses. |
| `max_requests` | integer | `3` | Test requests after a pause. `0` or less means 3. |

## [shared_mailboxes]

Turns on shared folders with access control lists. Used by IMAP backends, `sora-admin` and the Admin API. Off by default. Read [Shared Mailboxes](Shared-Mailboxes) before turning it on.

```toml
[shared_mailboxes]
enabled = true
namespace_prefix = "Shared/"
allow_user_create = false
allow_anyone_identifier = false
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `false` | Turns sharing on: the shared namespace appears and folders created under the prefix are shared. Turning it off later does not remove existing shared folders or their rights. |
| `namespace_prefix` | string | `"Shared/"` | Prefix of shared folder names, matched without regard to case. `Shared/` covers the root `Shared` and the names under `Shared/`, not `SharedNotes`. While sharing is on, Sora refuses to start unless it is a folder name followed by `/` (not empty, not `Shared`, not `Shared//`), and not `INBOX/`. |
| `allow_user_create` | bool | `false` | Lets users create top-level shared folders over IMAP. With `false`, only `sora-admin mailbox create` can. Users with the `k` right can always create subfolders. |
| `allow_anyone_identifier` | bool | `false` | Lets rights be granted to `anyone`, meaning every user of the owner's domain. Turning it off later keeps existing `anyone` grants until they are removed. |

**Advanced:**

| Key | Type | Default | What it does |
|---|---|---|---|
| `default_rights` | string | `"lrswipkxtea"` | Stored as the creator's entry on a new top-level shared folder. The creator is the owner, and the owner always has every right, so in practice this does nothing. |

**When to change it:** use another `namespace_prefix` when users already have folders named `Shared`. Turn on `allow_user_create` only if users should decide which shared folders exist.
