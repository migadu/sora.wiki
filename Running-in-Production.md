This page is for operators who run Sora for real users. It covers the service files, where the logs go and how to rotate them, what a reload and a restart do, the files Sora keeps on local disk, upgrades, backups, the network connections to allow, and a checklist to go through before you go live. It assumes Sora is already configured, for example as in [Single Server setup](Setup-Single-Server). The full reference, with every message and timing, is [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md).

## The two programs

- `sora` is the server. One process runs every listener in its config file: IMAP, POP3, LMTP, ManageSieve, the proxies, the HTTP APIs and the metrics endpoint. It takes three flags: `--config PATH` (default `config.toml` in the working directory), `--version` and `--help`.
- `sora-admin` is the tool for operators. It reads the same config file and works on the database directly, or through the admin API for some commands ([Admin Tool](Admin-Tool)).

Build both with `make build` (or `make build-linux-musl` for static Linux binaries, `make build-freebsd` for FreeBSD) and install them into `/usr/local/bin`. Check what is installed with `sora --version`. The running process logs the same version at startup, in the line `SORA application starting`.

`sora` stays in the foreground. It does not fork, write a pid file or tell systemd when it is ready. Let a service manager run it.

## The systemd unit

The repository ships `dist/sora.service`. Install it with:

```sh
sudo install -m 0644 dist/sora.service /etc/systemd/system/sora.service
sudo systemctl daemon-reload
sudo systemctl enable --now sora
```

What it does, and what you may need to change:

- **Runs `/usr/local/bin/sora --config /etc/sora/config.toml` as user and group `sora`.** Create that user. The config file holds passwords, so make it `root:sora`, mode `0640`. Certificate and key files must be readable by the `sora` group too.
- **Depends on `postgresql.service`** (`After=` and `Requires=`). That is right when PostgreSQL runs on the same host. If it does not, remove `postgresql.service` from both lines in your copy of the unit, or systemd refuses to start Sora. A drop-in cannot remove a dependency.
- **Makes the file system read-only** (`ProtectSystem=strict`), except `/var/spool/sora`, `/var/cache/sora` and `/var/log/sora` (`ReadWritePaths=`). All three must exist, or the unit fails with status `226/NAMESPACE`. Every path Sora writes must be inside them; see [Files on local disk](#files-on-local-disk).
- **Gives Sora a private `/tmp`** (`PrivateTmp=true`), which systemd empties every time the service stops. Several of Sora's default paths are under `/tmp/sora`. Set them explicitly, or a restart loses mail that was not in S3 yet.
- **Lets the `sora` user bind ports below 1024** (`AmbientCapabilities=CAP_NET_BIND_SERVICE`), such as 143, 993 and 995.
- **Raises the open file limit** to 65536. Each client connection is a file descriptor.
- **Restarts on failure** after 5 seconds. A database that comes up late is retried. A config error repeats until you fix it, so watch the journal after a change.
- **Stops with SIGTERM** and gives Sora 30 seconds before SIGKILL (`TimeoutStopSec=30`). Sora needs less; see [Stopping and restarting](#stopping-and-restarting).
- **Reloads with SIGHUP** (`ExecReload`): `systemctl reload sora`.

To add something without editing the unit, use a drop-in: `sudo systemctl edit sora`. For example, with Let's Encrypt, Sora keeps a local copy of its certificates in `/var/lib/sora/certs` by default, which the unit does not let it write. Either set `[tls.letsencrypt] fallback_dir` to a directory under `/var/cache/sora`, or allow the directory:

```ini
[Service]
ReadWritePaths=/var/lib/sora
```

## FreeBSD

`dist/sora.rc` is an rc.d script. It reads `sora_enable`, `sora_user` and `sora_group` (both `sora`), `sora_config` (default `/usr/local/etc/sora/config.toml`), `sora_logdir` (`/var/log/sora`) and `sora_spooldir` (`/var/spool/sora`), creates the two directories, and sends SIGHUP on `service sora reload`.

The script starts `/usr/local/bin/sora` directly and expects a pid file at `/var/run/sora.pid`. Sora neither detaches from the terminal nor writes a pid file, so run it under `daemon(8)`, which does both. Set `[logging] output` to a file in `sora_logdir`, since there is no journal to catch standard error.

## Starting, reloading, stopping

### Starting

On start, Sora reads and checks the config, opens its log, connects to PostgreSQL, applies any pending database migrations, sets up S3, the cache and its background workers, and only then opens its listeners. Each listener logs a line when it is ready, such as `IMAP server listening with TLS name=imaps addr=:993`.

If Sora does not start, the reason is usually in a line starting with `[ERROR]`. Errors in the config file itself are written to standard error (the journal). Later errors go to the `[logging]` output, so with logging to a file, look in that file. Typical causes and fixes are listed in [OPERATIONS.md, Startup](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#messages-that-stop-startup).

To check a changed config before you restart:

```sh
sudo sora-admin --config /etc/sora/config.toml config validate
```

It connects to nothing. It runs most, but not all, of the checks Sora runs at startup.

### Reloading

`systemctl reload sora` sends SIGHUP. Sora then:

1. reopens its log file, if it logs to a file;
2. reads the config file again;
3. applies the few settings that can change at runtime, and logs the ones that need a restart.

Settings that apply on reload are all in `[[server]]` blocks: mostly timeouts, session memory limits and master SASL credentials, plus `max_message_size` for LMTP, the API keys and allowed hosts of the admin API, and the JWT secret of the user API. They reach new connections and logins; open sessions keep their old settings. A server logs what it applied, for example `IMAP config reloaded name=imaps updated=[command_timeout]`.

Everything else needs a restart: the listeners themselves (a new `[[server]]` block is not started, a removed one keeps running), TLS certificates, the database, S3, the cluster, pools, logging, the cache and the uploader. For many of these Sora logs `... requires restart to take effect`; for some it says nothing. The complete lists are in [OPERATIONS.md, SIGHUP](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#sighup) and [Configuration Overview](Configuration-Overview).

Do not send a reload while Sora is still starting (for example during a long migration). Until its listeners are up, SIGHUP ends the process.

### Stopping and restarting

`systemctl stop sora` (or Ctrl-C when running by hand) starts a graceful shutdown:

1. Every listener stops accepting connections. IMAP clients get `* BYE Server shutting down, please reconnect`, POP3 clients `-ERR Server shutting down, please reconnect`, ManageSieve clients a `BYE (TRYLATER)`.
2. Sora waits up to 10 seconds for all listeners to close, then 3 more seconds for connections to finish.
3. The background workers stop and the database connections close. Uploads that were in progress stay queued.
4. Sora exits with status 0.

That takes between 3 and about 15 seconds, plus up to 5 seconds to leave a cluster. A second SIGTERM does not make it faster. Under systemd, SIGKILL follows after 30 seconds.

What a restart loses and keeps:

- **Lost:** every open session (clients reconnect); `DELE` commands of POP3 sessions that had not sent `QUIT`; LMTP transactions without a final answer (the MTA retries them); in-memory caches and rate-limit counters.
- **Kept:** everything in PostgreSQL and S3; the upload spool, which the node uploads after it starts; the relay queue; the cache files.

On a node behind proxies, drain it first with backend maintenance so that no session is cut ([Proxy and Routing](Proxy-and-Routing)):

```sh
sudo sora-admin --config /etc/sora/config.toml backends maintenance on \
  --host backend2.example.com --reason "restart" --wait
# restart, then:
sudo sora-admin --config /etc/sora/config.toml backends maintenance off --host backend2.example.com
```

## Logs

Logging is set in `[logging]` ([Logging and Metrics configuration](Config-Logging-and-Metrics)):

```toml
[logging]
output = "stderr"   # or "stdout", "syslog", or a file path
format = "console"  # or "json"
level = "info"      # "debug", "info", "warn", "error"
```

All three need a restart to change.

- **stderr (the default).** Under systemd, read it with `journalctl -u sora`, `journalctl -u sora -f` to follow, or `journalctl -u sora --since "1 hour ago"`. journald rotates it.
- **A file**, such as `/var/log/sora/sora.log`. The directory must exist; Sora creates the file. If it cannot open the file, it logs to stderr instead and says so.
- **syslog.** Sora sends to the local syslog daemon with facility `daemon` and tag `sora`. There is no setting for a remote server: let your syslog daemon forward.

`console` lines look like `time=... level=INFO msg="..." key=value`. `json` gives one JSON object per line, for log collectors.

Even when Sora logs to a file, a few things only ever go to standard error, and so to the journal: warnings about the config file at startup (unknown or duplicate keys), errors before logging is set up, and the stack trace of a crash. When Sora does not start, look at both.

### Rotating a log file

Sora reopens its log file on SIGHUP. Rotate with logrotate and reload Sora afterwards:

```
/var/log/sora/sora.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 sora sora
    postrotate
        systemctl reload sora.service
    endscript
}
```

Keep in mind that the reload also re-reads the config file. A change you saved but did not mean to apply yet is applied at the next rotation (for the settings that apply on reload).

On FreeBSD, newsyslog can do the same; it needs the pid file to send the signal.

## Node names

Every node has two names, and it helps to know both.

- **The mail hostname** is the host's own name. Sora uses it in protocol greetings, in the `Received:` header of every delivered message and in the `Message-ID` of vacation replies. No setting changes it. Give the host a fully qualified name such as `mail.example.com`; Sora warns at startup (`Mail hostname is not fully qualified`) when it has no dot.
- **The instance ID** names the node's upload spool in the database. Mail that a node accepted waits on its own disk until it is in S3, and only that node can upload it. The ID is `[uploader] instance_id`, or the hostname when that is not set. Sora logs it at startup as `Resolved instance ID`.

If the instance ID changes, the uploads queued under the old one are stranded and eventually deleted with their messages. That happens when you rename the host with `instance_id` unset, and when a container gets a new hostname on every start. So:

- In containers, set `[uploader] instance_id` to a fixed, unique name and keep the spool on a persistent volume.
- Before renaming a host or changing the ID, stop mail reaching the node, wait until `sora-admin uploader status` shows no pending uploads for it, and only then restart under the new name.
- Two Sora processes on one host need different instance IDs and different spool and cache paths.

## Files on local disk

| What | Setting | Default | Lose it? |
|---|---|---|---|
| Upload spool: accepted mail not yet in S3 | `[uploader] path` | `/tmp/sora/uploads` | **No.** It is the only copy until the upload is done. |
| Cache of message bodies | `[local_cache] path` | `/tmp/sora/cache` | Yes, Sora fetches from S3 again. |
| Auth cache (proxies) | `[auth_cache] path` | `/tmp/sora/auth_cache.db` | Yes. It holds password hashes: keep it private. |
| Affinity cache (cluster) | `[cluster.affinity] cache_path` | off | Yes. |
| Relay queue: outgoing redirects and vacation replies | `[relay.queue] path` | `/var/spool/sora/relay` | Its `pending/` messages would not be sent. |
| Let's Encrypt local copy | `[tls.letsencrypt] fallback_dir` | `/var/lib/sora/certs` | Yes, it mirrors S3. |
| Log file | `[logging] output` | none | Your choice. |

With the systemd unit, a working layout is:

```toml
[uploader]
path = "/var/spool/sora/uploads"

[local_cache]
path = "/var/cache/sora/cache"

[auth_cache]          # only if you enable it
path = "/var/cache/sora/auth_cache.db"
```

Keep the spool on a durable disk, not on `tmpfs`, and on the same filesystem as the cache (Sora then moves uploaded files into the cache with a rename). If the spool disk fills up, LMTP answers `452 4.3.1` and your MTA retries later. [Mail Storage](Mail-Storage) explains the spool, the cache and the uploader.

## Upgrades

In short: back up the database, install the new binaries, restart. The first Sora process to start with the new binary applies the database migrations, and logs `Database: migration complete version=N`. With several nodes, upgrade one first, then the others one at a time, draining each backend with maintenance. [Upgrades and Migrations](Upgrades-and-Migrations) covers the details: migrations that take long, nodes that wait for them, mixed versions and rolling back.

## Backups

Mail lives in three places, and each needs its own backup:

1. **PostgreSQL**: accounts, passwords, mailboxes, flags, Sieve scripts and the search index. Use regular PostgreSQL backups. The search index is the only copy of the indexed text and cannot be rebuilt without fetching every message again.
2. **The S3 bucket**: the message bodies. Use your provider's versioning or replication.
3. **The upload spool** on each backend: mail that is not in S3 yet. A backup helps little here. Keep the disk durable and the upload queue short, and alert when it grows ([Monitoring](Monitoring)).

Also keep:

- the **`[s3] encryption_key`**, if you encrypt bodies. Without it they cannot be read. Store it apart from the bucket.
- the **relay queue** directory, if you rely on redirects and vacation replies;
- the **config file and secrets**: TLS keys, API keys, JWT secrets, the cluster key.

The cache, the auth cache and the affinity cache need no backup.

Sora deletes a body from S3 only after every message that used it has been expunged for longer than `[cleanup] grace_period` (14 days by default). A database backup younger than that therefore points only at bodies that still exist. [OPERATIONS.md, Backups](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#13-backups-and-restores) lists what a restore brings back and what it does not.

## Firewall and outbound connections

Open the client ports you configured (typically 143, 993, 995 and 4190) and 25 for your MTA. With Let's Encrypt, Sora also listens on port 80 for its challenges. In a cluster, the gossip port (7946 by default, TCP and UDP) must be open between the nodes. Keep LMTP, the admin API and the metrics endpoint on loopback or a private network.

Sora connects out to:

| Destination | When |
|---|---|
| PostgreSQL (port 5432 by default) | Backends, API servers, proxies with a database, and `sora-admin` |
| The S3 endpoint (HTTPS) | Backends |
| `acme-v02.api.letsencrypt.org` (HTTPS) and the certificate bucket | With Let's Encrypt |
| The relay: SMTP host or HTTP URL | With `[relay]` |
| The remote lookup URL | Proxies with remote lookup |
| Backends | Proxies |
| Cluster peers | With `[cluster]` |
| The spam-training endpoint | With `[spam_training]` |
| The admin API (`[admin_cli] addr`) | `sora-admin` commands that use it |

The full table, with the config keys, is in [OPERATIONS.md, Network](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#14-network-listeners-and-outbound-connections).

## Production checklist

Configuration:

- `sora-admin --config ... config validate` passes without warnings about unknown keys.
- `[uploader] path` and `[local_cache] path` point at durable directories the service may write, not `/tmp`.
- The database user and name are your own (not exactly `postgres`/`sora_mail_db` on `localhost`), and the password has no `@ : / ? # %`.
- Every client-facing listener has `tls = true`. Passwords then travel only over TLS.
- `auth_rate_limit` is enabled on client-facing listeners ([Authentication and Limits configuration](Config-Authentication-and-Limits)).
- LMTP, the admin API and the metrics endpoint listen on loopback or a private address.
- `[servers] trusted_networks` lists only your own proxies, or is empty ([Security Features](Security-Features)).
- The host has a fully qualified name; in containers, `[uploader] instance_id` is set.
- `[relay]` is set if users may use vacation or redirect.
- If `[s3] encrypt = true`: the encryption key is stored safely, apart from the bucket.

Service:

- The systemd unit's directories exist, and its PostgreSQL dependency matches where the database runs.
- The log goes somewhere that is kept and rotated.
- Certificate renewal is automated, with a restart for certificate files.

Operations:

- PostgreSQL backups run and have been restored once as a test.
- S3 versioning or replication is on.
- Metrics are scraped, with alerts on the upload queue, the database and S3 ([Monitoring](Monitoring)).
- You know how to drain a backend before stopping it, if you run proxies.
- You have read [Upgrades and Migrations](Upgrades-and-Migrations) before the first upgrade.
