This page covers the configuration of logging (`[logging]`), the Prometheus metrics endpoint (a `[[server]]` block with `type = "metrics"`), the `sora-admin` connection settings (`[admin_cli]`), the connection timeout scheduler (`[timeout_scheduler]`) and the one top-level key, `bcrypt_cost`. It is for operators setting up a node for production. The full key reference is [docs/CONFIGURATION.md](https://github.com/migadu/sora/blob/main/docs/CONFIGURATION.md), and every metric is described in [docs/METRICS.md](https://github.com/migadu/sora/blob/main/docs/METRICS.md). What to watch and alert on is on [Monitoring](Monitoring).

## Logging

`[logging]` decides where Sora writes its log, in which format, and how much.

```toml
[logging]
output = "/var/log/sora/sora.log"
format = "json"
level = "info"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `output` | string | `"stderr"` | `"stderr"`, `"stdout"`, `"syslog"`, or a file path. Any other word is taken as a file name, so `output = "file"` writes a file called `file` in the working directory. |
| `format` | string | `"console"` | `"json"` writes one JSON object per line. Anything else writes text lines of `key=value` pairs. Ignored for `syslog`. |
| `level` | string | `"info"` | `"debug"`, `"info"`, `"warn"` (or `"warning"`) or `"error"`. An unknown value means `info`. |

### The outputs

- **`stderr` or `stdout`.** Good under systemd, which puts both into the journal (`journalctl -u sora`).
- **A file path.** Sora opens the file for appending and creates it, with mode 0644, if it is missing. The directory must exist and be writable by the Sora user. The shipped systemd unit lets Sora write to `/var/log/sora`. If the file cannot be opened, Sora prints `WARNING: failed to open log file` and logs to standard error instead.
- **`syslog`.** Sora sends to the local syslog daemon with facility `daemon` and tag `sora`. Each entry is the message followed by its `key=value` fields. Line breaks inside values are escaped, so a user name cannot forge an extra log line. Levels map to syslog severities `debug`, `info`, `warning` and `err`. If the daemon is not reachable, Sora logs to standard error.

### The formats

The text format (`console`) is Go's standard `log/slog` text output: `time=...`, `level=...`, `msg="..."` and then the fields of the message. The JSON format has the same fields as keys of one object per line: `time`, `level`, `msg` and the fields. Use JSON when a log collector parses the lines.

### What does not go through `[logging]`

- **A config file that cannot be read or parsed.** Sora reads the configuration before it sets up logging. It holds what it logs until then, such as `Loaded configuration` and the warnings about unknown or duplicate keys, and writes it to the `[logging]` output once that is open, at its level. The problems the startup checks find are ERROR records of that output too. Only a file that cannot be read or parsed stops Sora before logging is set up: that error, after what Sora held, goes to standard error, whatever `output` says. Under systemd it is in the journal.
- **Protocol traces.** `debug = true` in a `[[server]]` block adds that server's debug output. For `imap`, `lmtp`, `imap_proxy`, `pop3_proxy` and `lmtp_proxy` this is a raw protocol trace written straight to the log output, whatever the level: the log file if `output` is a path, otherwise standard output. The IMAP, IMAP proxy and POP3 proxy traces mask passwords; the `lmtp` server's trace contains whole messages. Turn `debug` on only while you investigate a problem. See [Protocol Servers configuration](Config-Protocol-Servers).

### Rotating the log file

When `output` is a file, `SIGHUP` makes Sora close and reopen it. Rotate it with your usual tool and send `SIGHUP` afterwards, for example with logrotate:

```
/var/log/sora/sora.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        systemctl reload sora
    endscript
}
```

On FreeBSD, newsyslog does the same job: make it send `SIGHUP` to Sora after rotating. `SIGHUP` also re-reads the configuration file (see [Configuration Overview](Configuration-Overview#reloading)), so finish any edit of the file before the rotation runs. More on logs and signals is in [Running in Production](Running-in-Production) and [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md).

### Advice

- Use `info` in production. `debug` is verbose and can include message details.
- `level`, `output` and `format` are not reloaded: changing them needs a restart. On a reload Sora logs `Config reload: global settings changed but require restart to take effect` and lists, for example, `logging.level` in `fields`.

## Metrics server

A `[[server]]` block of type `metrics` serves Prometheus metrics over HTTP. Without one, nothing can scrape the node.

```toml
[[server]]
type = "metrics"
name = "metrics"
addr = "10.0.0.5:9090"
path = "/metrics"
allowed_hosts = ["10.0.0.20", "10.0.0.21"]
api_key = "a-long-random-token"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `addr` | string | required | Listen address. Use a private address, not `":9090"`. |
| `path` | string | `"/metrics"` | The URL path. Only this exact path serves metrics. It must begin with `/`. |
| `allowed_hosts` | list | empty (anyone) | IP addresses or CIDR blocks allowed to scrape. Others get `403 forbidden`. |
| `api_key` | string | none | When set, a scrape must send `Authorization: Bearer <key>`. Without it or with a wrong key: `401 unauthorized`, with `WWW-Authenticate: Bearer realm="metrics"` (plus `error="invalid_token"` for a wrong key). |
| `enable_domain_metrics` | bool | `true` | Count logins, commands, bytes and messages per mail domain. |
| `enable_user_metrics` | bool | `false` | Give heavy users their own series. |
| `user_metrics_threshold` | integer | `1000` | Activity (commands plus connections) after which a user gets its own series. |
| `max_tracked_users` | integer | `1000` | How many users may get their own series. |
| `hash_usernames` | bool | `true` | Show a 16-character hash prefix instead of the user name in labels. |

### Securing the endpoint

The endpoint shows how busy each server is, and with domain or user metrics on, who is active. Protect it:

- Bind `addr` to a private interface.
- List your Prometheus servers in `allowed_hosts`. The check uses the TCP peer address. Forwarded headers such as `X-Forwarded-For` are ignored, and the metrics server does not read the PROXY protocol.
- Add `api_key` if other hosts on that network should not read it. With both keys set, a scrape must come from an allowed host and send the token.
- The endpoint is always plain HTTP. `tls = true` in the block is ignored, with a warning. If the token has to cross an untrusted network, put a TLS proxy in front.

Sora warns at startup when a `metrics` server has neither `allowed_hosts` nor `api_key` and listens on a publicly reachable address:

```
metrics endpoint is served without access control on a publicly reachable address; set allowed_hosts and/or api_key
```

### Prometheus side

```yaml
scrape_configs:
  - job_name: sora
    metrics_path: /metrics
    authorization:
      type: Bearer
      credentials_file: /etc/prometheus/sora-metrics.token
    static_configs:
      - targets: ["10.0.0.5:9090", "10.0.0.6:9090"]
```

Scrape every node, proxies included. Each node counts only its own work.

### Domain and user metrics

These create one series per domain or per user, which can be a lot. Watch the number of series in Prometheus, and turn off what you do not need.

- `enable_domain_metrics` (on by default) adds `sora_domain_connections_total`, `sora_domain_commands_total`, `sora_domain_bytes_total` and `sora_domain_messages_total`, each with a `domain` label.
- `enable_user_metrics = true` counts every user's commands and connections in memory. A user whose count reaches `user_metrics_threshold` gets its own series (`sora_top_user_*`, `sora_heavy_user_operations_total`), up to `max_tracked_users` users. Labels carry a hash of the user name unless you set `hash_usernames = false`:

```toml
[[server]]
type = "metrics"
name = "metrics"
addr = "10.0.0.5:9090"
path = "/metrics"
allowed_hosts = ["10.0.0.20"]
enable_domain_metrics = true
enable_user_metrics = true
user_metrics_threshold = 1000
max_tracked_users = 1000
hash_usernames = true
```

These settings are global for the node. If you configure several `metrics` blocks, the last one in the file decides them.

### Advice

- One `metrics` block per node is enough.
- Changes to this block need a restart: `SIGHUP` does not touch the metrics server, and a reload lists each change as needing a restart.
- The list of metrics and what each means is in [docs/METRICS.md](https://github.com/migadu/sora/blob/main/docs/METRICS.md). The ones to alert on are on [Monitoring](Monitoring).

## Admin tool

`[admin_cli]` is read by `sora-admin`, not by the server. It tells `sora-admin` how to reach the admin API for the commands that work through it, such as `connections` and `stats`. Commands that work on the database directly do not need it. See [Admin Tool](Admin-Tool).

```toml
[admin_cli]
addr = "http://127.0.0.1:8080"
api_key = "the-admin-api-key"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `addr` | string | none | URL of an `http_admin_api` server, with `http://` or `https://`. |
| `api_key` | string | none | The `api_key` of that server. |
| `insecure_skip_verify` | bool | `true` for a loopback address, otherwise `false` | Skip the TLS certificate check towards the admin API. |
| `import_message_limit` | size | the `append_limit` of the first `imap` server in the file (25 MB if it sets none), or 50 MB without an `imap` server | Largest message the import commands accept. |

Advice:

- Point `addr` at the admin API on the same host where you can, `http://127.0.0.1:8080`. Then the key never crosses the network.
- For a remote admin API, use `https://` and leave `insecure_skip_verify` unset, so the certificate is checked. An `addr` such as `http://127.0.0.1:8080@host` is not treated as loopback.
- The config file now holds the admin API key: keep it readable only by the users who run `sora-admin`.

## Timeout scheduler

Sora closes connections that sit idle too long, run longer than their session limit, or send too slowly (the `[server.timeouts]` settings on [Protocol Servers configuration](Config-Protocol-Servers)). One shared scheduler does these checks for all connections. It splits them over shards, and each shard checks its connections every 100 milliseconds.

```toml
[timeout_scheduler]
shard_count = 0
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `shard_count` | integer | `0` | `0`: one shard per logical CPU. `-1`: half the logical CPUs, at least one. A positive number: that many shards. A value below `-1` is refused at startup (`shard_count must be >= -1`) and by `sora-admin config validate`. |

At startup Sora logs `Timeout scheduler initialized` with the mode. The default suits almost every node. If you change it, watch `sora_timeout_scheduler_check_duration_seconds`: a check pass should stay well under 100 milliseconds.

## Top-level keys

One key sits outside any section. Write it at the top of the file, before the first `[section]` line, or TOML puts it inside that section.

```toml
bcrypt_cost = 12

[logging]
output = "stderr"
```

| Key | Type | Default | What it does |
|---|---|---|---|
| `bcrypt_cost` | integer | `12` | Cost of the bcrypt hashes Sora creates. Values are clamped to 10..14. |

How password hashes are checked and upgraded is on [Authentication and Limits configuration](Config-Authentication-and-Limits) and [Authentication](Authentication).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Prometheus gets `401 unauthorized` | `api_key` is set and the scrape sends no token, or a wrong one. | Add `authorization` with the key to the scrape job. |
| Prometheus gets `403 forbidden` | The scraper's address is not in `allowed_hosts`. | Check the address Sora sees: a NAT or proxy in between changes it. |
| No `sora_domain_*` series | `enable_domain_metrics = false` is set. | Remove it, or set it to `true`, and restart. |
| `enable_user_metrics = true` but no `sora_top_user_*` series | Nobody reached `user_metrics_threshold` (1000 by default), or `max_tracked_users` users are already tracked. | Lower the threshold, or raise `max_tracked_users`. |
| The log file stays empty after rotation | Sora still writes to the rotated file. | Send `SIGHUP` after rotating (`systemctl reload sora`). |
| No log file appears, logs on stderr | The directory is missing or not writable; Sora printed `WARNING: failed to open log file`. | Create the directory and give the Sora user write access. Under systemd, check `ReadWritePaths`. |
| A config warning is not in the log file | `level = "error"` leaves warnings out. Or the file could not be read or parsed: Sora then stops before logging is set up and writes what it held to standard error with the error. | Use `level = "info"` or `"warn"`. For a file that does not parse, look in the journal or wherever the service's standard error goes. |
| `sora-admin connections` fails with `admin_cli.addr not configured` | `[admin_cli]` is missing. | Add `addr` and `api_key`. |
