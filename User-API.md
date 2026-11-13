The User API gives your users HTTP and JSON access to their own mail: sign in, list folders and messages, read, flag and search mail, and manage Sieve filters. It suits webmail front ends, mobile apps and scripts. This page shows the common jobs with `curl`, for operators who deploy it and developers who build clients. Every endpoint, field and status code is in the reference, [USER_API.md](https://github.com/migadu/sora/blob/main/docs/USER_API.md). The configuration keys are on [HTTP APIs configuration](Config-HTTP-APIs).

## What it can and cannot do

It can:

- list, create, delete, subscribe and unsubscribe mailboxes;
- list messages page by page, read a message's details, download the raw message;
- set and clear flags and keywords, and mark messages as deleted;
- search one mailbox in headers and body text;
- store, activate and delete Sieve scripts.

It cannot push new mail (poll instead), expunge, move, copy, upload or send messages, or fetch
single MIME parts. Use IMAP and SMTP for those.

## Before you start

### Turn it on

```toml
[[server]]
type = "http_user_api"
name = "user-api"
addr = ":8081"
jwt_secret = "paste-at-least-32-random-bytes-here"
token_duration = "24h"
tls = true
```

Make a secret with `openssl rand -base64 48`. Sora refuses to start if it is shorter than 32
bytes. With an empty secret, the server is skipped and the log says
`HTTP User API server enabled but no JWT secret configured - skipping`.

### Pick the right node

The User API always needs `[database]`. To serve message bodies (`/raw` and `/body`) it also
needs S3, which Sora sets up only on a node that runs an IMAP, POP3 or LMTP server. Run the
User API on such a node. On a node without one, every body request answers
`503 Storage temporarily unavailable`.

Behind a load balancer or reverse proxy, the API sees the proxy's address, not the user's.
That matters for `allowed_hosts` and for the login rate limiter. Use PROXY protocol to pass
the real address (see "Running several backends" below).

### Set up your shell

```bash
export SORA_USER=https://mail.example.com:8081
```

## Log in

```bash
curl -s -X POST $SORA_USER/user/auth/login \
  -d '{"email": "alice@example.com", "password": "her password"}'
```

```json
{"token": "eyJhbGciOiJIUzI1NiIs...", "expires_at": 1773216000,
 "email": "alice@example.com", "account_id": 1042}
```

Keep the token, and send it with every other call:

```bash
TOKEN=$(curl -s -X POST $SORA_USER/user/auth/login \
  -d '{"email": "alice@example.com", "password": "her password"}' | jq -r .token)
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes
```

A wrong address, a wrong password, a deleted account and a rate-limited client all get the
same answer: `401 {"error":"Invalid credentials"}`. That is on purpose.

## Keep the token fresh

A token lives for `token_duration` (24 hours by default, 7 days at most). `expires_at` is a
Unix time in seconds. Before it passes, swap the token for a fresh one:

```bash
TOKEN=$(curl -s -X POST $SORA_USER/user/auth/refresh \
  -d "{\"token\": \"$TOKEN\"}" | jq -r .token)
```

An expired token cannot be refreshed; the user logs in again.

What you should know about revoking access:

- Ordinary calls only check the token's signature and expiry. They do not look at the
  account. A token keeps working after a password change or account deletion, until it
  expires.
- A refresh does check the account. After a password change or deletion it answers `401`.
- So a leaked token is usable for at most one `token_duration`. Shorter durations shrink that
  window.
- To cut off every token at once, change `jwt_secret` and reload Sora (SIGHUP).

## Mailboxes

List them, with message and unseen counts:

```bash
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes
curl -s -H "Authorization: Bearer $TOKEN" "$SORA_USER/user/mailboxes?subscribed=true"
```

```json
{"mailboxes": [{"name": "INBOX", "path": "INBOX", "subscribed": true,
                "total": 142, "unseen": 5, "uid_next": 0}],
 "count": 1}
```

`uid_next` is always `0`. The list includes shared mailboxes the user may see.

Create, subscribe, unsubscribe and delete:

```bash
curl -s -X POST -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes \
  -d '{"name": "Projects/Acme"}'
curl -s -X POST -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes/Projects/Acme/subscribe
curl -s -X POST -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes/Projects/Acme/unsubscribe
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" $SORA_USER/user/mailboxes/Projects/Acme
```

Notes:

- `/` separates levels. In a URL you can write it as it is or as `%2F`. Missing parent
  mailboxes are created.
- Percent-encode spaces and other special characters (`My%20Folder`). The server decodes
  mailbox names twice, so a `+` in a name must be sent as `%252B` and a `%` as `%2525`.
- You cannot delete `INBOX` (`403`) or a mailbox with child mailboxes (`409`).
- A deleted mailbox's messages are removed in the background; an operator can still restore
  them for a while (see [Admin API](Admin-API#restore-mail-a-user-deleted)).

## List a mailbox's messages

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SORA_USER/user/mailboxes/INBOX/messages?limit=50&offset=0"
```

```json
{"messages": [{"id": 98321, "uid": 4410, "subject": "Quarterly report",
               "from": "bob@example.com", "to": ["alice@example.com"],
               "date": "2026-03-04T10:11:00Z", "size": 48211,
               "flags": ["\\Seen"], "has_attachments": true}],
 "total": 142, "limit": 50, "offset": 0}
```

The example leaves out some fields; the full message object is in the reference.

- Newest first. `limit` is 50 by default and at most 1000.
- Page by adding `limit` to `offset` until you pass `total`.
- `unseen=true` lists only unread messages; `total` then counts unread ones.
- `id` is what you use to read or change the message.
- `has_attachments` is missing for mail Sora stored before it marked attachments.

## Read a message

Metadata (subject, addresses, flags, size, `Message-ID`, references):

```bash
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/messages/98321
```

The full message, to save or to parse with a MIME library:

```bash
curl -s -H "Authorization: Bearer $TOKEN" -o message.eml $SORA_USER/user/messages/98321/raw
```

`/body` returns everything after the headers, with the message's own `Content-Type`. For a
plain text message that is the text. For a multipart message it is the whole MIME body, so
most clients should fetch `/raw` and parse it.

Mail that arrived moments ago may not be uploaded yet. Then you get `503` with `Retry-After: 5`
(try again shortly) or `Retry-After: 30` (storage is unreachable). `410` means the body is
gone for good.

The `id` endpoints work on messages in the user's own mailboxes. A message in someone else's
shared mailbox shows up in lists and searches, but its `id` answers `404`.

## Mark as read, flag and tag

```bash
curl -s -X PATCH -H "Authorization: Bearer $TOKEN" $SORA_USER/user/messages/98321 \
  -d '{"add_flags": ["\\Seen", "\\Flagged", "$Work"], "remove_flags": ["\\Draft"]}'
```

- System flags start with a backslash, written `\\` in JSON: `\\Seen`, `\\Answered`,
  `\\Flagged`, `\\Deleted`, `\\Draft`.
- Anything else is a keyword (tag). It must be a valid IMAP keyword: ASCII, no spaces, none of
  `( ) { % * " \ ]`.
- `"Seen"` without the backslash is refused with a hint, so a typo does not create a keyword.
- A message holds at most 50 keywords (`422` beyond that).
- Removing `\Flagged` also removes flag colour keywords.

The answer holds the updated message in `data`. IMAP clients see the change at their next
poll.

## Delete a message

```bash
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" $SORA_USER/user/messages/98321
```

This only adds `\Deleted`. The message stays in the mailbox until an IMAP client expunges it;
the User API has no expunge. Show such messages as deleted in your client, or move users to a
client that expunges.

## Search a mailbox

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SORA_USER/user/mailboxes/INBOX/search?q=quarterly%20report"
```

A message matches when the text appears in its subject, in the first sender's address or name,
in the first `To` recipient's address or name, or in the first `Cc` address; or when every word
of the query appears in its body text. `q` is plain text: there are no `from:` style prefixes
and no other parameters.

At most 100 matches come back, newest first. When more matched, `truncated` is `true`; ask
the user for a more specific query. Body matches depend on the search index, which a
background worker fills shortly after delivery; see [Search](Search).

## Manage Sieve filters

Store a script (this does not activate it):

```bash
curl -s -X PUT -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters/main \
  -d '{"script": "require \"fileinto\";\nif header :contains \"List-Id\" \"announce\" {\n  fileinto \"Lists\";\n}\n"}'
```

Activate it, list scripts, read one, delete one:

```bash
curl -s -X POST -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters/main/activate
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters/main
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters/main
```

- Script names: letters, digits, `-`, `_`, `.`; up to 128 characters. At most 100 scripts per
  account, 64 KiB each.
- A script that does not compile with the server's enabled extensions is refused with
  `400 Script validation failed: ...`.
- One script is active at a time. Activating one deactivates the others. To have none active,
  delete the active script.

Ask which extensions you may use before you offer rules in your interface:

```bash
curl -s -H "Authorization: Bearer $TOKEN" $SORA_USER/user/filters/capabilities
```

More on the language and what delivery does: [Sieve and Vacation](Sieve-and-Vacation).

## Calling the API from a web page

A browser page on another origin may call the API only when `allowed_origins` lists that
origin:

```toml
allowed_origins = ["https://webmail.example.com"]
```

- Write the exact origin: scheme, host, and port if it is not the default.
- `["*"]` allows every origin, without credentials. Avoid it in production.
- With the default `[]`, browsers block cross-origin calls.

Store the token where your app keeps secrets, and never put it in a URL.

## Running several backends

With many users, put a User API proxy (`type = "user_api_proxy"`) in front of several User
API backends. The proxy sends each user's requests to the backend that holds their account,
using the same routing as the IMAP and POP3 proxies (remote lookup, pools, affinity,
consistent hashing). See [Proxy and Routing](Proxy-and-Routing).

```toml
[[server]]
type = "user_api_proxy"
name = "user-api-proxy"
addr = ":8443"
tls = true
remote_addrs = ["10.0.0.21:8081", "10.0.0.22:8081"]
jwt_secret = "the-same-secret-as-the-backends"
remote_use_proxy_protocol = true
```

On each backend, set `proxy_protocol = true`, and list the proxies in `[servers]
trusted_networks`. Without this, the backends see every request coming from the proxy: the
login rate limiter then treats all users as one client and may block the proxy itself. The
backends do not read `X-Forwarded-For`.

Every backend and the proxy need the same `jwt_secret`, and the backends the same
`token_issuer`.

The proxy answers CORS preflights only for `/user/auth/*`. Browser apps on another origin
cannot call the other endpoints through it; serve them from the same origin, or put a reverse
proxy in front that handles `OPTIONS`.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| The log says `HTTP User API server enabled but no JWT secret configured - skipping` | `jwt_secret` is empty. | Set a secret of at least 32 bytes. |
| Tokens expire after 24 hours although `token_duration = "7d"` | Durations use Go syntax, which has no days. | Write `"168h"`. |
| Every call answers `401 Invalid or expired token` after a reload | `jwt_secret` changed. | Expected: users log in again. |
| `/raw` and `/body` always answer `503 Storage temporarily unavailable` | The node runs no IMAP, POP3 or LMTP server, so it has no S3 access. | Run the User API on a mail node. |
| A user is blocked from logging in after others failed | Behind a proxy without PROXY protocol, all users share the proxy's address in the rate limiter. | Enable PROXY protocol on both sides, as above. |
| The browser blocks the response | The page's origin is not in `allowed_origins`. | Add the exact origin. |
| `500` when subscribing to a mailbox | The mailbox does not exist. | Create it first. |
| A deleted message is still listed | `DELETE` only sets `\Deleted`. | Expunge from an IMAP client, or hide `\Deleted` messages. |
| A search misses words in a long-past message | The body index is subject to `fts_retention`. | See [Search](Search). |
