This page sets up automatic TLS certificates from Let's Encrypt for Sora's mail ports: first on a single node, then across several nodes in a cluster. It covers the S3 bucket the certificates live in, port 80, the systemd change the local certificate copy needs, getting the first certificate, how to check each part, and how renewal works. [TLS configuration](Config-TLS) lists every key, and the full reference is [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md).

## What you get

- IMAP on 993 (implicit TLS) and 143 (STARTTLS), POP3 on 995, and ManageSieve on 4190 (STARTTLS), all with a certificate for `mail.example.com` from Let's Encrypt.
- The certificate and its key stored in an S3 bucket, with a copy on the node's disk, so the node keeps serving it while S3 is down.
- Renewal about 30 days before expiry, with no restart.
- In the cluster variant: only one node, the leader, talks to Let's Encrypt; every node serves the same certificates.

## Before you start

- Sora running and reachable, as in [Single Server setup](Setup-Single-Server), with its configuration in `/etc/sora/config.toml` and the shipped systemd unit.
- A DNS name for the mail server, here `mail.example.com`, with an A record pointing at the node's public address, here `203.0.113.10`. Check with `dig +short mail.example.com`.
- **Port 80** open from the internet to the node. Let's Encrypt fetches a token from `http://mail.example.com/.well-known/acme-challenge/...` to check that you control the name. Nothing else may listen on port 80 on this host.
- An S3-compatible store and credentials that can check a bucket and get, put and delete objects in it. It can be the same store as `[s3]`, but a separate bucket keeps private keys away from mail.
- Outbound HTTPS from the node to `acme-v02.api.letsencrypt.org` and to the S3 endpoint.
- An email address for the Let's Encrypt account, here `postmaster@example.com`.

Sora always uses Let's Encrypt's production service. It has rate limits, including a limit on failed validations per name per hour, so check DNS and port 80 before you start, and do not restart Sora in a loop while something is wrong.

## Part 1: a single node

### Step 1: create the bucket

Sora does not create the bucket; it must exist before Sora starts. With the AWS CLI:

```sh
aws s3 mb s3://example-sora-certs --region us-east-1
```

Sora signs its S3 requests for region `us-east-1`. On AWS, create the bucket there. Other S3-compatible stores have their own tools; use those.

### Step 2: make the certificate directory writable

Sora keeps a copy of every certificate in `/var/lib/sora/certs`. The shipped systemd unit makes the file system read-only except `/var/spool/sora`, `/var/cache/sora` and `/var/log/sora`, so allow this directory too:

```sh
sudo install -d -o sora -g sora -m 700 /var/lib/sora/certs
sudo systemctl edit sora
```

In the editor, add:

```ini
[Service]
ReadWritePaths=/var/lib/sora
```

Save and close; `systemctl edit` reloads systemd for you. The directory must exist before Sora starts, or systemd refuses to start the service.

Without this step Sora still works, but logs `Cannot create certificate fallback directory - degrading to S3-only` and reads S3 on every handshake for a certificate it does not hold in memory. (Instead of the drop-in you can set `fallback_dir = "/var/cache/sora/certs"`, which is already writable.)

### Step 3: configure Sora

Add the global TLS section to `/etc/sora/config.toml`:

```toml
[tls]
enabled = true
provider = "letsencrypt"

[tls.letsencrypt]
email = "postmaster@example.com"
domains = ["mail.example.com"]
storage_provider = "s3"

[tls.letsencrypt.s3]
bucket = "example-sora-certs"
endpoint = "s3.amazonaws.com"
access_key = "EXAMPLEACCESSKEY"
secret_key = "EXAMPLESECRETKEY"
```

Then make your client-facing listeners use it. They need `tls = true` and **no** `tls_cert_file` or `tls_key_file`: on some listener types a file pair would win over Let's Encrypt.

```toml
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true

[[server]]
type = "imap"
name = "imap"
addr = ":143"
tls = true
tls_use_starttls = true

[[server]]
type = "pop3"
name = "pop3s"
addr = ":995"
tls = true

[[server]]
type = "managesieve"
name = "sieve"
addr = ":4190"
tls = true
tls_use_starttls = true
```

Keep the other keys these blocks already have. Notes:

- List in `domains` every name your clients use. A client that asks for a name not in the list fails the handshake. If some clients use `imap.example.com`, add it (and its DNS record): Sora gets one certificate per name.
- Clients that send no name at all get the certificate for the first entry of `domains`, or for `default_domain` if you set it.
- If your store rejects the server-side encryption header (MinIO without a KMS does), add `server_side_encryption = ""` to `[tls.letsencrypt.s3]`.
- Set both `access_key` and `secret_key`. Without them Sora sends unsigned requests, which a private bucket refuses; it does not read environment variables, the shared AWS config or an instance role.

### Step 4: open port 80

Let's Encrypt connects from the internet, from addresses that change. Allow port 80 from anywhere. With `ufw`:

```sh
sudo ufw allow 80/tcp
```

Sora answers only Let's Encrypt's challenge requests there; any other request is redirected to `https://`.

### Step 5: restart Sora

```sh
sudo systemctl restart sora
```

Changes to `[tls]` need a restart; a reload does not apply them.

### Step 6: get the first certificate

Sora orders a certificate when the first client connects with that name. Do it yourself, so no user waits for it:

```sh
openssl s_client -connect mail.example.com:993 -servername mail.example.com </dev/null
```

The order takes some seconds. This first connection may time out; that is fine, the order goes on. Run the command again after a minute.

## Check that it works

**The log at startup.** Look for these lines:

```sh
journalctl -u sora --since "10 min ago" | grep -E "S3 autocert cache initialized|Fallback cache initialized|Let's Encrypt autocert initialized|HTTP-01 challenge server|Pre-warm: Completed"
```

- `S3 autocert cache initialized` with your bucket: S3 works.
- `Fallback cache initialized` with `/var/lib/sora/certs`: the local copy works.
- `Let's Encrypt autocert initialized` with your domains.
- `Starting HTTP-01 challenge server on :80 for Let's Encrypt`.
- `Pre-warm: Completed` with `found`, `missing` and `total`. Before the first certificate, `missing` equals `total`.

**Port 80 reaches Sora.** From a machine outside your network:

```sh
curl -sI http://mail.example.com/
```

The answer is `HTTP/1.1 302 Found` with `Location: https://mail.example.com/`. Anything else means port 80 does not reach Sora.

**The certificate.** After step 6:

```sh
openssl s_client -connect mail.example.com:993 -servername mail.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

`subject` names `mail.example.com`, `issuer` is Let's Encrypt, and `notAfter` is about 90 days away. Check 995 and the STARTTLS ports too:

```sh
openssl s_client -connect mail.example.com:143 -starttls imap -servername mail.example.com </dev/null
openssl s_client -connect mail.example.com:4190 -starttls sieve -servername mail.example.com </dev/null
```

**The stored copy.**

```sh
sora-admin --config /etc/sora/config.toml tls list --details
```

lists the certificate in S3, whether it is in the local directory, and its expiry. After the next restart, `Pre-warm: Completed` shows `found=1`.

## Part 2: several nodes in a cluster

With several nodes, the nodes must form a cluster ([Cluster setup](Setup-Cluster)). Without it, every node renews every certificate on its own.

How it works:

- Only the **leader**, the node with the smallest `node_id`, orders and renews certificates. The others refuse to talk to Let's Encrypt.
- Every node serves port 80, and any of them can answer the challenge: the leader puts the token in the bucket and the others read it from there. DNS for the name may point at any node, or at a load balancer that forwards port 80 to the nodes.
- Every node reads certificates from the bucket and keeps its own local copy.
- On nodes with a database, a claim in PostgreSQL makes sure only one node orders a new certificate for a name, even if a network split gives each side a leader.

### Steps

1. Form the cluster as in [Cluster setup](Setup-Cluster).
2. Make sure the **leader runs Let's Encrypt**. If some cluster nodes do not use Let's Encrypt (backends with their own certificates, for example), give the Let's Encrypt nodes the smallest `node_id` values. If a node without Let's Encrypt leads, nobody orders or renews.
3. On every Let's Encrypt node, do steps 2 to 5 of Part 1 with the **same** `[tls]`, `[tls.letsencrypt]` and `[tls.letsencrypt.s3]` sections. Keep `sync_interval` at its default (`5m`): it is how the other nodes pick up renewed certificates.
4. Open port 80 from the internet to every node (or to the load balancer, and from it to the nodes).
5. Get the first certificate **from the leader**. A new name is ordered only when a client reaches the leader with it; the other nodes wait 5 seconds for the leader and then fail the handshake. Connect to the leader's own address with the name:

   ```sh
   openssl s_client -connect 203.0.113.11:993 -servername mail.example.com </dev/null
   ```

   where `203.0.113.11` is the leader. Find it with `journalctl -u sora | grep "Cluster leader changed" | tail -n 1`.

### Check the cluster variant

- On the leader, the log shows `TLS: Certificate not in cache - issuance allowed` and `ClusterCache: Cluster leader storing certificate` for the name.
- On the other nodes, a handshake that arrives early logs `TLS: Waiting for the cluster leader to publish a certificate`, then `TLS: Serving certificate published by the cluster leader`.
- Every node serves the same certificate: run the `openssl ... | openssl x509 -noout -serial` command against each node's address with `-servername mail.example.com` and compare the serial numbers.

## Renewal

You do not need to do anything, but it helps to know how it works:

- A node renews a certificate it has served, starting about 30 days before expiry (with a random delay of up to an hour). `renew_before` changes this; values above 30 days count as 30 days.
- The new certificate is used from the next connection. Open connections keep the old one. No restart.
- A failed renewal is retried every 30 to 60 minutes while the old certificate stays valid.
- In a cluster, the leader renews and writes to the bucket. The other nodes' own renewal attempts are refused; within `sync_interval` they copy the new certificate from the bucket to their local directory, and switch to it at their next attempt.

One catch: a node only runs a renewal timer for a name it has served since it started. If the leader never receives connections for a name (because DNS or a load balancer sends that name's clients to other nodes), it never renews it. After restarting the leader, connect to it once for each such name with the `openssl s_client` command above, or let some traffic for every name reach it.

Watch the expiry dates with `sora-admin tls list --details`, or with an external check on port 993.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Sora exits with `HTTP-01 challenge server failed: ... address already in use` | Another program listens on port 80. | Stop it, or move it. Sora needs port 80 itself. |
| Sora exits with `failed to verify S3 bucket access` | The bucket is missing, the endpoint is wrong, or the credentials cannot reach it. | Create the bucket; check `endpoint` and keys. |
| Sora exits with `only storage_provider='s3' is currently supported` | `storage_provider` is missing. | Add `storage_provider = "s3"`. |
| Sora exits with `unknown TLS provider` | `provider` is missing or misspelt. | `provider = "letsencrypt"`. |
| systemd fails to start Sora after step 2 | `/var/lib/sora` does not exist. | Create it as in step 2. |
| Log: `Cannot create certificate fallback directory - degrading to S3-only` | The directory is not writable under the systemd unit. | Step 2. |
| Log: `S3-Cache: Failed to upload certificate to S3` | The store rejects writes, often the encryption header. | `server_side_encryption = ""` for stores without encryption support. |
| `curl -sI http://mail.example.com/` gets no answer or another server's | Port 80 is blocked, or DNS points elsewhere. | Fix the firewall or DNS; Let's Encrypt cannot validate until it works. |
| Handshake fails; log `TLS: Rejected certificate request for unconfigured domain` | The client asked for a name not in `domains`. | Add the name to `domains` and DNS, restart. |
| Log: `TLS: Failed to get certificate` with a Let's Encrypt error | Validation failed (DNS, port 80) or a rate limit. | Read the error; fix DNS or port 80; wait out rate limits. |
| Log: `TLS: Domain marked as rate-limited` | Let's Encrypt refused with a rate limit. The node orders nothing for that name until the time Let's Encrypt gave. | Wait, and fix what made the orders fail. |
| In a cluster, the certificate works on one node and fails on the others | The leader holds it only locally: its S3 write failed, and Sora retries it only once, 30 seconds later. | Fix the S3 write (see above). Then copy the leader's files from `/var/lib/sora/certs` into the bucket under their S3 names (`autocert/cert-` plus the SHA-256 of the file name, see [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md#storage-in-s3)), or wait for the leader's next renewal. |
| In a cluster, handshakes for a new name fail on every node | Nobody has connected to the leader with that name yet, or the leader does not run Let's Encrypt. | Part 2, steps 2 and 5. |
| Non-leader nodes still serve an old certificate after the leader renewed | `sync_interval = "0"`. | Remove it; the default is `5m`. |
| A client still uses a certificate you put in `tls_cert_file` | On `lmtp`, `managesieve` and the proxies, per-listener files win over Let's Encrypt. | Remove `tls_cert_file` and `tls_key_file` from those blocks. |

## Related pages

- [TLS configuration](Config-TLS): every TLS key, implicit TLS and STARTTLS, `tls_verify`.
- [Cluster setup](Setup-Cluster): forming the cluster.
- [Clustering](Clustering): leader election and what the cluster shares.
- [TLS.md](https://github.com/migadu/sora/blob/main/docs/TLS.md): the full reference, including the S3 object layout.
