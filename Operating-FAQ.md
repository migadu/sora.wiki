Short answers to the questions operators ask most while running Sora. Each answer links to the page with the details. For the complete runbook, see [Running in Production](Running-in-Production) and the reference [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md).

## Planning

### Do I need a cluster for one server?

No. The cluster is off by default, and one node needs nothing it provides. The cluster shares per-user connection counts, disconnect requests and user-to-backend affinity between several proxy nodes, and picks the one node that orders Let's Encrypt certificates. See [Clustering](Clustering).

### Do I need PostgreSQL and S3 even for a small server?

Yes. A node that serves IMAP, POP3 or LMTP always keeps metadata in PostgreSQL and message bodies in S3, and refuses to start without both. For S3 you can use any compatible service, including one you host yourself. See [Architecture Overview](Architecture-Overview) and [Mail Storage](Mail-Storage).

### Can a node run without a database?

A node that runs only proxies can, when its proxies check logins through a remote lookup API. Backends, the admin API and the user API always need PostgreSQL. Without a database a proxy cannot honor backend maintenance. See [Proxy and Routing](Proxy-and-Routing).

### Which ports must be open, and what does Sora connect to?

Inbound: the `addr` of each `[[server]]` block you expose, typically 143, 993, 995 and 4190; port 80 with Let's Encrypt; and the gossip port (7946) between cluster nodes. Outbound: PostgreSQL, the S3 endpoint, and, depending on your config, the relay, the remote lookup API, Let's Encrypt, cluster peers and the spam-training endpoint. See [Running in Production](Running-in-Production#firewall-and-outbound-connections).

### Does Sora need to run as root?

No. The shipped systemd unit runs it as the `sora` user and grants only the right to bind ports below 1024. See [Running in Production](Running-in-Production#the-systemd-unit).

## Configuration

### How do I reload the config?

Run `systemctl reload sora`, which sends SIGHUP. Sora reopens its log file, reads the config again and applies the settings that can change at runtime, mostly timeouts, memory limits, master SASL credentials and API keys inside `[[server]]` blocks. They apply to new connections; open sessions keep their old settings. See [Running in Production](Running-in-Production#reloading).

### I reloaded, but my change did not take effect. Why?

Most settings need a restart: listeners, TLS certificate files, the database, S3, logging, the cache, the uploader, pools, the cluster and the metrics server. After the reload Sora logs `Config reload: global settings changed but require restart to take effect` or `Config reload: server settings changed but require restart to take effect`, with the changed keys in `fields`. A new `[[server]]` block is not started by a reload either. See [Running in Production](Running-in-Production#reloading) and [OPERATIONS.md, SIGHUP](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#sighup) for the full list.

### How do I check a config file before I restart?

Run `sora-admin --config /etc/sora/config.toml config validate`. It runs the same checks on the file that Sora runs at startup, reports every problem it finds and prints the warnings that follow from the file, without connecting to anything. Warnings that depend on the host are only logged at startup, so watch the log after the restart too. See [Configuration Overview](Configuration-Overview).

### How do I change the log level?

Set `[logging] level` to `debug`, `info`, `warn` or `error`, then restart. A reload only lists `logging.level` among the settings that need a restart. To trace one listener's protocol exchange instead, set `debug = true` in its `[[server]]` block and restart. See [Logging and Metrics configuration](Config-Logging-and-Metrics).

## Logs

### Where are the logs?

By default Sora logs to standard error, which systemd puts in the journal: `journalctl -u sora -f`. With `[logging] output` set to a file path, they are in that file; with `syslog`, in your local syslog under the tag `sora`. See [Running in Production](Running-in-Production#logs).

### Sora does not start and I cannot find an error. Where is it?

Look in two places. A config file that cannot be read or parsed, and crashes, always go to standard error (the journal under systemd); the config error is a line starting with `[ERROR]`. Every other error that stops startup, a problem the checks find in the config file among them, is an ERROR record of the `[logging]` output, so with logging to a file it is only in that file. See [OPERATIONS.md, Startup](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#messages-that-stop-startup).

### How do I rotate the log file?

Move the file aside and send SIGHUP; Sora opens a new file under the old name. With logrotate, use `systemctl reload sora.service` in `postrotate`. The reload also re-reads the config. With the journal, nothing is needed. See [Running in Production](Running-in-Production#rotating-a-log-file).

### Can Sora send logs to a remote syslog server or in JSON?

JSON yes: set `[logging] format = "json"`. Remote syslog no: with `output = "syslog"` Sora writes to the local syslog daemon (facility `daemon`, tag `sora`), and that daemon can forward. See [Logging and Metrics configuration](Config-Logging-and-Metrics).

## Sessions

### How do I see who is connected?

Run `sora-admin --config /etc/sora/config.toml connections list`, optionally with `--user` or `--protocol`. It asks the admin API named in `[admin_cli]`, which needs an `http_admin_api` server. The answer lists the users with sessions on the node that runs that admin API, so behind proxies point it at a proxy node. The metrics endpoint has the connection counts too ([Monitoring](Monitoring)). See [Admin Tool](Admin-Tool).

### How do I disconnect a user?

Run `sora-admin --config ... connections kick --user user@example.com`, optionally with `--protocol IMAP` (or `POP3`, `ManageSieve`). On a single node it closes that user's sessions there; in a cluster the request reaches every proxy node. See [Admin Tool](Admin-Tool).

### What happens to connected clients when I restart Sora?

IMAP clients, including those in IDLE, get `* BYE Server shutting down, please reconnect` and reconnect on their own. POP3 sessions that had not sent `QUIT` lose the deletions they asked for. LMTP deliveries in progress are retried by the MTA. See [Running in Production](Running-in-Production#stopping-and-restarting).

### How long does a shutdown take?

Usually 3 to 15 seconds: up to 10 seconds for the listeners to close, a fixed 3 seconds for connections, then the workers stop. A cluster node takes up to 5 seconds more to leave the cluster. A second SIGTERM does not make it faster. systemd sends SIGKILL after 30 seconds. See [OPERATIONS.md, Signals](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#sigint-and-sigterm).

## Accounts and mail

### How do I add an account or change a password?

Use `sora-admin accounts create --email ... --password ...` and `sora-admin accounts update --email ... --password ...`, both with `--config`. They write to the database, so no restart is needed. Aliases are managed with `sora-admin credentials`. See [Admin Tool](Admin-Tool).

### A user deleted messages by mistake. Can I get them back?

Often, yes. Expunged messages stay in the database and in S3 for at least `[cleanup] grace_period` (14 days by default) before the cleaner removes them. `sora-admin messages list-deleted --email ...` shows them and `sora-admin messages restore` puts them back. See [Mail Storage](Mail-Storage).

### What does LMTP answer for an unknown recipient?

A backend answers `550 5.1.1 No such user here`, a permanent failure, so the MTA bounces the message. If the database cannot be reached, it answers `451 4.4.3`, a temporary failure, and the MTA retries. It is better to reject unknown recipients in the MTA before it accepts the message; see [Postfix Delivery setup](Setup-Postfix-Delivery).

### Vacation replies and redirects are never sent. Why?

Sora sends them through an outbound relay, and without a `[relay]` section it has none. Set `[relay]` to an SMTP server (for example your local Postfix) or an HTTP endpoint. `sora-admin relay stats` shows the queue. See [Relay and Spam Training](Relay-and-Spam-Training).

## Storage

### What happens if S3 is down?

Delivery keeps working: Sora writes each new message to its local spool and records it in PostgreSQL, and the uploader copies it to S3 once S3 is back. Users can read new mail from the spool and older mail that is in the local cache. Other messages cannot be fetched until S3 returns; IMAP answers `NO [UNAVAILABLE]` so clients retry. See [Mail Storage](Mail-Storage).

### What happens if PostgreSQL is down?

Users cannot log in, and LMTP answers `451 4.4.3`, so the MTA keeps the mail and retries. A node that is already running reconnects when the database comes back. A node that is starting does not start until the database is reachable; under systemd it retries every 5 seconds. See [Database](Database).

### What is the upload queue, and how do I check it?

Mail a backend accepted is first a file in its spool (`[uploader] path`) and a row in PostgreSQL. The uploader copies it to S3 in the background, usually within seconds. `sora-admin --config ... uploader status` shows the pending uploads per node and the oldest one. A queue that keeps growing means S3 is unreachable or refusing writes. See [Mail Storage](Mail-Storage) and [Monitoring](Monitoring).

### Uploads show as failed and stay there. What do I do?

An upload that ran out of attempts (`[uploader] max_attempts`) is parked and is not retried on its own. Fix the cause first (S3 credentials, bucket, network), then run `sora-admin --config ... uploader resolve` on the node that holds the spool. See [Admin Tool](Admin-Tool).

### The spool disk is full. What happens?

LMTP answers `452 4.3.1` and the MTA retries later; IMAP APPEND is refused. Free disk space, or fix whatever stops the uploads, and delivery resumes. `[uploader] max_staging_size` makes Sora refuse new mail before the disk is full. See [Storage configuration](Config-Storage).

### S3 keeps growing, and expunged mail is never deleted. Why?

Body deletion is paused by default (`[s3] body_deletion_protocol = "paused"`). Delivery and reading work, but no body is deleted and account purges wait. On a new installation, set `"global-hash-v1"` on every node and restart. After an upgrade from an older release, first follow the cutover steps. See [Running in Production](Running-in-Production#message-body-deletion).

### Can I delete the cache directory?

Yes, with Sora stopped: it only holds copies of bodies that are also in S3, and Sora fills it again. Never delete the upload spool: it holds bodies that are not in S3 yet. See [Running in Production](Running-in-Production#files-on-local-disk).

### What do I need to back up?

PostgreSQL (everything but message bodies, including the search index), the S3 bucket (the bodies), the S3 encryption key if you use one, and your config and secrets. Keep each backend's spool on a durable disk; a backup does not cover mail that is in flight. See [Running in Production](Running-in-Production#backups).

## Routing and backends

### How do I move a user to another backend?

Backends that share one database and one bucket all see the same mailboxes, so moving a user only changes routing; no data is copied. With remote lookup, change the answer your API gives for that user. With affinity, which needs the cluster, `sora-admin affinity set --user ... --protocol imap --backend ...` points the user at a backend. A move between pools with separate databases is a data migration instead. See [Proxy and Routing](Proxy-and-Routing) and [Backend Pools setup](Setup-Backend-Pools).

### How do I take a backend down for maintenance?

Run `sora-admin --config ... backends maintenance on --host backend2.example.com --wait`. Proxies stop sending it new sessions, close its IMAP sessions gradually, and `--wait` returns once it has no sessions and nothing left to upload. Stop it, do the work, start it, then run `maintenance off`. See [Proxy and Routing](Proxy-and-Routing).

## Hosts

### Can I rename a host or run Sora in containers?

Yes, with care. Each backend's queued uploads belong to its instance ID, which is `[uploader] instance_id` or, by default, the hostname. If that name changes, queued uploads are stranded and eventually deleted. Set `instance_id` to a fixed name (always in containers, where hostnames change), or drain the node before you rename it. See [Running in Production](Running-in-Production#node-names).

### Why does Sora warn "Mail hostname is not fully qualified"?

Sora uses the host's own name in greetings, in the `Received:` header of every delivered message and in the `Message-ID` of vacation replies. A name without a domain looks wrong to other mail systems. Give the host a fully qualified name (`hostnamectl set-hostname mail.example.com`) and restart. No Sora setting changes this name.

### Can I run two Sora processes on one host?

Yes, for example a proxy and a backend. Give each its own ports, its own `[uploader] path` and `[local_cache] path`, and its own `[uploader] instance_id`. See [OPERATIONS.md, Node identity](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#9-node-identity).

## TLS

### My certificate was renewed. Do I need to restart?

For certificate files (`[tls] cert_file` or per-listener `tls_cert_file`), yes: Sora reads them only at startup, and a reload does not change them. With Sora's built-in Let's Encrypt support, certificates renew inside the running process. See [TLS configuration](Config-TLS) and [Let's Encrypt setup](Setup-Lets-Encrypt).

### Clients cannot log in on port 143. Why?

On a listener with `tls = true` and `tls_use_starttls = true`, Sora accepts passwords only after the client has switched to TLS with STARTTLS. Set the client to STARTTLS, or use port 993. See [TLS configuration](Config-TLS).

## Upgrades

### Do I have to run database migrations by hand?

No. Sora applies pending migrations itself when it starts, before it opens its listeners. You can also apply them with `sora-admin migrate up` while Sora is stopped. See [Upgrades and Migrations](Upgrades-and-Migrations).

### Can different Sora versions run at the same time?

During a rolling upgrade they do, against one shared schema. Sora does not check that the versions fit together; the release notes say whether a release needs special care. Keep that window short. See [Upgrades and Migrations](Upgrades-and-Migrations#upgrading-several-nodes).

### Sora says the database is "in a dirty migration state". What now?

A migration stopped half-way. Stop every node, check which parts of that migration took effect, finish or undo them by hand, and mark the version with `sora-admin migrate force`. See [Upgrades and Migrations](Upgrades-and-Migrations#a-migration-that-failed).
