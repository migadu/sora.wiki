This page sets up Sora on one Linux host with systemd. The host serves IMAP and POP3 to mail clients over TLS, ManageSieve for filter scripts, and LMTP on `127.0.0.1` for the mail transfer agent on the same host. PostgreSQL can run on the same host or elsewhere; message bodies go to an S3 bucket. It is the smallest setup worth running for real users. The operator's details (service files, signals, logs, backups) are in [Running in Production](Running-in-Production), and the full reference is [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md).

## What you get

- `mail.example.com` serving:
  - IMAP with STARTTLS on port 143, and IMAP over TLS on port 993;
  - POP3 over TLS on port 995;
  - ManageSieve with STARTTLS on port 4190;
  - LMTP on `127.0.0.1:24`, for Postfix (or another MTA) on the same host;
  - Prometheus metrics on `127.0.0.1:9090`;
  - the admin API on `127.0.0.1:8080`, for `sora-admin`.
- Passwords accepted only over TLS, and login rate limiting on every client-facing listener.
- Sieve redirects and vacation replies sent out through the local Postfix.
- Sora running as the `sora` user under the systemd unit shipped in the repository.

There is no proxy and no cluster: one node needs neither. When you outgrow one host, see [Proxy and Backends setup](Setup-Proxy-and-Backends).

## Before you start

- **A Linux host with systemd**, with a fully qualified hostname such as `mail.example.com`. Sora puts the host's own name in protocol greetings, in the `Received:` header of every delivered message and in the `Message-ID` of vacation replies, and no setting changes it. Set it with `hostnamectl set-hostname mail.example.com` if needed.
- **DNS**: an `A` (and, if you use IPv6, `AAAA`) record for `mail.example.com`, and an `MX` record for your mail domains pointing at it.
- **PostgreSQL** with its contrib extensions. On Debian and Ubuntu they come with the `postgresql` package. See [Database](Database) for versions and sizing.
- **An S3 bucket** and an access key that can read, write and delete in it. Sora does not create the bucket.
- **A TLS certificate** for `mail.example.com`, as a full-chain PEM file and a key file. You can get one with certbot, or let Sora get it itself from Let's Encrypt ([Let's Encrypt setup](Setup-Lets-Encrypt)).
- **An MTA** that receives mail from the internet, such as Postfix. [Postfix Delivery setup](Setup-Postfix-Delivery) connects it to Sora.
- **Go 1.25.0 or later**, **git** and **make**, to build Sora (on this host or on another machine of the same architecture).
- **Open ports** 143, 993, 995 and 4190 (and 25 for your MTA) in the firewall. Ports 24, 8080 and 9090 stay on `127.0.0.1`.

The examples use `example.com`. Replace every secret shown in angle brackets.

## Steps

### 1. Build and install the binaries

```sh
git clone https://github.com/migadu/sora.git
cd sora
make build
sudo install -m 0755 sora sora-admin /usr/local/bin/
sora --version
```

`make build-linux-musl` builds static Linux binaries instead, if you build on another machine.

### 2. Create the user and the directories

```sh
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin sora

sudo install -d -o sora -g sora -m 0750 \
  /var/spool/sora /var/spool/sora/uploads /var/cache/sora /var/log/sora
sudo install -d -o root -g sora -m 0750 /etc/sora /etc/sora/tls
```

- `/var/spool/sora/uploads` is the upload spool. Mail that Sora accepted waits here until it is in S3. It must survive reboots.
- `/var/spool/sora/relay` is created by Sora for outgoing redirects and vacation replies.
- `/var/cache/sora` holds the local cache of message bodies.
- `/var/log/sora` is only used if you log to a file, but the systemd unit expects it to exist.

The systemd unit makes the rest of the file system read-only for Sora, so every path Sora writes must be under these three directories.

### 3. Create the database

If PostgreSQL runs on this host:

```sh
sudo -u postgres psql -c "CREATE ROLE sora LOGIN PASSWORD '<db-password>'"
sudo -u postgres createdb -O sora sora
```

Choose a password without `@`, `:`, `/`, `?`, `#` or `%`: Sora puts it into a connection URL as it is. Sora creates its tables and the `pg_trgm` and `btree_gin` extensions on its first start, as the owner of the database.

If PostgreSQL runs elsewhere, create the same role and database there and allow the connection from this host.

### 4. Install the certificate

Copy the certificate and the key so that the `sora` group can read them:

```sh
sudo install -m 0644 -o root -g sora fullchain.pem /etc/sora/tls/fullchain.pem
sudo install -m 0640 -o root -g sora privkey.pem /etc/sora/tls/privkey.pem
```

Sora reads these files once, at startup. With certbot, a deploy hook copies renewed files and restarts Sora. Save this as `/etc/letsencrypt/renewal-hooks/deploy/sora.sh` and make it executable:

```sh
#!/bin/sh
set -e
install -m 0644 -o root -g sora "$RENEWED_LINEAGE/fullchain.pem" /etc/sora/tls/fullchain.pem
install -m 0640 -o root -g sora "$RENEWED_LINEAGE/privkey.pem" /etc/sora/tls/privkey.pem
systemctl restart sora
```

A restart ends open sessions; clients reconnect on their own. Sora's built-in Let's Encrypt support renews without a restart ([Let's Encrypt setup](Setup-Lets-Encrypt)).

### 5. Write the config file

Generate a key for the admin API:

```sh
openssl rand -hex 32
```

Save this as `/etc/sora/config.toml`, with your values:

```toml
# /etc/sora/config.toml - one host serving IMAP, POP3, LMTP and ManageSieve.

[logging]
output = "stderr"     # systemd sends stderr to the journal
format = "console"
level = "info"

[database.write]
hosts = ["127.0.0.1"]
port = 5432
user = "sora"
password = "<db-password>"
name = "sora"

[s3]
endpoint = "s3.example.com"
access_key = "<s3-access-key>"
secret_key = "<s3-secret-key>"
bucket = "sora-mail-example"

[local_cache]
path = "/var/cache/sora/cache"
capacity = "20gb"

[uploader]
path = "/var/spool/sora/uploads"

[tls]
enabled = true
provider = "file"
cert_file = "/etc/sora/tls/fullchain.pem"
key_file = "/etc/sora/tls/privkey.pem"

# Outgoing Sieve redirects and vacation replies go through the local Postfix.
[relay]
type = "smtp"
smtp_host = "127.0.0.1:25"
smtp_helo_host = "mail.example.com"

# What sora-admin uses to reach the admin API below.
[admin_cli]
addr = "http://127.0.0.1:8080"
api_key = "<admin-api-key>"

# IMAP with STARTTLS on 143
[[server]]
type = "imap"
name = "imap"
addr = ":143"
tls = true
tls_use_starttls = true

[server.auth_rate_limit]
enabled = true

# IMAP with implicit TLS on 993
[[server]]
type = "imap"
name = "imaps"
addr = ":993"
tls = true

[server.auth_rate_limit]
enabled = true

# POP3 with implicit TLS on 995
[[server]]
type = "pop3"
name = "pop3s"
addr = ":995"
tls = true

[server.auth_rate_limit]
enabled = true

# ManageSieve with STARTTLS on 4190
[[server]]
type = "managesieve"
name = "managesieve"
addr = ":4190"
tls = true
tls_use_starttls = true

[server.auth_rate_limit]
enabled = true

# LMTP for the local MTA only
[[server]]
type = "lmtp"
name = "lmtp"
addr = "127.0.0.1:24"

# Prometheus metrics, local only
[[server]]
type = "metrics"
name = "metrics"
addr = "127.0.0.1:9090"
path = "/metrics"

# Admin API for sora-admin, local only
[[server]]
type = "http_admin_api"
name = "admin-api"
addr = "127.0.0.1:8080"
api_key = "<admin-api-key>"
```

How the pieces fit:

- **`[tls]`** loads one certificate for every listener that says `tls = true`. A listener with `tls = true` and `tls_use_starttls = true` starts in plain text and offers STARTTLS; one with `tls = true` alone speaks TLS from the first byte. On a listener with TLS, Sora accepts passwords only once the connection is encrypted. [TLS configuration](Config-TLS) has the details.
- **`[server.auth_rate_limit]`** belongs to the `[[server]]` block above it. `enabled = true` turns on login rate limiting with its default limits; it is off unless you enable it. See [Authentication and Limits configuration](Config-Authentication-and-Limits).
- **LMTP** has no TLS and no passwords. It accepts connections from `127.0.0.1` and private networks as long as `[servers] trusted_networks` is empty. If you ever set `trusted_networks`, include `127.0.0.1/32`, or local delivery stops. See [Postfix Delivery setup](Setup-Postfix-Delivery).
- **`[uploader] path` and `[local_cache] path`** point into the directories from step 2. Do not leave them out: their defaults are under `/tmp`, which systemd empties on every restart of this unit, and the spool holds mail that is not in S3 yet.
- **`[relay]`** lets Sieve `redirect` and vacation replies leave the host. Postfix accepts them from `127.0.0.1` by default. Without `[relay]`, Sora cannot send either. See [Relay and Spam Training](Relay-and-Spam-Training).
- **The metrics and admin API listeners** are on `127.0.0.1` only. The admin API refuses to start with a key shorter than 16 characters, and Sora with it. `[admin_cli]` is read only by `sora-admin`.
- The command and session timeouts, connection limits, message size limits and the cleaner keep their defaults. [Configuration Overview](Configuration-Overview) explains every section.

To encrypt message bodies before they reach S3, add `encrypt = true` and `encryption_key = "<64 hex characters>"` (from `openssl rand -hex 32`) to `[s3]` before the first message arrives. Keep a copy of that key somewhere safe: without it, the bodies cannot be read. See [Storage configuration](Config-Storage).

Protect the file, since it holds passwords and keys:

```sh
sudo chown root:sora /etc/sora/config.toml
sudo chmod 0640 /etc/sora/config.toml
```

### 6. Check the file

```sh
sudo sora-admin --config /etc/sora/config.toml config validate
```

It connects to nothing. It should end with `[OK] Configuration is valid!` and the list of the seven listeners. Fix any warning about unknown keys: those settings are ignored.

### 7. Install the systemd unit

```sh
sudo install -m 0644 dist/sora.service /etc/systemd/system/sora.service
```

The unit runs `/usr/local/bin/sora --config /etc/sora/config.toml` as `sora`, lets it bind ports below 1024, and depends on `postgresql.service`. **If PostgreSQL runs on another host**, edit `/etc/systemd/system/sora.service` and remove `postgresql.service` from the `After=` and `Requires=` lines; otherwise systemd will not start Sora. [Running in Production](Running-in-Production#the-systemd-unit) explains the rest of the unit.

### 8. Start Sora

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now sora
sudo journalctl -u sora -f
```

On the first start Sora creates its tables (`Database: migration complete`), then opens its listeners. You should see one line per listener, for example:

```
level=INFO msg="IMAP server listening" name=imap addr=:143 tls=false starttls=true ...
level=INFO msg="IMAP server listening with TLS" name=imaps addr=:993 ja4=true ...
level=INFO msg="POP3 server listening with TLS" name=pop3s addr=:995 ...
level=INFO msg="ManageSieve server listening" name=managesieve addr=:4190 tls=false ...
level=INFO msg="lmtp server listening" name=lmtp addr=127.0.0.1:24 tls=false
```

The STARTTLS listeners show `tls=false` because the connection starts in plain text.

### 9. Create an account

```sh
sudo sora-admin --config /etc/sora/config.toml accounts create \
  --email alice@example.com --password '<alice-password>'
```

It prints `Successfully created account: alice@example.com`. [Admin Tool](Admin-Tool) covers aliases, password changes and the rest.

### 10. Connect your MTA

Point the MTA's delivery for your domains at `127.0.0.1:24` over LMTP. For Postfix the core of it is `virtual_transport = lmtp:inet:127.0.0.1:24`, plus a recipient check so that mail for unknown users is refused before it is accepted. [Postfix Delivery setup](Setup-Postfix-Delivery) has the complete setup.

## Check that it works

Run these from another machine, or from the host with the public name:

```sh
# IMAP over TLS: expect a greeting that starts with "* OK"
openssl s_client -connect mail.example.com:993 -quiet

# IMAP with STARTTLS
openssl s_client -connect mail.example.com:143 -starttls imap -quiet

# POP3 over TLS: expect "+OK"
openssl s_client -connect mail.example.com:995 -quiet

# ManageSieve with STARTTLS: expect the TLS handshake to complete
openssl s_client -connect mail.example.com:4190 -starttls sieve -quiet
```

Each should show your certificate for `mail.example.com` without errors. Type `a LOGOUT` (IMAP) or `QUIT` (POP3) to leave, or press Ctrl-C.

Deliver a test message from the host itself:

```sh
python3 - <<'EOF'
import smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg["From"] = "postmaster@example.com"
msg["To"] = "alice@example.com"
msg["Subject"] = "Test"
msg.set_content("Hello from LMTP.")

with smtplib.LMTP("127.0.0.1", 24) as lmtp:
    print(lmtp.send_message(msg))
EOF
```

It prints `{}` and Sora logs `message delivered` with `mailbox=INBOX`. Read it back over IMAP with TLS:

```sh
curl --user 'alice@example.com:<alice-password>' 'imaps://mail.example.com/INBOX/;MAILINDEX=1'
```

Then check the server side:

```sh
# Who is connected (through the admin API)
sudo sora-admin --config /etc/sora/config.toml connections list

# Health of the database, S3 and the other components
sudo sora-admin --config /etc/sora/config.toml health status

# The upload queue: "Pending uploads" should fall back to 0
sudo sora-admin --config /etc/sora/config.toml uploader status

# Metrics
curl -s http://127.0.0.1:9090/metrics | grep '^sora_' | head
```

Finally, set up a mail client for `alice@example.com` with IMAP on port 993 (SSL/TLS) or 143 (STARTTLS), normal password, and your MTA for sending.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `systemctl start sora` fails with status `226/NAMESPACE` | A directory in the unit's `ReadWritePaths` (`/var/spool/sora`, `/var/cache/sora`, `/var/log/sora`) does not exist. | Create it (step 2). |
| `Unit postgresql.service not found` | PostgreSQL runs on another host. | Remove `postgresql.service` from the unit (step 7), then `systemctl daemon-reload`. |
| `FATAL: operation 'initialize TLS manager' failed: ... permission denied` | The `sora` group cannot read the certificate or key. | Fix ownership and modes (step 4). |
| `FATAL: operation 'server operation' failed: ... bind: permission denied` | Sora was started by hand as a normal user, without the unit's `CAP_NET_BIND_SERVICE`. | Start it with systemd. |
| `Failed to create write pool for host`, then exit | Wrong database host, password or name, or `pg_hba.conf` does not allow this host. | Check `[database.write]` and PostgreSQL's log. |
| `failed to create HTTP API server: API key must be at least 16 characters`, and Sora exits | The admin API key is too short, or still the placeholder from `config.toml.example`. | Use `openssl rand -hex 32`. |
| Clients on port 143 cannot log in | They do not use STARTTLS, and Sora accepts passwords only after it. | Set the client to STARTTLS, or use port 993. |
| Warning `Mail hostname is not fully qualified` | The host's name has no domain part. | `hostnamectl set-hostname mail.example.com`, then restart Sora. |
| `sora-admin connections list` says `admin_cli.addr not configured` | `[admin_cli]` is missing from the file you passed. | Add `[admin_cli]`. |
| `sora-admin` says `Failed to load configuration file ... permission denied` | Your user cannot read the config file. | Run the command with `sudo`. |
| Vacation replies and redirects are never sent | No `[relay]` section, or Postfix refuses the relay. | Add `[relay]`; `sudo sora-admin --config /etc/sora/config.toml relay stats` shows the queue. |
| Mail lost after a restart, uploads failing | `[uploader] path` was left at its default under `/tmp`. | Set it as in step 5 before taking mail. |

## Next steps

- [Running in Production](Running-in-Production): logs, reloads, upgrades, backups and a checklist.
- [Monitoring](Monitoring): what to scrape and alert on.
- [Sieve and Vacation](Sieve-and-Vacation): filters for your users.
- [Security Features](Security-Features): the protections and their defaults.
