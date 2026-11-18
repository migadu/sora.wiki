This page lists every key of the `[cluster]` section and its `[cluster.affinity]` and `[cluster.rate_limit_sync]` subsections, with defaults, the errors that stop startup, and advice on each. It is for operators who configure several Sora nodes. [Clustering](Clustering) explains what the cluster shares and why, [Cluster setup](Setup-Cluster) walks through a deployment, and the full reference is [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md).

## Example

Three nodes, `10.0.0.11` to `10.0.0.13`. This is the first node's configuration:

```toml
[cluster]
enabled = true
node_id = "node-01"                            # unique per node; the smallest leads
addr = "10.0.0.11:7946"                        # this node's private IP address and gossip port
peers = ["10.0.0.12:7946", "10.0.0.13:7946"]   # the other nodes
secret_key = "REPLACE-WITH-OUTPUT-OF-openssl-rand-base64-32"

[cluster.affinity]
enabled = true
ttl = "24h"
cleanup_interval = "1h"
cache_path = "/var/cache/sora/affinity.db"
```

On the other nodes only `node_id`, `addr` and `peers` change. `secret_key` is the same everywhere.

## `[cluster]`

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `false` | Joins this node to a gossip cluster. |
| `addr` | String | None | This node's gossip address: an IP address, optionally with `:port`. Required when `enabled`. |
| `port` | Integer | `7946` | The gossip port, used on TCP and UDP, when `addr` has no port. |
| `node_id` | String | The host name | This node's name in the cluster. Must be unique; the smallest name leads. |
| `peers` | Array of strings | `[]` | Other nodes to contact at startup, as `host` or `host:port`. |
| `secret_key` | String | None | Encrypts and authenticates all gossip. Base64 of exactly 32 bytes, the same on every node. Required when `enabled`. |
| `max_event_queue_size` | Integer | `50000` | Advanced. See below. |

### `enabled`

With `enabled = true`, Sora starts the cluster while it starts up, after the database and S3. If the cluster cannot start, Sora exits; it does not fall back to running alone.

### `addr` and `port`

`addr` is both the address Sora listens on for gossip and the address it tells the other nodes to use. So it must be the node's own private IP address, IPv4 or IPv6, one that the other nodes can reach:

- `0.0.0.0`, `::`, `localhost`, a host name and an empty value stop startup with `cluster addr '<value>' must be a specific IP address reachable from other nodes, ...`. `sora-admin config validate` reports the same. Write the IP address.
- An address the host does not have, or a port already in use, stops startup with `failed to create memberlist: ...`.
- `127.0.0.1` and `::1` work, with a warning, but only when all nodes run on one machine (for testing).

Write the port in `addr` (`"10.0.0.11:7946"`, or `"[2001:db8::11]:7946"` for IPv6) or in `port`, not both. If both are set, the port in `addr` wins and Sora logs a warning. With neither, the port is `7946`. A port outside 0 to 65535, or one that is not a number, stops startup with `cluster port ... is not a valid port (0 to 65535)`.

Open this port between the cluster nodes on both TCP and UDP, and to nothing else.

### `node_id`

- Defaults to the host name. Setting it explicitly is clearer.
- Must be unique in the cluster.
- The leader is the smallest `node_id`, compared as text: `node-10` sorts before `node-2`. Pad numbers (`node-01`). If only some nodes use Let's Encrypt, make sure one of them has the smallest name (see [Leader election](Clustering#leader-election)).
- It is only the node's name in the gossip. It is not the name other mail servers see (that is the host name) and not the upload identity (`[uploader] instance_id`, see [Storage configuration](Config-Storage)). You can rename a node without affecting its queued uploads.

### `peers`

- The addresses of the other nodes, as an IP or host name, with or without a port. Without a port, this node's own gossip port is used.
- Reaching one live member is enough to learn about all the others, but list all of them so a node can start whichever ones are up.
- A host name may resolve to several nodes, such as one DNS name for the whole cluster. The node joins every address except its own.
- A peer that does not answer is not an error. Sora logs `Failed to join cluster peers (will retry in background)`. Every 10 seconds, for as long as it runs, it joins again the peers in the list that are not members, so a node that comes back, or the other side of a healed network split, rejoins without a restart. While a peer stays away it logs `Cluster: Configured peers are not members and could not be joined - retrying` once, and `Cluster: Rejoined configured peers` when it is back.
- List each peer by the address in that node's own `addr`. A peer reached on another address (behind NAT, for example) is never recognised as a member; the node joins it again every 10 seconds and logs `Cluster: Configured peers answer on an address no member advertises`.
- An entry that stands only for the node's own address is dropped, with a warning, so every node can use one shared list.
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

Affinity sends a user back to the backend they used last. The proxies use it when their `[[server]]` block has `enable_affinity = true`. See [Proxy and Routing](Proxy-and-Routing).

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `true` | Runs the cluster-wide affinity store on this node. |
| `ttl` | Duration | `"24h"` | How long an entry lives after it is set. |
| `cleanup_interval` | Duration | `"1h"` | How often expired entries are removed. |
| `cache_path` | String | `""` | A SQLite file (a path or an SQLite `file:` URI) that keeps entries across restarts. Empty means memory only. |

With `enabled = false` there is no store: nothing is shared or saved, and proxies with `enable_affinity` route by consistent hash. Startup warns about those proxies.

Durations take Go units (`"30m"`, `"24h"`) or whole days (`"7d"`). An invalid `ttl` or `cleanup_interval` logs a warning and uses the default. A `cleanup_interval` of `0` also uses `1h`; a negative one stops startup.

About `cache_path`:

- Without it, a restarted node knows no affinities until new ones are gossiped; users may be sent to a different backend once.
- The directory must exist and be writable by the `sora` user. With the shipped systemd unit, only `/var/spool/sora`, `/var/cache/sora`, `/var/lib/sora` and `/var/log/sora` are writable unless you add more with `ReadWritePaths`.
- Sora creates the file with mode `0600`. If it cannot be opened, Sora logs `Failed to initialize affinity cache - continuing without persistence` and runs without it. A corrupt file is deleted and recreated. An in-memory name such as `:memory:` is refused, since it would not survive a restart.

## `[cluster.rate_limit_sync]`

Controls how IMAP, POP3 and ManageSieve proxies with `auth_rate_limit` share their password-guessing protection with the other listeners of the same protocol, on every node. See [Clustering](Clustering#password-guessing-protection).

| Key | Type | Default | What it does |
|---|---|---|---|
| `enabled` | Boolean | `true` | Share the proxies' rate limiters. `false` shares nothing: each listener counts and blocks on its own. |
| `sync_blocks` | Boolean | `true` | Share IP blocks. |
| `sync_failure_counts` | Boolean | `true` | Share failure counts and progressive delays, from `delay_start_threshold` on, and the logins that clear them. |

Each node applies these keys both to what it sends and to what it accepts, so set them the same on every node. Backends, the User API and the User API proxy never share their rate limits.

## Related keys in `[[server]]` blocks

These live in the proxy blocks, are documented on [Proxies and Pools configuration](Config-Proxies-and-Pools), and depend on the cluster:

| Key | Needs the cluster for |
|---|---|
| `max_connections_per_user` | Counting a user's connections on all IMAP, POP3 or ManageSieve proxy nodes. Without the cluster it does nothing on a proxy. |
| `max_connections_per_user_per_ip` | The same, per client IP. |
| `enable_affinity` | The shared affinity store. Without the cluster and `[cluster.affinity] enabled = true` it does nothing. |
| `max_connections_per_ip` | Counting a client address's connections on all IMAP, POP3 or ManageSieve proxy nodes. Without the cluster it counts per listener. |
| `auth_rate_limit` | Sharing blocks and failure counts as `[cluster.rate_limit_sync]` says. Without the cluster each listener limits on its own. |

`max_connections` is always counted per node.

## Changing the configuration

Sora reads `[cluster]` only at startup. A reload (`systemctl reload sora`, SIGHUP) does not apply changes to it; it reports them as changed but requiring a restart to take effect. Restart the node.

Most changes can be made one node at a time: `peers`, `max_event_queue_size`, the `[cluster.affinity]` keys. Three cannot:

- `secret_key`: nodes with different keys form separate clusters, so change it on all nodes at once.
- `node_id`: renaming changes who leads if the name moves past another node's.
- The `[cluster.rate_limit_sync]` keys: a node applies them to what it sends and to what it accepts, so nodes with different values share unevenly until all agree.

## Startup checklist

- `enabled = true`, `addr` set to this node's private IP address, `secret_key` set. `sora-admin config validate --config /etc/sora/config.toml` checks these before you restart.
- The same `secret_key` on every node.
- A unique `node_id` on every node.
- TCP and UDP open on the gossip port between all nodes.
- Clocks synchronised with NTP: the nodes ignore messages more than 5 minutes old.
