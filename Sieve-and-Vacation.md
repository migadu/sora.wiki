This page explains how Sora filters mail with Sieve: where scripts run, the built-in script that runs before every user script, what users can do with filing, flags, redirects and vacation replies, how scripts are managed, and how to answer the support questions that come up most ("why did my out-of-office not go out?"). It is for operators and for the people who support users. The full reference is [SIEVE.md](https://github.com/migadu/sora/blob/main/docs/SIEVE.md). The settings are on [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing), and the outbound side of redirects and replies is on [Relay and Spam Training](Relay-and-Spam-Training).

## What Sieve is

Sieve (RFC 5228) is a small, safe language for mail rules. A user writes a script such as "file mail from the boss into Work" or "answer everyone with an out-of-office note", and the server runs it each time a message arrives. Sieve cannot run programs, open files or reach the network. Sora uses the [go-sieve](https://github.com/migadu/go-sieve) interpreter.

```sieve
require ["fileinto", "vacation"];

if address :is "from" "boss@example.com" {
  fileinto "Work";
}

vacation :days 7 :subject "Away until Monday"
  "I am away until Monday and will answer when I am back.";
```

## Where scripts run

Scripts run on the **backend** that stores the message, once for each recipient, while the message is being delivered. Proxies never run them.

Two paths deliver mail and run Sieve:

- **LMTP**, the protocol your mail transfer agent (Postfix, for example) uses to hand messages to Sora. This is the normal path. See [Postfix Delivery setup](Setup-Postfix-Delivery).
- **The Admin API delivery endpoint**, for injecting a message over HTTP ([Admin API](Admin-API)). It runs the built-in script and the user's script the same way as LMTP. A request that names a target mailbox skips Sieve.

Before any script runs, Sora adds a `Received:` header and a `Delivered-To:` header (the account's primary address) to the message. Scripts can test both.

## The built-in script runs first

Every delivery first runs a short script that is compiled into Sora. You cannot change it or turn it off.

```sieve
require "fileinto";
require "envelope";
require "mailbox";
require "subaddress";
require "variables";

if anyof(
  header :contains "X-Spam" "Yes"
) {
  fileinto "Junk";
  stop;
}

if envelope :matches :detail "To" "*" {
  set :lower "detail" "${1}";
  fileinto :create "${detail}";
}
```

In plain words:

- Mail with an `X-Spam: Yes` header goes to the user's **Junk** folder: the folder marked as Junk (the `\Junk` special-use attribute), even if the user renamed it. Make your spam filter add that header for spam.
- Mail to `alice+shopping@example.com` goes to a folder called **shopping**, created if needed. This is plus addressing.
- Everything else goes to INBOX.

Then the user's active script runs, and Sora combines the two:

| The user's script... | Result |
|---|---|
| does not exist, does not compile, fails or times out | The built-in script's decision stands. |
| only keeps the message (or only sets flags, edits headers or sends a vacation reply) | The built-in decision stands (Junk, plus-address folder or INBOX). The user's flags, header edits and vacation reply are added. |
| files, redirects or discards the message | The user's decision replaces the built-in one completely. |

So an out-of-office script does not stop spam from reaching Junk, and a user who files their own mail takes over from the built-in rules.

Because the built-in script needs them, the extensions `fileinto`, `envelope`, `mailbox`, `subaddress` and `variables` must stay enabled. If you remove one, the LMTP server does not start.

## What users can use

By default scripts may use 23 extensions: `fileinto`, `envelope`, `encoded-character`, the four comparators (`i;octet`, `i;ascii-casemap`, `i;ascii-numeric`, `i;unicode-casemap`), `imap4flags`, `variables`, `relational`, `vacation`, `copy`, `regex`, `date`, `index`, `mailbox`, `subaddress`, `body`, `mime`, `foreverypart`, `extracttext`, `reject` and `ereject`.

`editheader` is supported but off. It lets users rewrite headers of mail they receive; turn it on only if you need it, by listing every extension you want in `[sieve] enabled_extensions` (the list replaces the default set).

Not available: `include`, `environment`, `duplicate`, `enotify`, `spamtest`, `virustest`, `ihave`. A script that requires one is refused when the user saves it.

## What each action does

- **keep**: the message is stored (in INBOX, or wherever the built-in script put it).
- **fileinto "Folder"**: stored in that folder. If the folder does not exist, the message goes to INBOX instead. With `:create`, a missing folder is created. With `:copy`, a copy also goes to INBOX.
- **redirect "address"**: forwarded through the relay queue, and not stored unless `:copy` or `keep` asks for a copy. See [Redirect](#redirect).
- **discard**: dropped silently.
- **reject** and **ereject**: treated exactly like `discard`. Sora never sends a bounce, so these cannot be used to create backscatter.
- **setflag / addflag / fileinto :flags**: flags and keywords on the stored message. Each copy gets its own: a `fileinto` copy gets its `:flags` (or the flags set so far), the INBOX copy the flags at the end of the script. A keyword that is not a valid IMAP keyword is dropped and logged.
- **vacation**: see [Vacation](#vacation).

Good to know:

- A script that files one message into several folders stores a copy in each, up to 32 folders. A script that files into more fails, and the built-in decision is used.
- `fileinto` and `redirect` combine: if a script does both, the message is filed and also forwarded.
- `mailboxexists` is true only when the folder exists and the user may deliver into it.
- To file into a shared folder, the user needs the insert right there ([Shared Mailboxes](Shared-Mailboxes)). `fileinto :create` with the name of an existing shared folder files into it, as without `:create`.

## When something goes wrong in a script

A script problem never loses mail. If the user's script does not compile, fails while running or runs longer than `[sieve] max_execution_time` (2 seconds by default), Sora logs a warning and uses the built-in script's decision.

Look for these log lines:

- `failed to get/create sieve executor`: the stored script does not compile any more. This happens when you remove an extension a script uses. The whole script is skipped until the user fixes it.
- `user sieve script evaluation error`: the script failed while running, for example by redirecting more than five times, filing into more than 32 folders, or combining `reject` with `keep`.
- `Sieve fileinto "<name>" is unavailable or has no insert right; keeping in INBOX`: the script filed into a folder that does not exist, or into a shared folder the user may not add to.

## Redirect

A redirect forwards the message through the relay queue on the backend; see [Relay and Spam Training](Relay-and-Spam-Training). It needs `[relay]` to be configured. Without a relay, the message is stored where the rest of the script puts it, or in INBOX.

Sora skips a redirect, and keeps the message instead, when:

- the message is a bounce (empty envelope sender);
- it is automatic mail: an `Auto-Submitted` header other than `no`, `Precedence: bulk`, `junk` or `list`, or a `List-Id` header. **So mailing-list mail is never forwarded by Sieve;**
- Sora has already redirected this message `max_redirect_hops` times (default 2);
- the account has redirected 100 addresses in the last hour (`redirect_rate_limit` and `redirect_rate_window`). Only addresses that were actually queued count.

The forwarded copy keeps the original envelope sender. Sora does not rewrite it (no SRS), so receivers that check SPF may reject it unless your relay rewrites the sender. Sora adds `X-Sora-Loop` (a hop count) and `X-Redirected-By` (the account that redirected it).

If a redirected message comes back to the same account (it has `X-Sora-Loop` and a `Delivered-To` for that account), Sora refuses it with `550 5.4.6 routing loop detected (Delivered-To)`.

A redirect without `:copy` is not stored locally. Until the relay accepts it, the queue file on the backend is the only copy. Sora hands a redirect to the relay only after the delivery has stored everything it stores, so when a delivery fails and the sender retries, each address still gets the message once.

## Vacation

The `vacation` action sends an automatic reply. It does not change what happens to the message.

```sieve
require ["vacation"];
vacation :days 3 :subject "Out of office"
         :from "alice@example.com"
  "I am out until 20 January. For urgent matters write to team@example.com.";
```

### Who gets a reply

Sora sends a reply only when all of these hold:

1. A relay is configured.
2. The message is not a bounce and not automatic mail (same rules as for redirect: `Auto-Submitted`, `Precedence`, `List-Id`).
3. The message is personal: one of the account's addresses (aliases and `+tag` forms count), or one of the script's `:addresses`, is in its `To`, `Cc`, `Bcc`, `Resent-To`, `Resent-Cc` or `Resent-Bcc` header. Mail that reached the user through a list gets no reply.
4. This sender has not had the same reply in the last `:days` days (7 by default, between 1 and 365).
5. The sender is not in the script's `:addresses` list.

### "Same reply" and the `:days` window

Sora remembers each reply by account, sender and **reply identity**. The identity is the `:handle` if the script gives one; otherwise it is made from the subject, `:from`, `:mime` and the text. So when a user edits the text of their out-of-office, everyone gets the new text once, even if they had the old one yesterday. Two deliveries at the same moment cannot both reply: Sora claims the window in the database right before it queues the reply.

### What the reply looks like

- `From`: the `:from` address if it is one of the account's own addresses, otherwise the account's primary address. A `:from` the account does not own is ignored, so users cannot send replies as someone else.
- `Subject`: the `:subject`, even an empty one; without `:subject`, `Auto: ` followed by the original subject, or `Automated reply` when the original has no subject. At most 256 characters.
- Headers that stop other auto-responders from answering: `Auto-Submitted: auto-replied`, `Precedence: bulk`, `X-Auto-Response-Suppress: All`.
- `In-Reply-To` and `References`, so mail clients thread it with the original.
- A `Message-ID` that ends in `@<this machine's hostname>`. Give each backend a fully qualified hostname; Sora warns at startup when it is not.
- The envelope sender is empty (`<>`), and the reply goes to the original envelope sender.

With `:mime`, the text must be a full MIME part (headers, blank line, body). If it is not valid, no reply is sent.

### When a user says "my out-of-office did not go out"

Check, in this order:

1. Is a relay configured on the backend? Without `[relay]`, no reply is ever sent.
2. Was the message personal? Mail to a list gets no reply.
3. Was it automatic mail (newsletters often carry `List-Id` or `Precedence: bulk`)?
4. Did this sender get the same reply within `:days`?
5. Is the reply stuck or failed in the relay queue? `sora-admin relay list --queue failed` on that backend.

The reasons Sora skipped a reply are logged at debug level, as `[VACATION] suppressed: ...`.

## Managing scripts

An account can have up to 100 scripts. One of them can be active; activating a script deactivates the others. Every way of saving a script checks that it compiles with the enabled extensions, so a broken script is refused when saved, not at delivery. A script must be valid UTF-8 without NUL bytes, and a regular expression written as plain text must compile.

| Tool | For | Script size limit |
|---|---|---|
| ManageSieve (`managesieve` server, port 4190 by convention) | Mail clients and webmail | `max_script_size`, default 16 KB |
| User API `/user/filters` | Your own web or mobile app ([User API](User-API)) | 64 KB |
| `sora-admin sieve list/show/put/delete/activate/deactivate/rename` | Operators ([Admin Tool](Admin-Tool)) | 64 KB |
| `sora-admin import maildir` with `--sieve` | Moving from Dovecot ([Migrate from Dovecot](Setup-Migrate-from-Dovecot)) | 64 KB |

For example, to put an operator-written script in place and turn it on:

```sh
sora-admin sieve put --config /etc/sora/config.toml \
  --email alice@example.com --name vacation --file vacation.sieve
sora-admin sieve activate --config /etc/sora/config.toml \
  --email alice@example.com --name vacation
```

### ManageSieve from the server side

- `PUTSCRIPT`, `CHECKSCRIPT` and `SETACTIVE` compile the script. A failure answers `NO "Script validation failed: <reason>"`.
- `DELETESCRIPT` refuses the active script (`NO (ACTIVE)`); deactivate it first with `SETACTIVE ""`.
- The 101st script is refused with `NO (QUOTA/MAXSCRIPTS)`.
- The `SIEVE` capability lists exactly the enabled extensions. `MAXSCRIPTSIZE` is `max_script_size`.
- A `managesieve_proxy` shows clients its own list from `supported_extensions` before login. Keep it the same as `[sieve] enabled_extensions` on the backends.

## Changing the extension list safely

The extension list is read at startup; changing it needs a restart. `sora-admin config validate` warns about names Sora does not support. Before you remove an extension:

1. Find out which stored scripts use it. A stored script that no longer compiles is skipped whole at delivery, so every rule in it stops working, not only the one that used the extension.
2. Keep `fileinto`, `envelope`, `mailbox`, `subaddress` and `variables`.
3. Restart the backends, and then the `managesieve_proxy` nodes with a matching `supported_extensions`.

## Watching Sieve

- `sora_sieve_executions_total{protocol, result}` counts script runs, with `result` `success` or `failure`. A rise in failures usually means scripts stopped compiling after a configuration change.
- `sora_managesieve_scripts_uploaded_total` and `sora_managesieve_scripts_activated_total` count saves and activations over ManageSieve.
- Relay metrics for redirects and replies are on [Relay and Spam Training](Relay-and-Spam-Training).

With `debug = true` in the `lmtp` server block, Sora logs every header a script sees. Use it on a test backend: it writes message headers to the log.
