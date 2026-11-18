Sora nodes can join a cluster: they find each other over a gossip protocol and share a small amount of live state. This page explains when you need the cluster, exactly what it shares (connection counts, kicks, backend affinity, password-guessing protection, Let's Encrypt leadership) and what it does not, how the leader is chosen, and what happens when a node or the network fails. It is for operators who run more than one Sora node, or a proxy that needs per-user limits. Every key is on [Cluster configuration](Config-Cluster), [Cluster setup](Setup-Cluster) walks through a deployment, and the full reference is [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md).

## What the cluster is

Each node runs [memberlist](https://github.com/hashicorp/memberlist), a gossip library from HashiCorp. Gossip means a node sends each message to a few random other nodes, and they pass it on, until every node has it. The nodes also probe each other about once a second, so they notice quickly when one disappears.

The cluster is not a database. It has no quorum, no vote, and it stores nothing on disk. Everything it carries lives in the memory of the nodes. A restarted node learns the connection counts again from the others, but affinity only from later changes or from its own cache file (see below).

You turn it on with `[cluster] enabled = true`. It is off by default.

## When you need it

You do not need the cluster for a single Sora node that serves IMAP, POP3, LMTP and ManageSieve itself. Backend servers count connections locally and never use the cluster.

You need it as soon as you want one of these:

| You want | Why it needs the cluster |
|---|---|
| `max_connections_per_user` or `max_connections_per_user_per_ip` on an IMAP, POP3 or ManageSieve proxy | A proxy only counts per-user connections in cluster mode. Without the cluster the two keys do nothing on a proxy, even on a single proxy node, and startup warns about them. |
| To kick a user's proxy sessions (`sora-admin connections kick`, or the admin API) | A kick reaches proxy sessions only through the cluster's connection tracking. |
| `enable_affinity = true` on a proxy, so a user keeps landing on the same backend | The affinity store only exists in cluster mode, with `[cluster.affinity] enabled = true`. |
| Several nodes that get certificates from Let's Encrypt | Without the cluster every node orders and renews every certificate on its own. |
| `max_connections_per_ip` on IMAP, POP3 or ManageSieve proxies, counted over all proxy nodes | Without the cluster each proxy listener counts only its own connections. |
| Password-guessing protection (`auth_rate_limit`) shared by IMAP, POP3 or ManageSieve proxies | Without the cluster each proxy listener counts failures and blocks addresses on its own, so an attacker starts afresh on every node. |

A single proxy node can be a cluster of one. Set `enabled = true` with no `peers`; the node is then its own leader.

## What the cluster carries

### Connection counts and per-user limits

In cluster mode, every IMAP, POP3 and ManageSieve proxy listener counts the connections of each signed-in user, per client IP, and tells the other nodes about every change. Each node therefore knows how many connections a user has on all proxy nodes of that protocol.

Two keys in a proxy's `[[server]]` block use these counts:

- `max_connections_per_user`: a user's connections on all proxy nodes of this protocol.
- `max_connections_per_user_per_ip`: a user's connections from one client IP on all proxy nodes of this protocol.

Both default to `0`, no limit. A login that would go over a limit is refused. IMAP connections never count against a POP3 limit.

Things to know:

- The counts are eventually consistent. Gossip runs every 200 ms, so news normally arrives within a fraction of a second, but two logins on two nodes at the same moment can both pass a limit.
- Every 30 seconds each node swaps its full state with one random other node, which repairs counts after a lost message.
- If a node disappears without saying goodbye, the others keep its counts for 5 minutes before dropping them. Its users may hit their limit early during that time.
- The LMTP proxy counts locally only, never shares, and never limits delivery connections.

The admin API shows the result: `GET /admin/connections` lists each user connected to the node you ask, with `local_count` (this node) and `total_count` (the whole cluster). See [Admin API](Admin-API).

### Kicks and password changes

The admin API can end a user's sessions, and it drops a user's cached logins when their password changes or a credential is deleted. On a proxy node in a cluster:

1. The node that handles the request applies it to its own proxy listeners.
2. It sends the event straight to every other node over TCP, and also queues it for gossip in case a node was unreachable.
3. Every node applies it to its listeners of the same protocol: a kick closes the user's sessions and drops the user's entries from the proxy's lookup cache; a password change drops the user's entries from the lookup cache and the persistent auth cache, so the next login is checked again.

A password change, a removed credential or a deleted account made through the admin API or `sora-admin` takes effect on every node, whichever node or tool makes it. For a kick, call the admin API on a node that runs the proxy listeners. If the node you call has no connection tracking at all, the kick fails with `503 Connection tracking not available (requires cluster mode)`. Backend servers do not share kicks: a kick closes backend sessions only on the node that handled it. Closing a proxy session closes its backend connection too.

### Backend affinity

Affinity remembers which backend a user was last sent to, per protocol, so the next connection goes to the same backend. The proxies use it only with `enable_affinity = true` in their `[[server]]` block. How it fits into routing is explained on [Proxy and Routing](Proxy-and-Routing).

The cluster shares the affinity store:

- The store runs on a node when the cluster is on and `[cluster.affinity] enabled = true` (the default). Without it, `enable_affinity` does nothing: the proxy routes by consistent hash, and startup warns about it.
- Every change is gossiped to all nodes. The newest assignment wins.
- An entry lives for `[cluster.affinity] ttl`, 24 hours by default.
- There is no full-state swap for affinity. A node that joins later only learns new assignments, unless you give it `[cluster.affinity] cache_path`, a local SQLite file it saves entries to and reloads at startup.

### Per-IP connection limits

On IMAP, POP3 and ManageSieve proxies, `max_connections_per_ip` caps how many connections one client address may hold. In cluster mode the count covers every proxy listener of that protocol that sets the key, on every node. Without the cluster each listener counts on its own.

The counts behave like the per-user counts above: eventually consistent, repaired by the 30-second state swap, and a vanished node's counts are dropped after 5 to 10 minutes. Addresses in `[servers] trusted_networks` are not counted. On backends and on the User API proxy the limit is always per listener.

### Password-guessing protection

In cluster mode, IMAP, POP3 and ManageSieve proxies with `auth_rate_limit` share their rate limiter with the other listeners of the same protocol, on every node and on their own node (for example an IMAP proxy on 143 and another on 993). `[cluster.rate_limit_sync]` controls it, and it is on by default:

- **IP blocks** (`sync_blocks`): when an address reaches `max_attempts_per_ip`, every listener of the protocol blocks it until the same time.
- **Failure counts and delays** (`sync_failure_counts`): once an address has reached `delay_start_threshold` failures, each further failure is shared, so the progressive delay grows on every node. A successful login from the address clears its count everywhere, except on a listener that blocks the address.
- **Per-name failures** are always shared while sharing is on.
- The short per-listener blocks (Tier 1) are never shared.

Each listener applies what it receives under its own settings: an address in its `exempt_networks` is never blocked, and a received delay is capped at its `max_delay`. Set the `[cluster.rate_limit_sync]` keys the same on every node. There is no full-state swap for this state: a restarted node forgets its blocks and learns new ones from gossip. `sora-admin stats blocked` lists one node's blocks, the received ones included. See [Authentication](Authentication) for the rate limiter itself.

### Leadership for Let's Encrypt

One node is the leader. Only Let's Encrypt uses it: only the leader orders and renews certificates. The certificates themselves do not travel over the cluster; the nodes share them through an S3 bucket. See [Let's Encrypt setup](Setup-Lets-Encrypt).

## What stays on one node

Many things are not shared. Knowing which saves surprises:

| Thing | Where it lives |
|---|---|
| `max_connections` | Each listener on each node. |
| Per-user limits and `max_connections_per_ip` on backends, and `max_connections_per_ip` on the User API proxy | Each listener. |
| Rate limits of the backends, the User API and the User API proxy, and the proxies' Tier 1 blocks | Each listener, in memory. |
| Proxy lookup cache | Each proxy server, in memory. The cluster only tells it to drop a user's entries. |
| Proxy auth cache (`[auth_cache]`) | A SQLite file on each proxy node. |
| Backend health | Each proxy checks its backends itself. |
| Backend maintenance mode | PostgreSQL, polled by every proxy. See [Proxy and Routing](Proxy-and-Routing). |
| Certificates | The Let's Encrypt S3 bucket, and a local copy on each node. |
| Uploads, cleanup, account purges | PostgreSQL rows and locks. |

## Leader election

Every node works out the leader by itself, at startup and then every 5 seconds:

- The leader is the member with the smallest `node_id`, compared as plain text. `node-10` sorts before `node-2`, so pad the numbers: `node-01`, `node-02`.
- There is no vote and no hand-over. When the leader leaves, the next smallest name leads. When the smallest name comes back, it leads again.
- A change is logged as `Cluster leader changed`, with `old`, `new` and `is_leader`.

Nothing except Let's Encrypt cares which node leads. That has one trap: if your cluster mixes nodes that use Let's Encrypt with nodes that do not, and a node without Let's Encrypt has the smallest name, no node orders or renews certificates. Give the Let's Encrypt nodes the smallest names, or keep the other nodes out of the cluster. Backends gain nothing from the cluster unless they use Let's Encrypt.

## How nodes find each other

Each node listens on one IP address and port (`addr`, default port 7946) and tells the others to reach it there. That is why `addr` must be the node's real private IP address, IPv4 or IPv6: `0.0.0.0`, `::`, `localhost` and host names all stop startup.

At startup the node contacts the nodes in `peers`. Reaching one live member is enough to learn about all of them. If none answers, the node starts anyway. Every 10 seconds, for as long as it runs, it joins again the peers in its list that are not members, so a node that comes back, or the other side of a healed network split, rejoins without a restart. List each peer by the address in its own `addr`; a host name that resolves to several nodes works too.

Open the gossip port between the cluster nodes on **both TCP and UDP**. UDP carries the gossip and the health probes; TCP carries joins, the 30-second full-state swap, and kicks. Nothing else needs to reach it.

Node names (`node_id`, default the host name) must be unique.

## Encryption

All gossip is encrypted and authenticated with AES-256-GCM, using `secret_key`. The key is required: without it Sora refuses to start, because anyone who can reach the gossip port could otherwise forge kicks. Generate one with `openssl rand -base64 32` and use the same key on every node.

A node with a different key cannot join. Sora takes only one key, so changing it means restarting all nodes with the new key together; during the change the old-key and new-key nodes form two separate clusters.

## When things fail

**A node stops cleanly.** It closes its sessions, announces that it leaves, and the others remove it at once. The leader is recomputed within 5 seconds.

**A node crashes or loses the network.** The others notice within a few seconds (up to about half a minute in a larger cluster) and recompute the leader. They keep its connection counts for 5 minutes (per-IP counts up to 10). IP blocks it sent stay in force until they end.

**The leader dies.** The next smallest name takes over Let's Encrypt. If the old leader was in the middle of ordering a certificate, new orders for that name may wait up to 10 minutes for its database claim to expire. Certificates already stored keep working everywhere.

**A node restarts.** It joins through `peers`, gets connection counts at the next full-state swap (within about 30 seconds), only new affinity entries unless `cache_path` is set, and rate-limit state only from new gossip.

**The network splits.** Each side sees only its own nodes and picks its own leader. Proxies keep working; after 5 minutes each side stops counting the other side's connections. Once the network is back, the nodes re-join the peers in their lists, and the two sides become one cluster with one leader again.

**Clocks drift.** Every message carries the sender's time, and receivers ignore messages more than 5 minutes old. A node whose clock is more than 5 minutes behind has its kicks, counts, affinity changes and rate-limit events ignored. Run NTP on every node.

## What to watch

- **The log.** At startup look for `Cluster manager initialized` (with `members` and `leader`) and for `Cluster leader changed`; every node should name the same leader. `Failed to join cluster peers` at startup, or `Cluster: Configured peers are not members and could not be joined - retrying` later, means a peer is unreachable or has a different key. `Cluster: Rejoined configured peers` says it is back.
- **Metrics.** `sora_connection_tracker_broadcast_queue_size` should stay low; if it keeps growing, gossip is not getting out. `sora_connection_tracker_users` should be about the same on every proxy node of one protocol, since each node counts the whole cluster's users. See [Monitoring](Monitoring).
- **The gossip port.** `nc -zv 10.0.0.12 7946` checks TCP. UDP needs a firewall rule you can see; it cannot be tested this way.

There is no command that lists the members; the log and the admin API are how you check.

## Related pages

- [Cluster configuration](Config-Cluster): every `[cluster]` key.
- [Cluster setup](Setup-Cluster): three proxy nodes in one cluster, step by step.
- [Let's Encrypt setup](Setup-Lets-Encrypt): certificates across a cluster.
- [Proxy and Routing](Proxy-and-Routing): how affinity is used to pick a backend.
- [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md): the full reference, including queue sizes and limits.
