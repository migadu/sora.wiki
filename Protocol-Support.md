This page explains what Sora offers on each mail protocol it serves (IMAP, POP3, LMTP and ManageSieve) and what mail clients and your mail transfer agent see when they talk to it. It is for operators who want to know which client features work, and why a client behaves the way it does. The full reference, with every capability, reply text and limit, is [PROTOCOLS.md](https://github.com/migadu/sora/blob/main/docs/PROTOCOLS.md). The settings are on [Protocol Servers configuration](Config-Protocol-Servers).

## At a glance

| Protocol | What it is for | Usual ports | Login |
|---|---|---|---|
| IMAP | Reading and organising mail from clients and webmail | 993 (TLS), 143 (STARTTLS) | `LOGIN`, `AUTHENTICATE PLAIN` |
| POP3 | Downloading the inbox | 995 (TLS), 110 (STLS) | `USER`/`PASS`, `AUTH PLAIN` |
| LMTP | Your mail transfer agent (MTA), such as Postfix, hands incoming mail to Sora | 24, private network only | none |
| ManageSieve | Clients upload and switch Sieve filter scripts | 4190 | `AUTHENTICATE PLAIN` |

Each protocol is a `[[server]]` block of type `imap`, `pop3`, `lmtp` or `managesieve`. These are the "backend" servers: they read and write the database and S3 themselves. In a larger setup, proxies sit in front of them; see [Proxy and Routing](Proxy-and-Routing).

Message bodies live in S3 and metadata in PostgreSQL ([Mail Storage](Mail-Storage)). Clients do not notice this, with one exception described under [Fetching a message that is still uploading](#fetching-a-message-that-is-still-uploading).

## IMAP

Sora speaks IMAP4rev2 (RFC 9051) and IMAP4rev1 (RFC 3501). A client that does not ask for IMAP4rev2 gets IMAP4rev1, which is what most clients use.

### What clients get

After login, Sora advertises these extensions. Grouped by what they do for the user:

| Area | Extensions | What the user notices |
|---|---|---|
| Staying in sync | `IDLE`, `NOTIFY`, `CONDSTORE`, `QRESYNC` | New mail shows up without polling. Clients resynchronise quickly after being offline. |
| Searching and sorting | `ESEARCH`, `SEARCHRES`, `SORT`, `SORT=DISPLAY`, `ESORT`, `THREAD=REFERENCES`, `THREAD=REFS`, `THREAD=ORDEREDSUBJECT`, `MULTISEARCH` | Server-side search, sorted and threaded views, search across folders. |
| Organising | `MOVE`, `UIDPLUS`, `SPECIAL-USE`, `CREATE-SPECIAL-USE`, `CHILDREN`, `LIST-EXTENDED`, `LIST-STATUS`, `STATUS=SIZE`, `NAMESPACE`, `UNSELECT` | Moving mail without copies, folder roles (Sent, Trash, ...), folder sizes. |
| Sharing | `ACL`, `RIGHTS=kxte` | Shared folders and permissions; see [Shared Mailboxes](Shared-Mailboxes). |
| Other | `METADATA`, `ID`, `BINARY`, `LITERAL+`, `SASL-IR`, `ENABLE`, `UTF8=ACCEPT`, `APPENDLIMIT=<bytes>` | Folder annotations, client identification, attachments without base64 overhead, the largest message you can save. |
| Opt-in | `PREVIEW` | Message previews in the list view. Off unless you set `enable_preview = true`. |

Before login the list is short: `IMAP4rev2 IMAP4rev1 SASL-IR LITERAL-` and `AUTH=PLAIN`, plus `STARTTLS` on a STARTTLS port. On a STARTTLS port, Sora shows `LOGINDISABLED` instead of `AUTH=PLAIN` until the client has switched to TLS, unless you set `insecure_auth = true`.

Not supported: `QUOTA`, `COMPRESS`, `CATENATE`, `WITHIN`, `UNAUTHENTICATE`, `LIST-METADATA`, `OBJECTID`, `SAVEDATE`, `MULTIAPPEND`, among others. A client that needs one of these falls back to plain IMAP for that feature.

Sora refuses the commands of an extension it does not advertise to a client, with `BAD [CLIENTBUG] ... is not supported` (or a similar `BAD` from the IMAP library). So a client that ignores the capability list cannot use a feature you switched off.

### Folders

- Every account gets six folders on first login or first delivery: `INBOX`, `Sent`, `Drafts`, `Archive`, `Junk` and `Trash`. The last five carry their special-use role, so clients recognise them in any language.
- The folder separator is `/`.
- Folder names are case-insensitive. `Work` and `work` are the same folder, and you cannot have both. This matters when you import from a server that allowed both.
- With shared mailboxes enabled, shared folders appear under the configured prefix (`Shared/` by default). The `Shared` folder itself only groups them: it holds no messages and cannot be selected.
- Renaming INBOX moves all its messages into a new folder and leaves INBOX empty, as the IMAP standard requires.

### Messages and flags

- **Size**: a client can save (APPEND) a message up to `append_limit`, 25 MiB by default. Sora tells clients this limit (`APPENDLIMIT`), and refuses a larger message before it is uploaded, with `NO [TOOBIG]`. Incoming mail has its own limit on LMTP.
- **Keywords**: a message can carry at most 50 custom keywords (tags). A client that tries to set more gets `NO [LIMIT]`. Delivery and import keep the first 50 instead of failing.
- **Attachment keywords**: on delivery and on save, Sora tags each message `$hasattachment` or `$hasnoattachment` (RFC 9979) when it can tell from the message structure. Clients that know these keywords can show an attachment icon without downloading the message.
- **Flag colours**: when a client removes the flag (`\Flagged`) from a message, Sora also removes the RFC 9979 colour keywords, so a later flag shows in the default colour.
- **Deleting**: an expunged message disappears from the client at once. Sora removes it from storage later, after the grace period in `[cleanup]`; see [Mail Storage](Mail-Storage).
- **`\Recent`**: Sora tracks it in memory on each server. It is approximate when one account uses several servers, and it resets when a server restarts. IMAP4rev2 clients never see it.
- **Spam training**: moving a message into or out of the `\Junk` folder can train an external spam filter (moving spam to Trash does not count as "not spam"); see [Relay and Spam Training](Relay-and-Spam-Training).
- **Read-only folders**: a folder opened with `EXAMINE` cannot be changed: `STORE` and `MOVE` from it are refused.

### Fetching a message that is still uploading

A new message is first written to the local disk of the server that received it and uploaded to S3 in the background, usually within seconds. If a client on another server asks for that message before the upload finishes, Sora answers `NO [UNAVAILABLE] Message body temporarily unavailable, please retry`. It never sends an empty message instead, so a client cannot mistake it for a real empty message and delete it. Clients retry on their own. If you see this often, check the upload queue ([Monitoring](Monitoring)).

### Search, sort and threads

Search runs in PostgreSQL. Header searches use indexed columns and body searches use a full-text index; see [Search](Search) for what is fast and what costs more. Two limits can surprise a client:

- An account may run 60 expensive searches per minute by default (`limits.search_rate_limit_per_min`). Cheap searches, by flags, dates, sizes or UID ranges, are not counted. Over the limit the client gets `NO [LIMIT]` for a moment.
- A `THREAD` command may match at most 50,000 messages (`limits.thread_max_messages`). Above that it fails with `NO [LIMIT] THREAD matches more than 50000 messages, narrow the search` and returns nothing, never a partial view.

### New mail: IDLE and NOTIFY

Sora checks for changes every 15 seconds for clients in `IDLE` or with `NOTIFY` active. Because the check reads the shared database, a message delivered through any server reaches the client within about 15 seconds. While a client sits in `IDLE`, Sora sends `* OK Still here` every 2 minutes. This keeps home routers and firewalls from dropping the connection, and keeps Sora's own idle timeout from closing a quiet client.

### Previews

With `enable_preview = true`, clients may ask for a short text preview of each message (RFC 8970). Sora stores no previews; it makes them from the message body when asked:

- `PREVIEW (LAZY)` is answered only from bodies already on the server's disk, so it never reads S3. When the body is not local, the answer is empty and the client may ask again without LAZY.
- `PREVIEW` without LAZY downloads the body from S3 when needed, within per-account and per-server budgets. Past a budget the preview is empty.

It is off by default because once it is on, every client may use it, and each preview can cost an S3 download.

### Identification

Clients can ask the server who it is with the `ID` command. Sora answers `Sora` with its version and vendor details by default. Some clients change behaviour by server name; the `id_*` keys change the answer. Sora logs the client's own `ID` (name and version), which helps when you debug one client.

### Working around client bugs

Some clients mishandle some extensions. You can hide capabilities from all clients (`disabled_caps`) or from matching clients only (`client_filters`). A filter matches the name and version the client sends in `ID`, or the client's JA4 TLS fingerprint, which identifies the TLS library a client uses. A JA4 match works before the client sends anything, so even the greeting is adjusted. The setup and caveats are in [Protocol Servers configuration](Config-Protocol-Servers#client-filters-and-capability-control).

## POP3

POP3 serves the INBOX of the account and nothing else.

- **What clients get**: `TOP`, `UIDL`, `USER`, `SASL PLAIN`, `RESP-CODES`, `AUTH-RESP-CODE`, `PIPELINING`, `UTF8`, `LANG`, `EXPIRE` and, on a STARTTLS port, `STLS`. `APOP` is not supported.
- **Message IDs**: `UIDL` returns the message's IMAP UID in INBOX. A client that also uses IMAP sees the same message under the same number.
- **The list is fixed per session**: Sora loads the INBOX listing at the first command that needs it. Mail delivered later shows up in the next session, and message numbers never shift within a session.
- **Deleting**: `DELE` only marks a message. The marked messages are deleted when the client sends `QUIT`. If the connection drops before `QUIT`, nothing is deleted. Deleted messages disappear from IMAP too.
- **No lock**: two POP3 sessions can open the same inbox at the same time. Clients that "leave messages on the server" work as expected.
- **`EXPIRE`**: Sora tells clients how long the server keeps mail. It is `NEVER` unless `[cleanup] max_age_restriction` is set, in which case it is that age in whole days, at least 1.
- **Errors**: after 4 errors, failed logins included, the server closes the connection. Each error adds a short delay first.

## LMTP

LMTP is how your MTA hands incoming mail to Sora. It looks like SMTP, but the server answers once per recipient after the message data. For a full Postfix setup, see [Postfix Delivery setup](Setup-Postfix-Delivery).

### Who may deliver

Never expose LMTP to the internet. Sora admits only:

- the networks in `[servers] trusted_networks`, when that list is set; or
- loopback and the private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, when it is empty.

A connection from any other host is closed at once, without a greeting, and Sora logs `connection rejected - not from trusted network`. The MTA sees a lost connection and keeps the mail queued.

### What the MTA sees

- One recipient per transaction (`LIMITS RCPTMAX=1`). A second recipient gets `452 4.5.3`, and the MTA sends it in a new transaction. The Postfix side of this is on [Postfix Delivery setup](Setup-Postfix-Delivery).
- An unknown user gets `550 5.1.1 No such user here`. The MTA bounces the message.
- A temporary problem (database, storage, timeout, maintenance) gets a `4xx` reply. The MTA keeps the message and retries; mail is not lost.
- A message over `max_message_size` (50 MiB by default) gets `552 5.3.4`.
- An invalid sender gets `553 5.1.7 Invalid sender`, an invalid recipient `553 5.1.3 Invalid recipient address syntax`.
- A `MAIL` or `RCPT` parameter Sora does not implement (the DSN parameters `NOTIFY`, `ORCPT`, `RET`, `ENVID`, or `AUTH=`) gets `555 5.5.4`. Commands in the wrong order get `503 5.5.1`.
- `SMTPUTF8` is supported, so addresses with non-ASCII local parts and Unicode domains are delivered.
- `user+tag@example.com` is delivered to `user@example.com`.

### What Sora does with each message

1. Adds a `Received:` header and a `Delivered-To:` header.
2. Runs the built-in default Sieve script, then the user's own active script; see [Sieve and Vacation](Sieve-and-Vacation).
3. Saves the message and queues the body for upload to S3.
4. Answers `250 2.0.0 <recipient> OK: queued`.

The built-in script does two things worth knowing:

- Mail with `Yes` in its `X-Spam` header goes to the folder with the `\Junk` role, or else a folder named `Junk`, or else INBOX.
- Mail to `user+tag@example.com` goes to a folder called `tag` (in lower case), which Sora creates if needed. Anyone can therefore create a folder in an account by writing to a `+tag` address. A tag that names a shared folder goes to INBOX instead.

If the MTA delivers the same bytes twice (for example after a lost reply), Sora answers `250` and does not store a second copy.

### Big messages on slow links

The LMTP idle timeout (`command_timeout`, 5 minutes by default) applies to each read, so a large message from an MTA that keeps sending is not cut off after a few minutes. One message transfer may take up to one hour as a whole.

## ManageSieve

ManageSieve lets clients (for example Thunderbird with a Sieve add-on, or Roundcube) upload, check and switch Sieve filter scripts. What the scripts can do is on [Sieve and Vacation](Sieve-and-Vacation).

- Sora advertises `SIEVE` with the extensions enabled in `[sieve]`, `SASL PLAIN`, `MAXSCRIPTSIZE` and, on a STARTTLS port, `STARTTLS`.
- A script may be up to 16 KiB (`max_script_size`). An account may hold up to 100 scripts.
- Only one script is active at a time. You cannot delete the active script; deactivate it first.
- Sora checks every script when it is uploaded and again when it is activated, and refuses one that does not compile.
- A non-standard `LOGIN` command is also accepted, for old clients.
- Backend maintenance does not affect ManageSieve.

## Timeouts clients notice

| Protocol | Idle before login | Idle after login | Longest session |
|---|---|---|---|
| IMAP | 2 minutes (`auth_idle_timeout`) | 30 minutes (`command_timeout`) | 24 hours |
| POP3 | 2 minutes (`auth_idle_timeout`) | 10 minutes (`command_timeout`) | 24 hours |
| ManageSieve | 2 minutes (`auth_idle_timeout`) | 3 minutes (`command_timeout`) | 24 hours |

LMTP has no login. It closes a connection that sends nothing for 5 minutes (`command_timeout`).

An IMAP client in `IDLE` is not idle in this sense: the keepalive keeps it open. When a timeout fires, Sora says so before closing, for example `* BYE [UNAVAILABLE] Idle timeout, please reconnect`. Clients reconnect on their own.

IMAP and POP3 defaults follow the minimums of their standards (30 and 10 minutes). Do not lower them, or clients that poll every 10 to 15 minutes will be disconnected between checks. More in [Security Features](Security-Features).

## Through a proxy

When clients connect through a Sora proxy, the proxy answers the greeting and the login, then passes everything else to a backend. Clients see:

- the proxy's own greeting and pre-login capabilities;
- after login, the backend's capabilities, as described on this page;
- their real address in the backend's logs and rate limits, because the proxy forwards it.

See [Proxy and Routing](Proxy-and-Routing).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| A client on port 143 says login is disabled. | STARTTLS port with `insecure_auth = false`: Sora shows `LOGINDISABLED` until the client switches to TLS. | Set the client to use STARTTLS, or use port 993. |
| A client set to SSL/TLS cannot connect to port 143 or 110. | A TLS client on a plaintext port. Sora detects this and closes the connection with a hint. | Point the client at the TLS port (993, 995) or set it to STARTTLS. |
| Some messages fail to open with "temporarily unavailable". | The body is still uploading from another server, or S3 is not reachable. | Check the upload queue and S3 health; see [Monitoring](Monitoring). |
| A search fails with `NO [LIMIT]`. | The account hit the search rate limit. | Wait a minute, or raise `limits.search_rate_limit_per_min`; see [Search](Search). |
| The MTA logs a lost connection to LMTP, and Sora logs `connection rejected - not from trusted network`. | The MTA's address is not in `trusted_networks` (or the private ranges when the list is empty). | Add the MTA's address to `[servers] trusted_networks`. |
| Folders appear named after the `+tag` of an address. | The built-in Sieve script files `+tag` mail into a folder of that name. | Expected behaviour; see [Sieve and Vacation](Sieve-and-Vacation). |
| New mail does not appear in a POP3 client until it reconnects. | Each POP3 session keeps the listing it loaded at the start. | Expected behaviour; the next session is up to date. |

## Related pages

- [Protocol Servers configuration](Config-Protocol-Servers): every setting for these four servers.
- [TLS configuration](Config-TLS): certificates and STARTTLS.
- [Authentication](Authentication): how logins are checked, master users, rate limits.
- [Security Features](Security-Features): why the limits and timeouts are what they are.
- [Search](Search), [Shared Mailboxes](Shared-Mailboxes), [Sieve and Vacation](Sieve-and-Vacation).
