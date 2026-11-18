This page joins three Sora proxy nodes into one gossip cluster, so that per-user connection limits count a user's connections on all of them, a kick closes a user's sessions on all of them, and every node sends a user to the same backend. It starts from proxies that already work, adds the `[cluster]` section and the proxy keys that use it, opens the firewall, and shows how to check each part. [Clustering](Clustering) explains what the cluster shares, [Cluster configuration](Config-Cluster) lists every key, and the full reference is [CLUSTER.md](https://github.com/migadu/sora/blob/main/docs/CLUSTER.md).

## What you get

- Three proxy nodes in one cluster:

  | Node | Host name | Private address |
  |---|---|---|
  | `node-01` | `proxy1.example.com` | `10.0.0.11` |
  | `node-02` | `proxy2.example.com` | `10.0.0.12` |
  | `node-03` | `proxy3.example.com` | `10.0.0.13` |

- A user may hold at most 20 IMAP connections in total, and 8 from one IP address, whichever proxy nodes they connect through. The same for POP3 and ManageSieve with the numbers you choose.
- `sora-admin connections kick --user ...` closes the user's proxy sessions on all three nodes.
- A client address that guesses passwords is slowed down and blocked on all three nodes, not only on the one it tried, and `max_connections_per_ip` counts its connections on all of them.
- A user is sent to the same backend whichever proxy node they reach, and the assignment survives a proxy restart.
- `node-01` is the leader. That only matters for Let's Encrypt, covered in [Let's Encrypt setup](Setup-Lets-Encrypt).

The backends do not join the cluster. They gain nothing from it unless they use Let's Encrypt.

## Before you start

- Three working proxy nodes, set up as in [Proxy and Backends setup](Setup-Proxy-and-Backends), running the same Sora version, with the config in `/etc/sora/config.toml` and the shipped systemd unit.
- A private network between the nodes.
- NTP running on every node. Nodes ignore cluster messages more than 5 minutes old by their own clock.
- For the checks below: an `http_admin_api` listener on each node (here on `127.0.0.1:8080`) and `[admin_cli]` set up for `sora-admin`. See [HTTP APIs configuration](Config-HTTP-APIs).
- A test account, here `alice@example.com`.

## Step 1: generate the cluster key

Run this once, on any machine:

```sh
openssl rand -base64 32
```

It prints 44 characters ending in `=`. Use the same value on all three nodes. Keep it secret: anyone with the key and access to the gossip port can join the cluster and close users' sessions.

## Step 2: add `[cluster]` to each node

On `node-01`, add to `/etc/sora/config.toml`:

```toml
[cluster]
enabled = true
node_id = "node-01"
addr = "10.0.0.11:7946"
peers = ["10.0.0.12:7946", "10.0.0.13:7946"]
secret_key = "PASTE-THE-KEY-FROM-STEP-1"

[cluster.affinity]
enabled = true
ttl = "24h"
cleanup_interval = "1h"
cache_path = "/var/cache/sora/affinity.db"
```

On `node-02`:

```toml
[cluster]
enabled = true
node_id = "node-02"
addr = "10.0.0.12:7946"
peers = ["10.0.0.11:7946", "10.0.0.13:7946"]
secret_key = "PASTE-THE-KEY-FROM-STEP-1"

[cluster.affinity]
enabled = true
ttl = "24h"
cleanup_interval = "1h"
cache_path = "/var/cache/sora/affinity.db"
```

On `node-03`:

```toml
[cluster]
enabled = true
node_id = "node-03"
addr = "10.0.0.13:7946"
peers = ["10.0.0.11:7946", "10.0.0.12:7946"]
secret_key = "PASTE-THE-KEY-FROM-STEP-1"

[cluster.affinity]
enabled = true
ttl = "24h"
cleanup_interval = "1h"
cache_path = "/var/cache/sora/affinity.db"
```

Why it looks like this:

- `addr` is each node's own private IP address. Sora both listens on it and tells the others to use it, so `0.0.0.0` or a host name does not work.
- `peers` lists the other two nodes. (An entry for the node's own address would be dropped, so one shared list works too.)
- `node_id` decides the leader: the smallest name leads. The zero-padded numbers keep `node-10` from sorting before `node-2` later.
- `[cluster.affinity] enabled = true` runs the shared affinity store; `cache_path` keeps its entries on disk across restarts. `/var/cache/sora` is writable under the shipped systemd unit.

## Step 3: create the cache directory

On each node, make sure the directory exists and belongs to the `sora` user:

```sh
sudo install -d -o sora -g sora -m 750 /var/cache/sora
```

Sora creates the SQLite file itself, but not the directory. If it cannot open the file it runs without it and logs `Failed to initialize affinity cache - continuing without persistence`.

## Step 4: use the cluster in the proxy blocks

The cluster only shares what the proxy listeners ask for. In each proxy `[[server]]` block, on every node, add the limits and affinity. For the IMAP proxy:

```toml
[[server]]
type = "imap_proxy"
name = "imap-proxy"
# ... the keys you already have: addr, remote_addrs or pools, TLS, master SASL ...
max_connections_per_user = 20          # this user's IMAP connections on all proxy nodes
max_connections_per_user_per_ip = 8    # the same, from one client IP
enable_affinity = true                 # send the user back to the same backend
```

Do the same in the `pop3_proxy` and `managesieve_proxy` blocks, with numbers that suit those protocols (for example 5 and 3). Use the same `name` for the same listener on every node; it makes the logs and metrics easy to compare.

The LMTP proxy also honours `enable_affinity`, but never enforces per-user limits. Every key of these blocks is on [Proxies and Pools configuration](Config-Proxies-and-Pools).

Two things are shared without any extra key once the cluster is on: `max_connections_per_ip`, if the block sets it, counts a client address over all three nodes, and `auth_rate_limit`, if enabled, shares IP blocks and failure counts as `[cluster.rate_limit_sync]` says (on by default; see [Cluster configuration](Config-Cluster#clusterrate_limit_sync)).

Before restarting, check each node's file:

```sh
sora-admin config validate --config /etc/sora/config.toml
```

## Step 5: open the gossip port

The nodes talk on port 7946 over **both TCP and UDP**. Allow it between the three nodes and from nowhere else. With `ufw`, on `node-01`:

```sh
sudo ufw allow from 10.0.0.12 to any port 7946 proto tcp
sudo ufw allow from 10.0.0.12 to any port 7946 proto udp
sudo ufw allow from 10.0.0.13 to any port 7946 proto tcp
sudo ufw allow from 10.0.0.13 to any port 7946 proto udp
```

and the matching rules on the other two nodes. With another firewall, write the same four rules.

## Step 6: restart the nodes

Sora reads `[cluster]` only at startup; a reload is not enough. Restart one node at a time:

```sh
sudo systemctl restart sora
```

The first node starts alone and logs `Failed to join cluster peers (will retry in background)`. That is expected: it retries every 10 seconds and finds the others as they come up.

## Check that it works

### The nodes see each other

On each node:

```sh
journalctl -u sora --since "10 min ago" | grep -E "Cluster manager initialized|Join returned|Cluster leader changed|Rejoined configured peers|Failed to join"
```

You should see:

- `Cluster manager initialized` with this node's `node_id`.
- On the nodes that started after the first one, `Join returned - contacted peers` with the number of `members` found. On the first node, `Failed to join cluster peers`; it was alone when it started, and the others joined it later.
- A last `Cluster leader changed` line with `new=node-01` on **every** node. This is the line that proves the cluster formed: a node that has not joined names itself.

If one node still names itself as leader, it has not joined; see the problems below.

### Connection counts are shared

Sign in as `alice@example.com` with a mail client through `node-01`, and with a second client through `node-02`. Then, on `node-01`:

```sh
curl -s -H "Authorization: Bearer $API_KEY" http://127.0.0.1:8080/admin/connections
```

Alice's entry shows `"local_count": 1` (her connection on this node) and `"total_count": 2` (both nodes). Without the cluster, `total_count` would stay 1.

### Kicks reach every node

```sh
sora-admin --config /etc/sora/config.toml connections kick --user alice@example.com --confirm
```

Both mail clients lose their connection within seconds. The log on `node-01` shows `Gossip tracker: Account event delivered to members` with `delivered=2 failed=0`, and the other nodes log `Gossip tracker: Received kick`.

### Affinity is shared

After Alice's IMAP login through `node-01`, ask `node-02` where she goes:

```sh
curl -s -H "Authorization: Bearer $API_KEY" \
  "http://127.0.0.1:8080/admin/affinity?user=alice@example.com&protocol=imap"
```

It answers with her `backend`, the same one `node-01` chose. `GET /admin/affinity/stats` shows how many entries each node holds.

### Metrics

On each node's metrics endpoint, `sora_connection_tracker_users{protocol="imap_proxy"}` should be the same on all three nodes after a few seconds, and `sora_connection_tracker_broadcast_queue_size` should stay near zero. See [Monitoring](Monitoring).

## Running the cluster

**Restarts and upgrades.** Restart nodes one at a time. A restarted node rejoins through `peers`, gets the connection counts at the next 30-second state swap, and reloads affinity from `cache_path`. When `node-01` restarts, `node-02` leads until it is back.

**Adding a node.** Give it a new `node_id` (`node-04`), its own `addr` and host name, the same `secret_key`, and the other nodes as `peers`. Open the firewall both ways. It joins as it starts. Add it to the other nodes' `peers` at their next restart, so they can find it if they restart while it is the only one up.

**Removing a node.** Stop it. The others notice at once (it announces that it leaves) and drop its connection counts within 5 minutes. Take it out of the other nodes' `peers`, or they keep trying to re-join it.

**Changing the key.** Nodes with different keys cannot talk. Change `secret_key` on all nodes and restart them together.

**After a network outage.** When the network returns, the nodes re-join the peers in their lists and agree on one leader again.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Sora exits at startup with `cluster addr '...' must be a specific IP address reachable from other nodes` | `addr` is missing, `0.0.0.0`, `::`, `localhost` or a host name. | Set `addr` to the node's private IP address. |
| Sora exits with `failed to create memberlist` | `addr` is an address this host does not have, or the port is in use. | Use the node's own IP address; check `ss -lntup \| grep 7946`. |
| Sora exits with `cluster secret_key is required when cluster mode is enabled` | No `secret_key`. | Add the key from step 1. |
| Sora exits with `cluster secret_key must be 32 bytes` | The key was shortened or is not from `openssl rand -base64 32`. | Generate a new key, use it everywhere. |
| `Failed to join cluster peers`, then `Cluster: Configured peers are not members and could not be joined - retrying` | The peer is down, the firewall blocks TCP, or the keys differ. | Check the peer runs; `nc -zv 10.0.0.12 7946`; compare `secret_key` on both nodes. |
| The nodes agree on the leader, but affinity is not shared and connection counts take up to half a minute to change on the other nodes | UDP 7946 is blocked. Joins, kicks and the 30-second state swap use TCP and still work; gossip uses UDP. | Open UDP 7946 both ways. |
| `Cluster: Configured peers are not members and could not be joined - retrying`, although all nodes are up | A peer in the list is gone for good. | Fix `peers`, restart the node. |
| `Cluster: Configured peers answer on an address no member advertises` | A peer is listed by an address other than its own `addr` (a NAT or public address, for example). | List each peer by its `addr`. |
| `total_count` never goes above `local_count` | The cluster has not formed, or the two sessions use different protocols. | Check the leader lines. |
| `max_connections_per_user` does nothing on a proxy | The cluster is off on that node. | Enable `[cluster]`; even a single proxy node needs it for this limit. |
| A kick returns `503 Connection tracking not available (requires cluster mode)` | The node whose admin API you called runs no tracked listeners. | Call the admin API on a proxy node. |
| Kicks or counts from one node are ignored by the others | Its clock is more than 5 minutes behind. | Fix NTP. |
| `Failed to initialize affinity cache - continuing without persistence` | The directory of `cache_path` is missing or not writable. | Step 3. |

## Next steps

- [Let's Encrypt setup](Setup-Lets-Encrypt): certificates shared across these nodes.
- [Proxy and Routing](Proxy-and-Routing): how affinity, consistent hashing and pools pick a backend.
- [Monitoring](Monitoring): alerts for the cluster metrics.
