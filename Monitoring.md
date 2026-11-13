This page is the operator's guide to watching Sora. It explains what to collect, which metrics answer the questions you have when something breaks, how the built-in health checks work, which alerts to set up, and which log lines deserve attention. It is for operators who run Prometheus (or anything that scrapes it) and a log collector. Every metric, with all its labels, is described in [docs/METRICS.md](https://github.com/migadu/sora/blob/main/docs/METRICS.md). Setting up the metrics endpoint is on [Logging and Metrics configuration](Config-Logging-and-Metrics#metrics-server).

## What to collect

1. **Metrics from every node.** Add a `metrics` server to each node, proxies included, and scrape them all. Each node counts only its own work.
2. **The log of every node.** Several problems show up first, or only, in the log. See [Log lines worth watching](#log-lines-worth-watching).
3. **Standard error at startup.** Sora reads its configuration before logging starts, so configuration warnings go to standard error even when `[logging]` writes to a file. Under systemd they are in the journal.

## Reading Sora's metrics

A few rules prevent wrong conclusions:

- **Per node.** Counters and most gauges belong to the node that serves them. Use the `instance` label that Prometheus adds to tell nodes apart.
- **Some gauges are cluster-wide.** These are read from the shared database, so every node reports the same number: `sora_accounts_total`, `sora_mailboxes_total`, `sora_fts_rows_total`, `sora_fts_queue_depth`, `sora_account_purges_pending`, `sora_account_purge_oldest_pending_seconds`, and `sora_queue_depth` for `queue_type="s3_upload_pending"` and `"s3_upload_failed"`. Use `max()` across nodes. `sum()` counts them once per node.
- **Series appear on first use.** A counter such as `sora_proxy_pool_route_total{result="unknown_pool"}` does not exist until the first unknown pool. Rules like `increase(...) > 0` handle that.
- **`hostname` is sometimes empty.** The health metrics always have `hostname=""`. Rely on `instance`.
- **Some metrics are never updated**, for example `sora_proxy_backend_latency_seconds` and `sora_db_circuit_breaker_state`. The full list is in [docs/METRICS.md](https://github.com/migadu/sora/blob/main/docs/METRICS.md#320-metrics-that-are-never-updated). Do not alert on them.

## The questions and the metrics that answer them

### Is the node up and healthy?

| Metric | What to look at |
|---|---|
| `up{job="sora"}` | Prometheus could scrape the node. |
| `sora_component_health_status` | Per health check: `3` healthy, `2` degraded, `1` unhealthy. See [Health checks](#health-checks). |
| `sora_connections_current` | Open connections per server (`server_name`). Compare with the `max_connections` you set. |
| `process_resident_memory_bytes`, `go_goroutines` | Memory and goroutines of the process. A steady climb is worth a look. |

### Is mail being delivered?

| Metric | What to look at |
|---|---|
| `sora_messages_throughput_total{protocol="lmtp",operation="delivered"}` | Deliveries by `status`. Anything but `success` (`failure`, `timeout`, `shutdown`) is a delivery your mail transfer agent has to retry. |
| `sora_commands_total{protocol="lmtp"}` | LMTP commands by `status` (`success`, `failure`). |
| `sora_sieve_executions_total` | Sieve runs at delivery, by `result`. |
| `sora_relay_queue_depth{state="pending"}` | Redirects and vacation replies waiting to be sent. |
| `sora_relay_delivery_total` | Relay results by `result`. `temporary_failure` and `permanent_failure` mean the relay could not take the message or refused it. |

### Are bodies reaching S3?

New messages are first written to the node's local staging directory and uploaded to S3 in the background. Until the upload succeeds, that file is the only copy. This makes the upload queue the most important thing to watch on a backend. See [Mail Storage](Mail-Storage).

| Metric | What to look at |
|---|---|
| `sora_queue_processing_lag_seconds{queue_type="s3_upload"}` | Age of this node's oldest upload not yet in S3. `0` when the queue is empty. Refreshed every 5 minutes. |
| `sora_queue_depth{queue_type="s3_upload_pending"}` | Uploads waiting, all nodes together. |
| `sora_queue_depth{queue_type="s3_upload_failed"}` | Uploads that used up `[uploader] max_attempts` and were parked, all nodes together. Should be `0`. |
| `sora_s3_operations_total` | S3 operations by `operation` and `status`. `status="error"` is a real failure; `not_found` and `canceled` are not. |
| `sora_s3_operation_duration_seconds` | S3 latency per attempt. |

A temporary S3 error does not count toward `max_attempts`. So when S3 refuses this node for hours (a revoked key, an outage), nothing is parked: only the lag grows. Alert on the lag, not only on parked uploads.

### Is the database keeping up?

| Metric | What to look at |
|---|---|
| `sora_db_pool_in_use_conns`, `sora_db_pool_total_conns` | Pool use per `role` (`read`, `write`). |
| `sora_db_pool_exhaustion_total` | Times a pool was found more than 95% in use. |
| `sora_db_query_duration_seconds` | Latency of instrumented queries by `operation`. |
| `sora_db_transactions_total{status="rollback"}` | Rolled-back transactions. |

### Is search up to date?

| Metric | What to look at |
|---|---|
| `sora_fts_queue_depth` | Messages waiting to be indexed for full-text search. If it keeps growing, new mail is missing from search results, and nothing else reports an error. See [Search](Search). |
| `sora_fts_rows_indexed_total` | Indexing rate of this node's worker. |
| `sora_imap_search_refused_total` | Searches refused for cost (`reason="result_cap"`) or rate (`"rate_limit"`). |

### Can users log in?

| Metric | What to look at |
|---|---|
| `sora_authentication_attempts_total` | Logins by `result`. A jump in `failure` is password guessing or a broken password store. The `pop3` backend counts only failures, never `success`. |
| `sora_auth_rate_limiter_blocked_ips` | IPs blocked by the login rate limiter now. |
| `sora_connection_timeouts_total` | Connections closed by a timeout, by `reason`. |

### Are the proxies routing?

| Metric | What to look at |
|---|---|
| `sora_proxy_backend_connections_total{result="failure"}` | The proxy could not connect to a backend. |
| `sora_proxy_routing_method_total` | How backends were chosen: `remotelookup`, `affinity`, `consistent_hash`, `roundrobin`. |
| `sora_remote_lookup_result_total` | Lookup API outcomes. `transient_error_rejected` means a login was refused because the API failed. |
| `sora_proxy_pool_route_total` | Routing into named pools. Any `result` but `routed` is a configuration mismatch between the lookup API and the proxy. |
| `sora_backend_maintenance_hosts` | Backends this proxy sees in maintenance. |
| `sora_backend_maintenance_poll_failures_total` | The proxy could not read the maintenance list. Until its first read succeeds, it dials no backend. |

See [Proxy and Routing](Proxy-and-Routing).

## Health checks

Every node runs health checks in the background and publishes each result as `sora_component_health_status{component="..."}`.

| Component | Where | Critical | Checks |
|---|---|---|---|
| `database` | nodes with a database | yes | The write pool answers a ping (every 30 s). |
| `database_read_pool` | nodes with a database | no | The read pool answers a ping (every 30 s). |
| `database_failover` | backends | yes | `SELECT 1` through the retrying layer (every 45 s). |
| `s3_storage` | backends | yes | Listing one object in the bucket works (every 60 s). |
| `cache` | backends | no | The local cache answers (every 30 s). |
| `relay_queue` | nodes with `[relay]` | no | At most 1000 messages pending and 100 processing (every 60 s). |
| `circuit_breaker_smtp_relay` / `circuit_breaker_http_relay` | nodes with `[relay]` | no | The relay's circuit breaker is not open and fewer than half of recent sends failed (every 15 s). |

A check is **degraded** after one failure and **unhealthy** after three in a row, or when half of its last ten runs failed. A check that never passed is unhealthy at its first failure. The first run happens one interval after startup, so a new node has no health series for up to a minute.

Each failure is logged at WARN as `Health check failed`, with `check`, `error`, `status` and `consecutive_failures`. A status change logs `Health: Check status changed`.

Proxies with a remote lookup also register a `remotelookup_http_<server name>` check. It is registered too late to ever run, so it always looks healthy and produces no metric. Watch `sora_remote_lookup_result_total` instead.

### The health table, the admin API and sora-admin

On nodes with a database, Sora also writes each check's status to the `health_status` table: on the first run and whenever the status changes, one row per component and node. The admin API and `sora-admin` read that table:

```sh
curl -H "Authorization: Bearer $API_KEY" http://127.0.0.1:8080/admin/health/overview
curl -H "Authorization: Bearer $API_KEY" http://127.0.0.1:8080/admin/health/servers/mail1.example.com
sora-admin --config /etc/sora/config.toml health status
sora-admin --config /etc/sora/config.toml health status --component database --detailed
```

`/admin/health/overview` returns `overall_status`, `component_count`, `healthy_count`, `degraded_count`, `unhealthy_count`, `unreachable_count` and `last_updated`. `overall_status` is `unhealthy` if any row is unhealthy, critical or not, and `unreachable` if there are no rows.

Treat the table as an overview, not as the source for alerts:

- It records changes, not heartbeats. A component that stays healthy is not written again.
- The cleaner deletes rows not updated within `[cleanup] health_status_retention` (30 days by default). On a node that has run without a status change for longer, its rows disappear until it restarts or a status changes, and the overview can then report fewer components, or `unreachable`.
- Rows of a node you removed stay until that retention passes.

The metrics are always current. Alert on them. See [Admin API](Admin-API) and [Admin Tool](Admin-Tool) for the commands and their output.

## Alert rules

Put these into a Prometheus rules file and adjust the thresholds marked "example" to what your graphs show on a normal day.

```yaml
groups:
  - name: sora
    rules:
      - alert: SoraDown
        expr: up{job="sora"} == 0
        for: 2m
        labels: {severity: critical}
        annotations:
          summary: "Sora on {{ $labels.instance }} cannot be scraped"

      - alert: SoraCriticalComponentDown
        expr: sora_component_health_status{component=~"database|database_failover|s3_storage"} <= 1
        for: 2m
        labels: {severity: critical}
        annotations:
          summary: "{{ $labels.component }} is unhealthy on {{ $labels.instance }}"

      - alert: SoraComponentDegraded
        expr: sora_component_health_status < 3
        for: 15m
        labels: {severity: warning}
        annotations:
          summary: "{{ $labels.component }} is degraded on {{ $labels.instance }}"

      # Uploads that used up their attempts. Their bodies exist only on the node
      # that staged them.
      - alert: SoraUploadsParked
        expr: max(sora_queue_depth{queue_type="s3_upload_failed"}) > 0
        for: 10m
        labels: {severity: critical}
        annotations:
          summary: "{{ $value }} uploads parked; run `sora-admin uploader resolve --dry-run` on each node"

      # Temporary S3 errors do not count as attempts, so a long outage shows up
      # only as age.
      - alert: SoraUploadBacklogStalled
        expr: max by (instance) (sora_queue_processing_lag_seconds{queue_type="s3_upload"}) > 3600
        for: 15m
        labels: {severity: critical}
        annotations:
          summary: "Oldest pending upload on {{ $labels.instance }} is {{ $value | humanizeDuration }} old"

      - alert: SoraS3Errors
        expr: |
          sum by (instance) (rate(sora_s3_operations_total{status="error"}[5m]))
            / sum by (instance) (rate(sora_s3_operations_total[5m])) > 0.05
        for: 10m
        labels: {severity: warning}

      - alert: SoraDatabasePoolExhausted
        expr: increase(sora_db_pool_exhaustion_total[15m]) > 0
        labels: {severity: warning}

      - alert: SoraSearchIndexBehind
        expr: max(sora_fts_queue_depth) > 50000   # example threshold
        for: 30m
        labels: {severity: warning}

      - alert: SoraAccountPurgeStuck
        expr: max(sora_account_purge_oldest_pending_seconds) > 3600
        labels: {severity: warning}

      - alert: SoraRelayQueueBacklog
        expr: max by (instance) (sora_relay_queue_depth{state="pending"}) > 1000
        for: 15m
        labels: {severity: warning}

      - alert: SoraDeliveryFailures
        expr: sum by (instance) (rate(sora_messages_throughput_total{protocol="lmtp",operation="delivered",status!="success"}[5m])) > 0
        for: 10m
        labels: {severity: warning}

      - alert: SoraProxyBackendFailures
        expr: sum by (instance, protocol) (rate(sora_proxy_backend_connections_total{result="failure"}[5m])) > 0
        for: 5m
        labels: {severity: warning}

      - alert: SoraRemoteLookupFailing
        expr: sum by (instance, protocol) (rate(sora_remote_lookup_result_total{result="transient_error_rejected"}[5m])) > 0
        for: 5m
        labels: {severity: critical}

      - alert: SoraPoolRoutingErrors
        expr: sum by (instance, protocol, result) (increase(sora_proxy_pool_route_total{result!="routed"}[10m])) > 0
        labels: {severity: warning}

      - alert: SoraMaintenanceListUnreadable
        expr: increase(sora_backend_maintenance_poll_failures_total[10m]) > 0
        labels: {severity: warning}

      - alert: SoraLoginFailureSpike
        expr: sum by (instance, protocol) (rate(sora_authentication_attempts_total{result="failure"}[5m])) > 5   # example threshold
        for: 10m
        labels: {severity: info}
```

What to do when one fires:

| Alert | First steps |
|---|---|
| `SoraCriticalComponentDown` | Read the `Health check failed` lines of that node: the `error` field names the cause. Check the database or S3 from the node itself. |
| `SoraUploadsParked` | See [Mail Storage](Mail-Storage) and the `uploader` commands on [Admin Tool](Admin-Tool). Do not delete the staging directory. |
| `SoraUploadBacklogStalled` | Look for S3 errors in the log (`UploaderMonitor: ALERT - pending uploads are not reaching S3`, `S3 PUT circuit breaker changed`). Check credentials and the bucket. |
| `SoraDatabasePoolExhausted` | Compare `sora_db_pool_in_use_conns` with `max_connections` in `[database.write]` and look for slow queries in `sora_db_query_duration_seconds`. See [Database](Database). |
| `SoraSearchIndexBehind` | Check the search worker in the log and database load. See [Search](Search). |
| `SoraRemoteLookupFailing` | Check the lookup API itself and the `remotelookup:` log lines. |
| `SoraPoolRoutingErrors` | The lookup API names a pool this proxy lacks, or answers without a pool and no `[[pool]]` has `default = true`. See [Proxies and Pools configuration](Config-Proxies-and-Pools). |

## Useful graphs

- Deliveries per second: `sum by (status) (rate(sora_messages_throughput_total{protocol="lmtp",operation="delivered"}[5m]))`
- Open connections per server: `sum by (instance, server_name) (sora_connections_current)`
- Logged-in sessions: `sum by (protocol) (sora_authenticated_connections_current)`
- Query latency: `histogram_quantile(0.99, sum by (le, operation) (rate(sora_db_query_duration_seconds_bucket[5m])))`
- S3 latency: `histogram_quantile(0.99, sum by (le, operation) (rate(sora_s3_operation_duration_seconds_bucket[5m])))`
- IMAP command latency: `histogram_quantile(0.95, sum by (le, command) (rate(sora_command_duration_seconds_bucket{protocol="imap"}[5m])))`
- IMAP server-side errors: `sum by (command) (rate(sora_commands_total{protocol="imap",status="server_error"}[5m]))`
- Timeouts by reason: `sum by (protocol, reason) (rate(sora_connection_timeouts_total[5m]))`
- Upload backlog: `max by (instance) (sora_queue_processing_lag_seconds{queue_type="s3_upload"})`

## Log lines worth watching

Have your log collector count these, or alert on them directly. The level is in brackets.

| Message | Meaning |
|---|---|
| `UploaderMonitor: ALERT - uploads have failed and need attention` (WARN) | Parked uploads exist. Repeated every 5 minutes, with `UploaderMonitor: Stuck upload` lines naming them. |
| `UploaderMonitor: ALERT - pending uploads are not reaching S3` (WARN) | This node's oldest upload is over an hour old. At most once an hour. |
| `Cleanup: Upload instance is gone - reaping its unuploaded messages as they pass the grace period` (WARN) | Messages staged on a node that stopped reporting are being deleted. Check for a node whose `[uploader] instance_id` or host name changed. |
| `Health check failed` (WARN) | A health check failed; `error` says why. |
| `Database pool near exhaustion` (WARN) | A database pool is more than 95% in use. |
| `S3 PUT circuit breaker changed`, `S3 GET circuit breaker changed`, `S3 DELETE circuit breaker changed` (INFO) | S3 calls are being cut off, or allowed again. |
| `Database query circuit breaker state changed`, `Database write circuit breaker state changed` (INFO) | The same for the database. |
| `remotelookup: Circuit breaker state changed` (WARN) | The lookup API is failing or recovering. |
| `SMTP Relay: Circuit breaker is OPEN - skipping delivery` (WARN) | The relay is failing. |
| `command failed` (WARN) | An IMAP command ended with a server-side error. |
| `Connection limiter: Maximum total connections reached` (INFO) | A server hit `max_connections`. No metric counts this. |
| `Connection tracker: Maximum connections per user reached` (INFO) | A user hit a per-user limit. |
| `Config reload: ... requires restart to take effect` (INFO or WARN) | A `SIGHUP` found changes it could not apply. |
| `Config reload failed - keeping current config` (ERROR) | The edited file does not parse. |

For example, on a node that logs to a file:

```sh
grep -c 'UploaderMonitor: ALERT' /var/log/sora/sora.log
grep 'Health check failed' /var/log/sora/sora.log | tail
```

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| A cluster-wide gauge looks too high in a dashboard | It was summed across nodes; every node reports the same value. | Use `max()`. |
| The health overview says `unreachable` or counts few components, but the metrics are fine | The table records only changes, and rows older than `health_status_retention` are deleted. | Alert on `sora_component_health_status`. Raise `[cleanup] health_status_retention` if you use the overview. |
| The health overview shows an unhealthy component on a host you removed | Its rows stay until the retention passes. | Check the per-host endpoint, or wait out the retention. |
| `remotelookup_http_*` is always healthy | That check never runs. | Use `sora_remote_lookup_result_total`. |
| The body cache hit ratio looks wrong on a node with proxies | The proxies' login lookups are counted in `sora_cache_operations_total` too. | Read the ratio only on nodes without proxies. |
| `sora_lookup_cache_entries_total` jumps between values | Each server has its own lookup cache and they all write this one gauge. | Use it only as a rough size. |
| POP3 shows failed logins but never a successful one | The `pop3` backend does not count successes. | Use `sora_authenticated_connections_current{protocol="pop3"}` or the proxy's counters. |
| Many series with an `ip` label | `sora_auth_delay_*` add one series per client IP while the login rate limiter delays it, and keep it until Sora restarts. | Expected during attacks. If it hurts, drop these metrics at scrape time with a `metric_relabel_configs` rule (`source_labels: [__name__]`, `regex: sora_auth_delay_.*`, `action: drop`). |
| No `sora_component_health_status` series right after a restart | The first check runs one interval after startup. | Wait a minute, or use `for:` in alerts. |
