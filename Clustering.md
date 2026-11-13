Sora nodes can join a cluster: they find each other over a gossip protocol and share a small amount of live state. This page explains when you need the cluster, exactly what it shares and what it does not, how the leader is chosen, and what happens when a node or the network fails. It is for operators who run more than one Sora node, or a proxy that needs per-user limits. Every key is on [Cluster configuration](Config-Cluster), [Cluster setup](Setup-Cluster) walks through a deployment, and the full reference is [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md).

## What the cluster is

Each node runs [memberlist](https://github.com/hashicorp/memberlist), a gossip library from HashiCorp. Gossip means a node sends each message to a few random other nodes, and they pass it on, until every node has it. The nodes also probe each other about once a second, so they notice quickly when one disappears.

The cluster is not a database. It has no quorum, no vote, and it stores nothing on disk. Everything it carries lives in the memory of the nodes. A restarted node learns the connection counts again from the others, but affinity only from later changes or from its own cache file (see below).

You turn it on with `[cluster] enabled = true`. It is off by default.

## When you need it

You do not need the cluster for a single Sora node that serves IMAP, POP3, LMTP and ManageSieve itself. Backend servers count connections locally and never use the cluster.

You need it as soon as you want one of these:

| You want | Why it needs the cluster |
|---|---|
| `max_connections_per_user` or `max_connections_per_user_per_ip` on an IMAP, POP3 or ManageSieve proxy | A proxy only counts per-user connections in cluster mode. Without the cluster the two keys do nothing on a proxy, even on a single proxy node. |
| To kick a user's proxy sessions (`sora-admin connections kick`, or the admin API) | A kick reaches proxy sessions only through the cluster's connection tracking. |
| `enable_affinity = true` on a proxy, so a user keeps landing on the same backend | The affinity store only exists in cluster mode. |
| Several nodes that get certificates from Let's Encrypt | Without the cluster every node orders and renews every certificate on its own. |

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
3. Every node applies it to its listeners of the same protocol: a kick closes the user's sessions and drops the user's entries from the proxy's lookup cache; a password change only drops those entries, so the next login is looked up again. The proxies' persistent auth cache is not touched; see [Proxy and Routing](Proxy-and-Routing).

So call the admin API on a node that runs the proxy listeners. If the node you call has no connection tracking at all, the kick fails with `503 Connection tracking not available (requires cluster mode)`. Backend servers do not share kicks: a kick closes backend sessions only on the node that handled it. Closing a proxy session closes its backend connection too.

### Backend affinity

Affinity remembers which backend a user was last sent to, per protocol, so the next connection goes to the same backend. The IMAP, POP3, ManageSieve and LMTP proxies use it only with `enable_affinity = true` in their `[[server]]` block; the User API proxy uses it whenever the cluster is on. How it fits into routing is explained on [Proxy and Routing](Proxy-and-Routing).

The cluster shares the affinity store:

- Every change is gossiped to all nodes. The newest assignment wins.
- An entry lives for `[cluster.affinity] ttl`, 24 hours by default.
- There is no full-state swap for affinity. A node that joins later only learns new assignments, unless you give it `[cluster.affinity] cache_path`, a local SQLite file it saves entries to and reloads at startup.

### Leadership for Let's Encrypt

One node is the leader. Only Let's Encrypt uses it: only the leader orders and renews certificates. The certificates themselves do not travel over the cluster; the nodes share them through an S3 bucket. See [Let's Encrypt setup](Setup-Lets-Encrypt).

## What stays on one node

Many things are not shared. Knowing which saves surprises:

| Thing | Where it lives |
|---|---|
| Authentication rate limits (failure counts, delays, blocked IPs) | Each listener on each node, separately. An attacker who spreads attempts over several nodes meets each node's limits on its own. The `[cluster.rate_limit_sync]` keys exist but nothing reads them. See [Authentication](Authentication). |
| `max_connections` and `max_connections_per_ip` | Each listener on each node. |
| Per-user limits on backends | Each backend server. |
| Proxy lookup cache | Each proxy server, in memory. The cluster only tells it to drop a user's entries. |
| Proxy auth cache (`[auth_cache]`) | A SQLite file on each proxy node. The cluster does not touch it. |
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

Each node listens on one IPv4 address and port (`addr`, default port 7946) and tells the others to reach it there. That is why `addr` must be the node's real private IPv4 address: `0.0.0.0`, `localhost`, host names and IPv6 addresses all stop startup.

At startup the node contacts the nodes in `peers`. Reaching one live member is enough to learn about all of them. If none answers, the node starts anyway and retries every 10 seconds until it has seen all its peers.

Open the gossip port between the cluster nodes on **both TCP and UDP**. UDP carries the gossip and the health probes; TCP carries joins, the 30-second full-state swap, and kicks. Nothing else needs to reach it.

Node names (`node_id`, default the host name) must be unique. The connection tracking also tells nodes apart by **host name**, so every node needs its own host name too.

## Encryption

All gossip is encrypted and authenticated with AES-256-GCM, using `secret_key`. The key is required: without it Sora refuses to start, because anyone who can reach the gossip port could otherwise forge kicks. Generate one with `openssl rand -base64 32` and use the same key on every node.

A node with a different key cannot join. Sora takes only one key, so changing it means restarting all nodes with the new key together; during the change the old-key and new-key nodes form two separate clusters.

## When things fail

**A node stops cleanly.** It closes its sessions, announces that it leaves, and the others remove it at once. The leader is recomputed within 5 seconds.

**A node crashes or loses the network.** The others notice within a few seconds (up to about half a minute in a larger cluster) and recompute the leader. They keep its connection counts for 5 minutes.

**The leader dies.** The next smallest name takes over Let's Encrypt. If the old leader was in the middle of ordering a certificate, new orders for that name may wait up to 10 minutes for its database claim to expire. Certificates already stored keep working everywhere.

**A node restarts.** It joins through `peers`, gets connection counts at the next full-state swap (within about 30 seconds), and only new affinity entries unless `cache_path` is set.

**The network splits.** Each side sees only its own nodes and picks its own leader. Proxies keep working; after 5 minutes each side stops counting the other side's connections. Once the network is back, memberlist only keeps trying to reach the lost nodes for about 30 seconds, and Sora retries its `peers` only at startup. A split that lasted longer may leave two clusters: if the nodes still name different leaders, restart the nodes on one side.

**Clocks drift.** Every message carries the sender's time, and receivers ignore messages more than 5 minutes old. A node whose clock is more than 5 minutes behind has its kicks, counts and affinity changes ignored. Run NTP on every node.

## What to watch

- **The log.** At startup look for `Cluster manager initialized` (with `members` and `leader`) and for `Cluster leader changed`; every node should name the same leader. `Failed to join cluster peers` means a peer was unreachable or has a different key.
- **Metrics.** `sora_connection_tracker_broadcast_queue_size` should stay low; if it keeps growing, gossip is not getting out. `sora_connection_tracker_users` should be about the same on every proxy node of one protocol, since each node counts the whole cluster's users. See [Monitoring](Monitoring).
- **The gossip port.** `nc -zv 10.0.0.12 7946` checks TCP. UDP needs a firewall rule you can see; it cannot be tested this way.

There is no command that lists the members; the log and the admin API are how you check.

## Related pages

- [Cluster configuration](Config-Cluster): every `[cluster]` key.
- [Cluster setup](Setup-Cluster): three proxy nodes in one cluster, step by step.
- [Let's Encrypt setup](Setup-Lets-Encrypt): certificates across a cluster.
- [Proxy and Routing](Proxy-and-Routing): how affinity is used to pick a backend.
- [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md): the full reference, including queue sizes and limits.
