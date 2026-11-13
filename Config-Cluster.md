This page lists every key of the `[cluster]` section and its two subsections, `[cluster.affinity]` and `[cluster.rate_limit_sync]`, with defaults, the errors that stop startup, and advice on each. It is for operators who configure several Sora nodes. [Clustering](Clustering) explains what the cluster shares and why, [Cluster setup](Setup-Cluster) walks through a deployment, and the full reference is [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md).

## Example

Three nodes, `10.0.0.11` to `10.0.0.13`. This is the first node's configuration:

```toml
[cluster]
enabled = true
node_id = "node-01"                            # unique per node; the smallest leads
addr = "10.0.0.11:7946"                        # this node's private IPv4 address and gossip port
peers = ["10.0.0.12:7946", "10.0.0.13:7946"]   # the other nodes
secret_key = "REPLACE-WITH-OUTPUT-OF-openssl-rand-base64-32"

[cluster.affinity]
ttl = "24h"
cleanup_interval = "1h"
cache_path = "/var/cache/sora/affinity.db"
```

On the other nodes only `node_id`, `addr` and `peers` change. `secret_key` is the same everywhere.

## `[cluster]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `false` | Joins this node to a gossip cluster. |
| `addr` | String | None | This node's gossip address: an IPv4 address, optionally with `:port`. Required when `enabled`. |
| `port` | Integer | `7946` | The gossip port, used on TCP and UDP, when `addr` has no port. |
| `node_id` | String | The host name | This node's name in the cluster. Must be unique; the smallest name leads. |
| `peers` | Array of strings | `[]` | Other nodes to contact at startup, as `host` or `host:port`. |
| `secret_key` | String | None | Encrypts and authenticates all gossip. Base64 of exactly 32 bytes, the same on every node. Required when `enabled`. |
| `max_event_queue_size` | Integer | `50000` | Advanced. See below. |

### `enabled`

With `enabled = true`, Sora starts the cluster while it starts up, after the database and S3. If the cluster cannot start, Sora exits; it does not fall back to running alone.

### `addr` and `port`

`addr` is both the address Sora listens on for gossip and the address it tells the other nodes to use. So it must be the node's own private IPv4 address, one that the other nodes can reach:

- `0.0.0.0`, `localhost`, an empty value, `::` and `::1` stop startup with `cluster addr '<value>' must be a specific IP address reachable from other nodes`.
- A host name or any other IPv6 address stops startup with `failed to create memberlist: ...`. Write the IPv4 address.
- An address the host does not have, or a port already in use, also stops startup with `failed to create memberlist: ...`.
- `127.0.0.1` works, with a warning, but only when all nodes run on one machine (for testing).

Write the port in `addr` (`"10.0.0.11:7946"`) or in `port`, not both. If both are set, the port in `addr` wins and Sora logs a warning. With neither, the port is `7946`.

Open this port between the cluster nodes on both TCP and UDP, and to nothing else.

### `node_id`

- Defaults to the host name. Setting it explicitly is clearer.
- Must be unique in the cluster.
- The leader is the smallest `node_id`, compared as text: `node-10` sorts before `node-2`. Pad numbers (`node-01`). If only some nodes use Let's Encrypt, make sure one of them has the smallest name (see [Leader election](Clustering#leader-election)).
- It is only the node's name in the gossip. It is not the name other mail servers see (that is the host name) and not the upload identity (`[uploader] instance_id`, see [Storage configuration](Config-Storage)). You can rename a node without affecting its queued uploads.

Separately from `node_id`, the connection tracking tells nodes apart by host name plus listener name. Give each node its own host name.

### `peers`

- The addresses of the other nodes, as an IP or host name, with or without a port. Without a port, this node's own gossip port is used.
- Reaching one live member is enough to learn about all the others, but list all of them so a node can start whichever ones are up.
- A peer that does not answer is not an error. Sora logs `Failed to join cluster peers (will retry in background)` and retries every 10 seconds, until it has seen as many members as it has peers, plus itself.
- Do not list the node's own address. Sora only removes an entry that equals its `node_id`, which an address never does, and its own address in the list keeps the retry going forever.
- An empty list makes a cluster of one, with the log line `No peers to join - running as standalone single-node cluster`.

### `secret_key`

Generate it once and copy it to every node:

```sh
openssl rand -base64 32
```

| Problem | Startup stops with |
|---|---|
| Missing | `cluster secret_key is required when cluster mode is enabled (generate one with: openssl rand -base64 32)` |
| Not valid base64 | `failed to decode cluster secret_key: ...` |
| Not 32 bytes after decoding | `cluster secret_key must be 32 bytes (got N bytes)` |

A node with a different key starts, but cannot join the others. Keep the key as secret as a password: it admits a node to the cluster, and the cluster can close any user's sessions.

### Advanced: `max_event_queue_size`

Each IMAP, POP3 and ManageSieve proxy listener queues its outgoing "connected" and "disconnected" events here before gossip sends them. When the queue is full, events are dropped (`Gossip: Broadcast queue full - dropping queued messages` in the log) and the next 30-second full-state swap repairs the counts. `0` or a negative value means the default, `50000`.

The default suits most deployments. Raise it if you see that warning during normal traffic. Watch `sora_connection_tracker_broadcast_queue_size` to see how full it gets.

## `[cluster.affinity]`

Affinity sends a user back to the backend they used last. The IMAP, POP3, ManageSieve and LMTP proxies use it when their `[[server]]` block has `enable_affinity = true`; the User API proxy uses it whenever the cluster is on. See [Proxy and Routing](Proxy-and-Routing).

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `false` | Has no effect. The affinity store exists whenever the cluster is on. |
| `ttl` | Duration | `"24h"` | How long an entry lives after it is set. |
| `cleanup_interval` | Duration | `"1h"` | How often expired entries are removed. |
| `cache_path` | String | `""` | A SQLite file that keeps entries across restarts. Empty means memory only. |

Durations take Go units (`"30m"`, `"24h"`) or whole days (`"7d"`). An invalid `ttl` or `cleanup_interval` logs a warning and uses the default.

About `cache_path`:

- Without it, a restarted node knows no affinities until new ones are gossiped; users may be sent to a different backend once.
- The directory must exist and be writable by the `sora` user. With the shipped systemd unit, only `/var/spool/sora`, `/var/cache/sora` and `/var/log/sora` are writable unless you add more with `ReadWritePaths`.
- If the file cannot be opened, Sora logs `Failed to initialize affinity cache - continuing without persistence` and runs without it. A corrupt file is deleted and recreated.

## `[cluster.rate_limit_sync]`

| Key | Type | What it does |
|---|---|---|
| `enabled` | Boolean | Nothing. |
| `sync_blocks` | Boolean | Nothing. |
| `sync_failure_counts` | Boolean | Nothing. |

Sora reads these keys but no part of it uses them. Authentication rate limits are counted per listener on each node. See [Authentication](Authentication) and [Authentication and Limits configuration](Config-Authentication-and-Limits).

## Related keys in `[[server]]` blocks

These live in the proxy blocks, are documented on [Proxies and Pools configuration](Config-Proxies-and-Pools), and depend on the cluster:

| Key | Needs the cluster for |
|---|---|
| `max_connections_per_user` | Counting a user's connections on all IMAP, POP3 or ManageSieve proxy nodes. Without the cluster it does nothing on a proxy. |
| `max_connections_per_user_per_ip` | The same, per client IP. |
| `enable_affinity` | The shared affinity store. Without the cluster it does nothing. |

`max_connections` and `max_connections_per_ip` are always counted per node.

## Changing the configuration

Sora reads `[cluster]` only at startup. A reload (`systemctl reload sora`, SIGHUP) neither applies nor reports changes to it. Restart the node.

Most changes can be made one node at a time: `peers`, `max_event_queue_size`, the `[cluster.affinity]` keys. Two cannot:

- `secret_key`: nodes with different keys form separate clusters, so change it on all nodes at once.
- `node_id`: renaming changes who leads if the name moves past another node's.

## Startup checklist

- `enabled = true`, `addr` set to this node's private IPv4 address, `secret_key` set.
- The same `secret_key` on every node.
- A unique `node_id` and a unique host name on every node.
- TCP and UDP open on the gossip port between all nodes.
- Clocks synchronised with NTP: the nodes ignore messages more than 5 minutes old.
