The Admin API lets you run Sora over HTTP: create accounts, change passwords, delete and restore accounts and mail, push a message into a mailbox, disconnect users, and check health and queues. This page walks through the common jobs with `curl`. It is for operators and for anyone writing provisioning scripts. Every endpoint, field and status code is in the reference, [ADMIN_API.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_API.md); a machine-readable OpenAPI description is in the repository at `server/adminapi/admin_api_openapi.yaml`. The configuration keys are on [HTTP APIs configuration](Config-HTTP-APIs).

## Before you start

### Turn it on

Add a server block to your config file and restart Sora:

```toml
[[server]]
type = "http_admin_api"
name = "admin-api"
addr = "127.0.0.1:8080"
api_key = "paste-a-long-random-key-here"
allowed_hosts = ["127.0.0.1"]
```

Make a key with `openssl rand -hex 32`. Sora refuses to start if the key is shorter than 16
characters. With an empty key, the server is skipped and the log says
`HTTP Admin API server enabled but no API key configured - skipping`.

The Admin API always needs `[database]`. It does not need S3.

### Keep it private

`api_key` opens every endpoint. For tools that only read, such as monitoring and dashboards, set
a second key, `read_only_api_key`. It works for `GET` requests only, and any other method made
with it gets `403 {"error":"API key is read-only"}`. It follows the same rules as `api_key` and
must differ from it. There are no per-endpoint rights beyond that. So:

- Listen on `127.0.0.1` or a private address, not on the internet.
- Set `allowed_hosts` to the addresses of the machines that call it. Use IP addresses or CIDR
  blocks; host names never match.
- Use `tls = true` when calls cross a network you do not control (see [TLS configuration](Config-TLS)).
- If a load balancer in front of it sends PROXY protocol headers, set `proxy_protocol = true`
  and list the load balancer in `[servers] trusted_networks`.

### Set up your shell

The examples on this page use two variables:

```bash
export SORA_ADMIN=http://127.0.0.1:8080
export API_KEY=paste-a-long-random-key-here
```

Check that it answers:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/config
```

You get a JSON object starting with `"server_type": "sora-http-api"`. A `403` with
`Host not allowed` means your address is not in `allowed_hosts`; a `401` with
`Invalid API key` means the key is wrong.

The API reads a JSON body whatever its `Content-Type`, so the examples below leave that
header out. Mail delivery is the exception: there the header picks the format.

### Pick the right node

Account, mail-restore, usage, ACL and health requests only use the database, so any node with
the Admin API can answer them. Some requests act on the node that answers:

| Job | The answering node needs |
|---|---|
| Disconnect a user, see sessions | Its own IMAP, POP3 or ManageSieve servers, or proxies in a cluster |
| Deliver a message | An IMAP, POP3 or LMTP server (it uses that server's upload queue) |
| Cache statistics and purge | An IMAP, POP3 or LMTP server (the cache lives there) |
| Proxy backend health | Proxy servers |
| Affinity | `[cluster]` enabled, with `[cluster.affinity] enabled = true` |

## Accounts

### Create an account

```bash
curl -s -X POST $SORA_ADMIN/admin/accounts \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"email": "alice@example.com", "password": "a strong password"}'
```

Answer (`201`):

```json
{"account_id": 1042, "email": "alice@example.com", "message": "Account created successfully"}
```

Sora hashes the password with bcrypt. If you already have a hash, send `password_hash`
instead of `password`. It is stored as given, so it must be in a scheme Sora can check (see
[Authentication](Authentication)).

If the address already exists, the answer is `409`. To check an address without creating
anything:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com/exists
```

```json
{"email": "alice@example.com", "exists": true, "deleted": false, "status": "active"}
```

### Create an account with several addresses

Each address is a credential with its own password. Exactly one is the primary identity:

```bash
curl -s -X POST $SORA_ADMIN/admin/accounts \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"credentials": [
        {"email": "alice@example.com", "password": "secret-one", "is_primary": true},
        {"email": "info@example.com", "password": "secret-two", "is_primary": false}
      ]}'
```

All addresses are created together, or none are.

### Look up an account

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com
```

Any of the account's addresses works. You get its id, status (`active` or `deleted`), all
its addresses, and its mailbox count, message count and `storage_used` in bytes.

### Change a password

```bash
curl -s -X PUT $SORA_ADMIN/admin/accounts/alice@example.com \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"password": "a new strong password"}'
```

This changes the password of the address in the path only. Other addresses of the account
keep theirs. The old password stops working at the next login: Sora drops the account's
cached logins on every node. Sessions already open stay open; disconnect the user (below) if
they must sign in again.

### Add or remove an address

Add an alias to the account that owns `alice@example.com`:

```bash
curl -s -X POST $SORA_ADMIN/admin/accounts/alice@example.com/credentials \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"email": "a.smith@example.com", "password": "alias password"}'
```

List the account's addresses:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com/credentials
```

Remove one:

```bash
curl -s -X DELETE -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/credentials/a.smith@example.com
```

You cannot remove the primary address or the last one; the answer is `400` and says why.
The API cannot change which address is primary; use the [Admin Tool](Admin-Tool) for that.

### Delete an account, and undo it

```bash
curl -s -X DELETE -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com
```

This is a soft delete. The account stops signing in and receiving mail, and its sessions are
closed. Its mail stays until the cleaner removes it after `[cleanup] grace_period` (14 days
unless you changed it). Until then you can bring it back:

```bash
curl -s -X POST -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com/restore
```

### Delete an account for good

To remove an account and all its mail without waiting for the grace period, add
`?purge=true`:

```bash
curl -s -X DELETE -H "Authorization: Bearer $API_KEY" \
  "$SORA_ADMIN/admin/accounts/alice@example.com?purge=true"
```

The answer is `202 Accepted`. The account is taken out of service at once and marked for
purging. The deletion itself runs in the background, on a node that has S3 (any node with an
IMAP, POP3 or LMTP server), within about 30 seconds. Watch it finish:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/accounts/alice@example.com
```

While the purge waits, the answer shows `purge_requested_at`. When the account is gone, you
get `404`. A restore before the purge starts cancels it. Once it has started there is no way
back. More on what a purge removes: [Mail Storage](Mail-Storage).

### Export usage for every account

`/admin/usage/accounts` returns accounts in pages of up to 10000, in id order. Follow
`next_after` until it is missing:

```bash
after=0
while :; do
  page=$(curl -s -H "Authorization: Bearer $API_KEY" \
    "$SORA_ADMIN/admin/usage/accounts?after=$after&limit=10000")
  echo "$page" | jq -c '.accounts[] | {primary_email, storage_used, message_count}'
  after=$(echo "$page" | jq -r '.next_after // empty')
  [ -z "$after" ] && break
done
```

`storage_used` is in bytes. Deleted accounts are not listed.

To list one domain's accounts instead (no paging):

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/domains/example.com/accounts
```

## Mail

### Restore mail a user deleted

When a mail client expunges a message, Sora keeps it until the grace period ends. First look
at what can be restored:

```bash
curl -s -H "Authorization: Bearer $API_KEY" \
  "$SORA_ADMIN/admin/accounts/alice@example.com/messages/deleted?mailbox=INBOX&since=2026-03-01"
```

Then restore by id, or by the same filters:

```bash
curl -s -X POST $SORA_ADMIN/admin/accounts/alice@example.com/messages/restore \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"mailbox": "INBOX", "since": "2026-03-01"}'
```

Messages go back to the mailbox they came from, which is created again if it was deleted.
They get new UIDs, so mail clients download them again. If the request fails part-way, send it
again: what was restored stays restored, and the rest follows.

The message list uses Go field names (`ID`, `MailboxPath`, `ExpungedAt`), unlike most of the
API.

### Deliver a message

The API can deliver mail the way LMTP does, Sieve rules and vacation replies included. Call it
on a node that runs an IMAP, POP3 or LMTP server.

```bash
curl -s -X POST "$SORA_ADMIN/admin/mail/deliver?recipients=alice@example.com" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: message/rfc822" \
  --data-binary @welcome.eml
```

Or as JSON:

```bash
curl -s -X POST $SORA_ADMIN/admin/mail/deliver \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"recipients": ["alice@example.com"],
       "message": "From: it@example.com\r\nTo: alice@example.com\r\nSubject: Welcome\r\n\r\nHello Alice.\r\n"}'
```

The answer lists each recipient with `accepted: true` or an `error`. With one recipient, a
failure is `400` (bad or unknown address) or `503` (a server-side problem: retry later). With
several recipients, any failure gives `207` and you check each entry. A node without an IMAP,
POP3 or LMTP server answers every delivery `503 Mail delivery not available on this node: no
upload worker`; send it to a mail node instead.

To put a message straight into a folder, without Sieve, add `"mailbox": "Archive"` to the
JSON. For migrations, `"uid"` and `"uid_validity"` keep the IMAP numbers.

## Sessions

### See who is connected

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/connections
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/connections/user/alice@example.com
```

Each entry is an account on one server of this node, with `local_count` (sessions here) and
`total_count` (including other cluster nodes, for proxies in a cluster).

### Disconnect a user

```bash
curl -s -X POST $SORA_ADMIN/admin/connections/kick \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"user_email": "alice@example.com"}'
```

Add `"protocol": "imap"` (or `pop3`, `managesieve`, `lmtp`) to disconnect only those
sessions. The field is `user_email`, not `email`.

Sessions on this node close at once. In a cluster, the other nodes get the kick within
seconds. A kick does not lock the user out; their client may reconnect straight away. To keep
them out, change the password or delete the account first, then kick.

A `503 Connection tracking not available` answer means this node has no servers to kick
on. Call a node that runs them.

## Monitoring

### Check health

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/health/overview
```

```json
{"overall_status": "healthy", "component_count": 8, "healthy_count": 8, "degraded_count": 0,
 "unhealthy_count": 0, "unreachable_count": 0, "last_updated": "2026-03-10T08:20:00Z"}
```

Each node with a database writes its checks (database, S3, cache, relay queue and others)
under its host name. Look at one host, or at one component:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/health/servers/mail1
curl -s -H "Authorization: Bearer $API_KEY" \
  $SORA_ADMIN/admin/health/servers/mail1/components/s3_storage
```

A node that stops reporting keeps its last state, so check `last_check` too. For alerting,
the Prometheus metrics are the better source: see [Monitoring](Monitoring).

### Check the upload queue

New mail is uploaded to S3 in the background. To see the backlog for the whole system:

```bash
curl -s -H "Authorization: Bearer $API_KEY" \
  "$SORA_ADMIN/admin/uploader/status?show_failed=true"
```

Uploads that reached your `[uploader] max_attempts` count as failed. The answer uses Go field
names: `TotalPending`, `TotalPendingSize`, `FailedUploads`, `OldestPending`.
A growing `OldestPending` age means uploads are stuck; see [Mail Storage](Mail-Storage).

### See blocked addresses

```bash
curl -s -H "Authorization: Bearer $API_KEY" "$SORA_ADMIN/admin/auth/blocked?protocol=imap"
```

This lists the addresses (and address-and-user pairs) that this node's login rate limiters
block right now. Leave out `protocol` for all of them. See [Authentication](Authentication).

### Check proxy backends

On a proxy node:

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/proxy/backends
```

Each proxy lists its backends with `is_healthy`, failure counts, `pool` and `in_maintenance`.
See [Proxy and Routing](Proxy-and-Routing).

### Local cache

```bash
curl -s -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/cache/stats
curl -s -X POST -H "Authorization: Bearer $API_KEY" $SORA_ADMIN/admin/cache/purge
```

Purging only empties this node's disk cache; bodies come back from S3 on demand.

### Inspect and change affinity

With a cluster and `[cluster.affinity] enabled = true`, proxies remember which backend each
user last used, per protocol. To see, move or forget a user's backend:

```bash
curl -s -H "Authorization: Bearer $API_KEY" "$SORA_ADMIN/admin/affinity?user=alice@example.com&protocol=imap"
curl -s -X POST $SORA_ADMIN/admin/affinity \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"user": "alice@example.com", "protocol": "imap", "backend": "10.0.0.12:143"}'
curl -s -X DELETE -H "Authorization: Bearer $API_KEY" \
  "$SORA_ADMIN/admin/affinity?user=alice@example.com&protocol=imap"
```

A user without an affinity gets `404`. You can set only `imap`, `pop3` or `managesieve`
affinities, and only to a backend that a proxy on this node is configured with. Changes are
gossiped to the other nodes.

To list every affinity the node holds, optionally for one protocol or one backend (for
example before taking that backend down):

```bash
curl -s -H "Authorization: Bearer $API_KEY" "$SORA_ADMIN/admin/affinity/list?backend=10.0.0.11:143"
```

Nodes do not swap their whole tables, so a node that was down or joined later may list fewer
entries than its peers. `GET /admin/affinity/stats` gives the counts per protocol.

## Shared mailboxes

Give `bob@example.com` read and write access to a shared mailbox owned by
`sales-lead@example.com`:

```bash
curl -s -X POST $SORA_ADMIN/admin/mailboxes/acl/grant \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"owner": "sales-lead@example.com", "mailbox": "Shared/Sales",
       "identifier": "bob@example.com", "rights": "lrswi"}'
```

A grant replaces the identifier's rights; it does not add to them. List and revoke:

```bash
curl -s -H "Authorization: Bearer $API_KEY" \
  "$SORA_ADMIN/admin/mailboxes/acl?owner=sales-lead@example.com&mailbox=Shared/Sales"
curl -s -X POST $SORA_ADMIN/admin/mailboxes/acl/revoke \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"owner": "sales-lead@example.com", "mailbox": "Shared/Sales", "identifier": "bob@example.com"}'
```

What each right letter means, and the same-domain rule: [Shared Mailboxes](Shared-Mailboxes).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| The log says `HTTP Admin API server enabled but no API key configured - skipping` | `api_key` is empty. | Set a key of at least 16 characters. |
| Sora exits at start-up with `API key must be at least 16 characters` | The key is too short (or is the example placeholder). | Use `openssl rand -hex 32`. |
| `403 {"error":"Host not allowed"}` | Your address is not in `allowed_hosts`, or the entry is a host name. | Add the caller's IP or CIDR. |
| `401 {"error":"Invalid API key"}` | Wrong key, or a reload changed it. | Check `api_key`; after SIGHUP the file's key is used. |
| `403 {"error":"API key is read-only"}` | A `POST`, `PUT` or `DELETE` was sent with `read_only_api_key`. | Use `api_key` for changes. |
| `405 Method not allowed` on `GET /admin/accounts` | There is no "list all accounts" call. | Use `/admin/usage/accounts` or `/admin/domains/{domain}/accounts`. |
| `409` or `400` when creating an account | The address already exists, or belongs to an account in its deletion grace period. | Check with `/exists`; restore or purge the old account. |
| `400 user_email is required for kick operation` | The body used `email`. | Send `user_email`. |
| `503 Cache not available` | The node has no IMAP, POP3 or LMTP server. | Call a mail node. |
| `503 Mail delivery not available on this node: no upload worker` | The node has no IMAP, POP3 or LMTP server. | Send deliveries to a mail node. |
| `503 Affinity manager not enabled on this server` | `[cluster]` or `[cluster.affinity]` is not enabled, so there is no affinity table. | Affinity needs a cluster with its affinity store: see [Clustering](Clustering). |
| A purged account still shows `purge_requested_at` after minutes | No node with S3 is running the purge worker, or purges keep failing. | Check the logs of the mail nodes and the `sora_account_purge_oldest_pending_seconds` metric. |
