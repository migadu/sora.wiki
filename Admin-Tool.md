`sora-admin` is the command-line tool you use to run Sora day to day: create accounts and aliases, reset passwords, restore deleted mail, manage folders and Sieve scripts, kick users, drain a backend, check S3 objects and apply database migrations. This page is organised by task, with the commands you type. It is for operators. Every command, flag and default is listed in the full reference, [ADMIN_CLI.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_CLI.md); moving mail in and out is in [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md).

## Before you start

`sora-admin` is built next to the server: `make build` produces `./sora` and `./sora-admin`. It reads the same TOML config file as the server. Every command needs `--config` with two dashes; there is no default path:

```sh
sora-admin --config /etc/sora/config.toml <command> <subcommand> [flags]
```

Flags of a subcommand go after the subcommand. `sora-admin <command> --help` lists the subcommands, and `sora-admin <command> <subcommand> --help` the flags. Even the help needs a config file that loads (except `help`, `version` and `config --help`). Settings the file leaves out take the server's defaults.

Commands reach different things, and that decides where you run them:

| Commands | Need |
|---|---|
| accounts, credentials, mailbox, messages, acl, sieve, backends, health, migrate, cache metrics | PostgreSQL (`[database]`) |
| account purge, import, export, verify, uploader resolve | PostgreSQL and S3 (`[s3]`) |
| connections, stats, auth-cache, affinity-cache, affinity, `health status --backends` | A running Admin API, set in `[admin_cli]` |
| relay, cache stats and purge, uploader resolve, tls cache | Files on the host you run them on |
| tls | The Let's Encrypt bucket in `[tls.letsencrypt.s3]` |

Commands that delete message bodies from S3 (`accounts delete --purge`, `accounts purge-domain`, `verify s3 --fix-orphaned`, `import rekey --delete-old-objects`, `verify body-deletions --reconcile`) run only when the config file sets `[s3] body_deletion_protocol = "global-hash-v1"`. Set it only after the upgrade steps in [Running in Production](Running-in-Production) and [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion). Dry runs work either way.

For the Admin API commands, add this to the config file you use with `sora-admin`:

```toml
[admin_cli]
addr = "https://10.0.0.5:8080"   # an http_admin_api server, with scheme
api_key = "the-admin-api-key"
```

TLS certificates are checked unless `addr` is a loopback address. See [Admin API](Admin-API) for the API itself.

Reports go to standard output, log lines to standard error. The exit status is `0` on success and `1` on error.

## Accounts and passwords

### Create an account

```sh
sora-admin --config config.toml accounts create --email anna@example.com --password 'S3cret-pass'
```

The address becomes the account's primary identity. Passwords are hashed with bcrypt; add `--hash ssha512` for SSHA512. If you already have a hash, for example from another server, store it as it is:

```sh
sora-admin --config config.toml accounts create --email anna@example.com \
  --password-hash '{BLF-CRYPT}$2y$10$...'
```

Sora can check `{BLF-CRYPT}`, `{CRYPT}` with bcrypt data, bare `$2a$`/`$2b$`/`$2y$` bcrypt hashes, and `{SSHA512}` and `{SHA512}` hashes (also with `.b64` or `.HEX`). The tool checks the hash before it stores it: a hash in another scheme, or a malformed one, is refused and the account is not created. Single quotes keep the shell away from the `$` signs. bcrypt uses at most 72 bytes of a password, so a longer password is refused. [Authentication](Authentication) explains how logins are checked.

To create an account with several addresses at once, pass a JSON list. Exactly one entry has `"is_primary": true`:

```sh
sora-admin --config config.toml accounts create --credentials \
  '[{"email":"anna@example.com","password":"pass1","is_primary":true},
    {"email":"sales@example.com","password":"pass2","is_primary":false}]'
```

### Add an alias

An alias is another address of the same account, with its own password. It can log in and receives mail into the same mailboxes.

```sh
sora-admin --config config.toml credentials add --primary anna@example.com \
  --email a.smith@example.com --password 'Alias-pass'
```

`--primary` can be any address the account already has.

### Reset a password

Passwords belong to addresses, not to the account. This changes the password of `anna@example.com` only:

```sh
sora-admin --config config.toml accounts update --email anna@example.com --password 'New-pass'
```

Repeat it for each alias whose password you want to change. The old password stops working at once on every node, because cached logins are dropped. Open sessions are not closed; [kick them](#kick-a-users-connections) if needed.

### Make another address the primary

```sh
sora-admin --config config.toml accounts update --email a.smith@example.com --make-primary
```

The old primary becomes an alias. Sora refuses this when the new address is in another domain and the account already has mail, because message bodies in S3 are stored under the primary's domain.

### Remove an alias

```sh
sora-admin --config config.toml credentials delete --email a.smith@example.com
```

There is no prompt. You cannot delete the primary address (make another one primary first) or the last address of an account (delete the account instead).

### Look up an account

```sh
sora-admin --config config.toml accounts show --email a.smith@example.com
sora-admin --config config.toml credentials list --email anna@example.com
sora-admin --config config.toml accounts list --domain example.com
```

`show` takes any address and prints the status, all addresses, mailbox and message counts and storage used; add `--json` for scripts. `list` shows the active accounts whose primary address is in the domain.

### Delete an account, and restore it

```sh
sora-admin --config config.toml accounts delete --email anna@example.com --confirm
```

This is a soft delete. The account stops logging in and receiving mail at once, but its data stays for `[cleanup] grace_period` (14 days by default). During that time you can undo it:

```sh
sora-admin --config config.toml accounts restore --email anna@example.com
```

After the grace period the cleaner removes the data, and restore can no longer bring it back. See [Mail Storage](Mail-Storage) for how deletion works.

### Delete an account right away

```sh
sora-admin --config config.toml accounts delete --email anna@example.com --confirm --purge
```

This deletes the account's mailboxes, messages, S3 objects, search index and addresses right away. It cannot be undone. It needs `[s3]` in the config file, with `body_deletion_protocol = "global-hash-v1"`. If it is interrupted, run it again, or let a server's purge worker finish it; the account stays out of service in the meantime.

Both kinds of delete end the account's open sessions and drop its cached logins on every node.

### Remove a whole domain

```sh
sora-admin --config config.toml accounts purge-domain --domain example.org --confirm
```

This purges every account whose primary address is in `example.org`, then deletes the aliases in that domain that belong to accounts elsewhere. It cannot be undone. If it stops, run the same command again; finished accounts are skipped.

## Folders and messages

### Create, rename and delete folders

```sh
sora-admin --config config.toml mailbox list --email anna@example.com
sora-admin --config config.toml mailbox create --email anna@example.com --mailbox "Projects/2026"
sora-admin --config config.toml mailbox rename --email anna@example.com --old-name "Projects/2026" --new-name "Archive/2026"
sora-admin --config config.toml mailbox delete --email anna@example.com --mailbox "Archive/2026" --confirm
```

Folder names use `/` for hierarchy, and missing parents are created. `INBOX` cannot be renamed or deleted here. A folder that still has subfolders cannot be deleted; delete the subfolders first. A deleted folder disappears at once, and the cleaner removes its messages after the grace period. With `--purge`, the messages are expunged right away instead; they can then still be restored with `messages restore` until the grace period ends.

### Fix subscriptions

```sh
sora-admin --config config.toml mailbox subscribe --email anna@example.com --mailbox "Projects"
sora-admin --config config.toml mailbox unsubscribe --email anna@example.com --mailbox "Old"
sora-admin --config config.toml mailbox list --email anna@example.com --subscribed
```

### Fix folder names like `R&AOk-pertoire`

Names that still contain IMAP's modified UTF-7 encoding can be turned into readable UTF-8:

```sh
sora-admin --config config.toml mailbox fix-utf7 --dry-run
sora-admin --config config.toml mailbox fix-utf7
```

Without `--email` it checks every account. The dry run prints `WOULD RENAME` lines, and `WOULD FAIL` for a rename that would be refused (for example because the decoded name is taken).

### Repair folder and message data

These commands look for data that older builds left wrong. Each is a dry run unless you add `--apply`, and each can run while the servers serve mail:

```sh
sora-admin --config config.toml mailbox repair-hierarchy             # folders shown in the wrong place
sora-admin --config config.toml mailbox repair-unseen                # unread counts that are too high
sora-admin --config config.toml messages repair-references           # messages missing stored References
sora-admin --config config.toml mailbox repair-hierarchy --email anna@example.com --apply
```

`repair-hierarchy` moves a folder under the parent its name names, creating a missing parent; a case only the user can decide is listed as `MANUAL` and left for `mailbox rename`. `repair-unseen` and `repair-references` print an id to resume from with `--start-after` if they are interrupted. Details are in [ADMIN_CLI.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_CLI.md#6-mailbox).

### Restore deleted messages

When a user deletes and expunges messages, Sora keeps them for the grace period. First look at what is there:

```sh
sora-admin --config config.toml messages list-deleted --email anna@example.com --mailbox INBOX --since 2026-11-10
```

Then restore by folder, by time, or by the IDs in the first column:

```sh
sora-admin --config config.toml messages restore --email anna@example.com --mailbox INBOX --since 2026-11-10
sora-admin --config config.toml messages restore --email anna@example.com --ids 81234,81240 --confirm
```

Without `--confirm` it shows what it will restore and asks `yes/no`. Dates are `YYYY-MM-DD` (midnight UTC) or a full RFC 3339 time. Restored messages go back to their folders (a folder that no longer exists is created again) and get new UIDs, so mail clients see them as new arrivals. A large restore runs in chunks; if it stops, run the same command again and it continues without duplicates.

## Sieve filters

```sh
sora-admin --config config.toml sieve list --email anna@example.com
sora-admin --config config.toml sieve put --email anna@example.com --name main --file main.sieve
sora-admin --config config.toml sieve activate --email anna@example.com --name main
sora-admin --config config.toml sieve show --email anna@example.com --name main
```

`put` checks that the script compiles with your `[sieve] enabled_extensions` and is at most 64 KB. A new script is inactive until you `activate` it; only one script is active at a time. `deactivate` turns Sieve off for the account, and `delete` removes a script without asking, even the active one. Users can manage the same scripts over ManageSieve. See [Sieve and Vacation](Sieve-and-Vacation).

## Shared folders

When shared mailboxes are enabled, you can grant rights on a shared folder:

```sh
sora-admin --config config.toml acl grant --email owner@example.com --mailbox "Shared/Sales" \
  --user bob@example.com --rights lrswi
sora-admin --config config.toml acl list --email owner@example.com --mailbox "Shared/Sales"
sora-admin --config config.toml acl revoke --email owner@example.com --mailbox "Shared/Sales" --user bob@example.com
```

`grant` replaces the rights the user had. The grantee must be in the owner's domain. The rights letters are explained in [Shared Mailboxes](Shared-Mailboxes).

## Users and connections

### Kick a user's connections

```sh
sora-admin --config config.toml connections kick --user anna@example.com
sora-admin --config config.toml connections kick --user anna@example.com --protocol IMAP -y
```

The Admin API broadcasts the kick to every node of the cluster, which closes the user's proxied sessions. It asks `(y/N)` unless you add `-y`. The user can log in again straight away, so change the password first if that is the point. The Admin API answering must track connections: it must run on a node with IMAP, POP3 or ManageSieve servers, or with proxies in a cluster; see [Clustering](Clustering).

### See who is connected

```sh
sora-admin --config config.toml connections list
sora-admin --config config.toml connections list --domain example.com
sora-admin --config config.toml stats connection --user anna@example.com
```

### See blocked IP addresses

```sh
sora-admin --config config.toml stats blocked
sora-admin --config config.toml stats blocked --protocol imap_proxy
```

This lists IPs and IP-plus-username pairs that authentication rate limiting has blocked, with the time left. See [Security Features](Security-Features).

### Pin a user to a backend

On a proxy setup, you can send a user to a particular backend:

```sh
sora-admin --config config.toml affinity set --user anna@example.com --protocol imap --backend 10.0.0.21:993
sora-admin --config config.toml affinity get --user anna@example.com --protocol imap
sora-admin --config config.toml affinity delete --user anna@example.com --protocol imap
```

`affinity list` shows the pins the Admin API's node holds, optionally only one `--protocol` or `--backend`. These commands call the Admin API set in `[admin_cli]`. See [Proxy and Routing](Proxy-and-Routing).

## Backends and health

### Take a backend out of service

Before you stop a backend, put it in maintenance. Proxies stop sending it new traffic, and it finishes uploading the mail that only its own disk holds:

```sh
sora-admin --config config.toml backends maintenance on --host storage2.example.com \
  --reason "disk swap" --wait
```

`--host` is the host as the proxies know it, without a port. If the backend's `[uploader] instance_id` is not its host name, add `--instance`. `--wait` returns when nothing is pending and the backend reports no open sessions. Then stop it, do the work, start it, and:

```sh
sora-admin --config config.toml backends maintenance off --host storage2.example.com
```

`backends status` shows every backend in maintenance and what it is still waiting for. The full procedure is in [Proxy and Routing](Proxy-and-Routing).

### Check health

```sh
sora-admin --config config.toml health status
sora-admin --config config.toml health status --component database --detailed
sora-admin --config config.toml health status --backends
```

The first two read the health that servers record in the database. `--backends` asks the Admin API for the proxies' view of their backends. See [Monitoring](Monitoring).

## Storage and S3

### Check an object in S3

When a message cannot be fetched, check its body in S3 by content hash and the address it is stored under:

```sh
sora-admin --config config.toml verify hash --email anna@example.com --hash 31feeacf2ac9...402b --details
```

It checks that the object exists, downloads and decrypts it, and compares its BLAKE3 hash. `--details` lists the messages that use it. `--skip-db` works without a database, `--download PATH` saves the raw object for a closer look, and `--download-decrypted PATH` saves the readable message.

### Compare an account with S3

```sh
sora-admin --config config.toml verify s3 --email anna@example.com --show-missing
```

This lists messages whose object is missing and objects that no message uses. `--deep` also downloads every body and checks it. `--fix-orphaned` deletes the unused objects; it leaves alone the objects of deleted messages, which can still be restored. The command exits `0` even when it finds problems, so read the summary.

### Mail imported by an older sora-admin

Older versions of `import maildir` stored bodies under their SHA-256 digest instead of BLAKE3. `verify s3 --deep` and `verify hash` point these out. Move them with:

```sh
sora-admin --config config.toml import rekey --email anna@example.com --dry-run
sora-admin --config config.toml import rekey --email anna@example.com
```

See [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md#14-import-rekey).

### Body deletions that did not finish

If Sora lost track of an S3 delete (for example the database connection dropped mid-way), it keeps a deletion intent and will not store that body again until you look at it:

```sh
sora-admin --config config.toml verify body-deletions
```

The listing changes nothing. Clearing an intent with `--reconcile` needs the hash and operation id from the listing and your confirmation (`--storage-drained`) that the old requests can no longer arrive; follow [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion).

### Stuck uploads

```sh
sora-admin --config config.toml uploader status
sora-admin --config config.toml uploader resolve --dry-run
```

`status` shows the upload queue and the uploads that ran out of attempts. `resolve` repairs those whose object is in S3, retries those whose file is still in this host's spool, and deletes the rows of messages whose body is lost. It skips what it cannot prove lost, such as an upload owned by another host or a spool it cannot read. Run it on the backend that owns the uploads, with its config file, and always read the dry run first. [Mail Storage](Mail-Storage) explains the upload path.

### The local cache

```sh
sora-admin --config config.toml cache stats
sora-admin --config config.toml cache metrics
sora-admin --config config.toml cache purge --confirm
```

`stats` and `purge` act on `[local_cache] path` on the host where you run them and need no database. A purge is safe: bodies are fetched from S3 again.

## Queues and certificates

### The relay queue

Redirects and vacation replies wait in a disk queue on the node that made them:

```sh
sora-admin --config config.toml relay stats
sora-admin --config config.toml relay list --queue failed
sora-admin --config config.toml relay requeue --id all --confirm
```

See [Relay and Spam Training](Relay-and-Spam-Training).

### Let's Encrypt certificates

```sh
sora-admin --config config.toml tls list --details
sora-admin --config config.toml tls cache
sora-admin --config config.toml tls clean --dry-run
```

`tls cache` copies the certificates from S3 to this node's local directory, for example on a new node. To delete a domain's certificates, use `tls delete --domain`; to delete one key, use `tls delete --key` with the full key from `tls list --details`. A delete leaves a deletion barrier in S3 so no node can put the certificate back; servers drop their copies at their next sync but keep serving one they hold in memory until they restart. `tls clean` removes expired certificates. Upgrade every server and `sora-admin` before you use `delete` or `clean`. See [Let's Encrypt setup](Setup-Lets-Encrypt) and [ADMIN_CLI.md](https://github.com/migadu/sora/blob/main/docs/ADMIN_CLI.md#21-tls).

## Config and database

### Check the config file

```sh
sora-admin --config config.toml config validate
sora-admin --config config.toml config dump --format json
```

`validate` runs the checks the server makes before it starts, reports every problem as `[FAIL]` and every start-up warning as `[WARN]`, and exits `1` on errors. It connects to nothing, so it does not prove that the database or S3 can be reached. `dump` prints the configuration with defaults applied and secrets masked. See [Configuration Overview](Configuration-Overview).

### Database migrations

```sh
sora-admin --config config.toml migrate version
sora-admin --config config.toml migrate up
```

`version` is safe while servers run. Stop the servers before `up`, `down` or `force`. `down` drops schema objects and their data, without asking; it never reverts the first migration and refuses a dirty database. See [Upgrades and Migrations](Upgrades-and-Migrations).

## Moving mail in and out

```sh
sora-admin --config config.toml import maildir --email anna@example.com \
  --maildir-path /var/vmail/example.com/anna/Maildir --dovecot --incremental
sora-admin --config config.toml export maildir --email anna@example.com \
  --maildir-path /var/backup/anna/Maildir
```

The step-by-step migration is in [Migrate from Dovecot](Setup-Migrate-from-Dovecot), and every flag in [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `ERROR: --config flag is required` | No `--config`, or written as `-config`. | Use `--config PATH`, with two dashes. |
| `admin_cli.addr not configured in config.toml` | An Admin API command without `[admin_cli]`. | Add `[admin_cli] addr` and `api_key`. |
| `Connection tracking not available (requires cluster mode)` | The Admin API node does not track connections. | Point `[admin_cli] addr` at an Admin API on a node with IMAP, POP3 or ManageSieve servers, or with proxies in a cluster. |
| `password hash cannot be verified` | The `--password-hash` is in a scheme Sora cannot check, or is malformed. | Use a supported scheme, or set a password with `--password`. |
| `S3 message-body deletion is paused` | A purge or delete command, and `[s3] body_deletion_protocol` is not `"global-hash-v1"`. | Finish the upgrade steps in [OPERATIONS.md](https://github.com/migadu/sora/blob/main/docs/OPERATIONS.md#16-message-body-deletion), then set it. |
| `cannot change the primary identity to a different domain` | The account has mail stored under the current domain. | Keep the primary in the same domain. |
