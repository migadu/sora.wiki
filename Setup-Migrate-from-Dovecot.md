This page walks you through moving users from a Dovecot server with maildir storage to Sora: creating the accounts, copying folders, messages, flags, keywords, UIDs, subscriptions and Sieve scripts, checking the result, and switching delivery and clients over with as little disruption as possible. It is for operators who run the migration. Every flag of the importer, and exactly what it stores, is in [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md); the rest of the admin tool is on [Admin Tool](Admin-Tool).

## What you get

At the end:

- Each user has a Sora account with the same addresses and, where the password hashes can be carried over, the same passwords.
- Every folder and message from the user's maildir is in Sora, with its read, answered, flagged, draft and deleted state and its custom keywords (for example Thunderbird tags).
- Every folder keeps its Dovecot UIDVALIDITY and every message its Dovecot UID. IMAP clients that already know the mailbox see the same mailbox and do not download everything again.
- Subscriptions and the user's active Sieve script are in Sora.
- Your MTA delivers to Sora over LMTP, clients connect to Sora, and Dovecot is retired.

What does not come over:

- Changes made in Dovecot after the last import pass for a user (new flags, deletions, moves).
- Dovecot global scripts (`sieve_before`, `sieve_after`), and inactive personal Sieve scripts unless you add them yourself.
- Dovecot ACLs and shared folders, quota settings, and the record of who already got a vacation reply.

```mermaid
flowchart LR
    A[Create accounts] --> B[First pass<br/>Dovecot still live]
    B --> C[Catch-up passes<br/>--incremental]
    C --> D[Stop Dovecot<br/>delivery and logins]
    D --> E[Final pass<br/>--incremental]
    E --> F[Switch MTA and<br/>clients to Sora]
```

## Before you start

- **A working Sora installation** with PostgreSQL, S3 and the schema migrations applied. See [Single Server setup](Setup-Single-Server) or [Proxy and Backends setup](Setup-Proxy-and-Backends).
- **A migration host** that can read the Dovecot maildirs and reach PostgreSQL and S3. This can be the Dovecot server itself. It needs the `sora-admin` binary of the same version as your Sora servers.
- **Write access to each maildir.** The importer writes a small SQLite file, `sora-maildir.db`, into every maildir it reads, even in a dry run. If you must not touch the Dovecot files, import from a copy (for example an `rsync` of the mail directory).
- **Who runs the import.** The importer protects itself against a mail user who changes their maildir while a privileged import runs: it follows a symbolic link on the way to the maildir only when root, you, or the owner of the target made it, and it reads files that not everyone may read only from directories their owner controls. On macOS, the BSDs and Linux with `fs.protected_hardlinks = 0`, it also keeps `sora-maildir.db` only in a directory that belongs to you and that no other user can write in or rename. The simplest setup is to run `sora-admin` as the mail user that owns the maildirs, or as root on a Linux host with the default `fs.protected_hardlinks = 1`. The full rules are in [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md#links-and-file-ownership).
- **Maildir storage.** Find out how Dovecot stores mail. On Dovecot 2.3 and older:

  ```sh
  doveconf mail_location
  ```

  `maildir:~/Maildir` (Maildir++, folders like `.Sent` and `.Work.2024`) is what the importer reads. Nested folder directories (Dovecot's `LAYOUT=fs`) work too. `mdbox` and `sdbox` are not maildir: convert them with Dovecot's own tools first.
- **Compression.** If Dovecot compresses mail (the `zlib` plugin, or `mail_compress` in Dovecot 2.4), gzip, bzip2, zstd and Dovecot's own lz4 files are read and decompressed. xz files and files in the standard LZ4 frame format are refused; decompress them before importing.
- **Password hashes.** Sora can check Dovecot hashes in these schemes: `{BLF-CRYPT}`, `{CRYPT}` with bcrypt data, `{SSHA512}` (also `.b64`, `.HEX`) and `{SHA512}` (also `.b64`, `.HEX`), and bare bcrypt (`$2y$...`). Users with other schemes, such as `{SHA512-CRYPT}`, `{ARGON2ID}` or `{PLAIN}`, need a new password. See [Authentication](Authentication).
- **Message size.** Messages larger than `[admin_cli] import_message_limit` are not imported. Unset, the limit is your IMAP server's `append_limit` (25 MB by default), or 50 MB when the config file has no IMAP server. Raise it for the migration if users have larger mail.
- **A cut-over window.** For the final pass, each user's maildir must stop changing for a few minutes: no delivery, no IMAP or POP3 sessions on Dovecot.

## Step 1: Prepare a config file for the migration

Use a copy of your Sora config file on the migration host, so that `[database]`, `[s3]` (including `encrypt` and `encryption_key`) and `[sieve]` match the servers exactly. Add the import settings:

```toml
# /etc/sora/migrate.toml: a copy of the server config, plus:

[admin_cli]
import_message_limit = "100mb"

[cleanup]
# Optional: only messages sent in the last 180 days become body-searchable.
# Older mail is imported in full and its headers stay searchable.
fts_retention = "180d"
```

`fts_retention` here should match the servers' value, if they set one; the importer uses it as the default for `--fts-retention`. [Search](Search) explains what it costs to index everything.

If you run [named backend pools](Setup-Backend-Pools) with separate databases, use the config file of a backend in the user's pool.

Check the file:

```sh
sora-admin --config /etc/sora/migrate.toml config validate
```

## Step 2: Create the accounts

The importer only fills existing accounts. Create each user with its primary address, and carry the password hash over when Dovecot's scheme is one Sora checks:

```sh
sora-admin --config /etc/sora/migrate.toml accounts create \
  --email anna@example.com --password-hash '{BLF-CRYPT}$2y$05$...'
```

Single quotes keep the shell from expanding the `$` signs. For many users, export `address hash` pairs from your user database and loop over them:

```sh
while read -r email hash; do
  sora-admin --config /etc/sora/migrate.toml accounts create --email "$email" --password-hash "$hash"
done < users.txt
```

The tool checks the hash first. If it is in a scheme Sora cannot verify, or malformed, the command fails with `password hash cannot be verified` and no account is created; create that user with `--password` instead and tell them the new password.

Add aliases, each with its own hash or password:

```sh
sora-admin --config /etc/sora/migrate.toml credentials add --primary anna@example.com \
  --email a.smith@example.com --password-hash '{BLF-CRYPT}$2y$05$...'
```

## Step 3: Try one user with a dry run

Point the importer at the root of the user's maildir, the directory whose `cur/` and `new/` hold the INBOX:

```sh
sora-admin --config /etc/sora/migrate.toml import maildir \
  --email anna@example.com \
  --maildir-path /var/vmail/example.com/anna/Maildir \
  --dovecot --sieve /var/vmail/example.com/anna/.dovecot.sieve \
  --dry-run
```

- `--email`: use the primary address. Message bodies are stored in S3 under the address you give.
- `--dovecot` reads `dovecot-keywords`, `subscriptions` and `dovecot-uidlist`, and keeps UIDs.
- `--sieve` is the user's active script. With Pigeonhole's defaults that is `~/.dovecot.sieve`, a symlink into `~/sieve/`. A missing file is ignored.

The dry run lists every message as `IMPORT` or `SKIP` per folder and ends with a summary. It changes nothing in the account: it uploads nothing and creates no messages, folders or subscriptions. It only writes `sora-maildir.db` into the maildir.

Look at the folder names in the output. Dovecot folder names are mapped like this: `.Work.2024` becomes `Work/2024`, modified UTF-7 such as `R&AOk-pertoire` becomes `Répertoire`, and the folders named `Sent Items`, `Sent Mail`, `Deleted Items`, `Deleted`, `Spam` and `Archives` (and the like) become Sora's `Sent`, `Trash`, `Junk` and `Archive`. The full list is in [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md#3-the-maildir-layout-sora-reads).

## Step 4: First pass, while Dovecot is still live

Run the same command without `--dry-run`:

```sh
sora-admin --config /etc/sora/migrate.toml import maildir \
  --email anna@example.com \
  --maildir-path /var/vmail/example.com/anna/Maildir \
  --dovecot --sieve /var/vmail/example.com/anna/.dovecot.sieve
```

This is the long pass: every message is read, uploaded to S3 and inserted. Users keep working on Dovecot meanwhile. The run ends with a summary:

```
Import Summary:
  Total messages:    ...
  Imported:          ...
  Skipped:           ...
  Failed:            ...
  Sieve script:      imported and activated as "imported"
```

If anything failed, it lists each file with the reason and exits with status `1`. Fix the cause (see [Common problems](#common-problems)) and run again with `--incremental`; only what is not yet imported is processed.

For many users, loop over them. Imports for different users can run at the same time:

```sh
while read -r email dir; do
  sora-admin --config /etc/sora/migrate.toml import maildir --email "$email" \
    --maildir-path "$dir/Maildir" --dovecot --sieve "$dir/.dovecot.sieve" \
    || echo "$email" >> failed-users.txt
done < mailboxes.txt
```

Use `--jobs` and `--batch-size` to go faster on a fast network, or lower them (or add `--delay 200ms`) to spare the database and S3. Ctrl+C stops an import safely: what was stored stays stored, and the next `--incremental` run continues.

## Step 5: Check the imported user

Compare the Sora account with the maildir:

```sh
sora-admin --config /etc/sora/migrate.toml accounts show --email anna@example.com
sora-admin --config /etc/sora/migrate.toml mailbox list --email anna@example.com --subscribed
sora-admin --config /etc/sora/migrate.toml sieve list --email anna@example.com
sora-admin --config /etc/sora/migrate.toml verify s3 --email anna@example.com
```

If the user had other Sieve scripts in `~/sieve/`, add them with `sieve put` (they stay inactive).

If some of this mail was imported earlier with an older `sora-admin`, `verify s3 --deep` reports bodies stored under their SHA-256 digest. Move them to the normal key with `sora-admin import rekey --email ...` (see [IMPORT_EXPORT.md](https://github.com/migadu/sora/blob/main/docs/IMPORT_EXPORT.md#14-import-rekey)) before you import again.

## Step 6: Catch-up passes

Between the first pass and the cut-over, run passes with `--incremental`. Each pass still reads and hashes every file, but only uploads and inserts the new ones:

```sh
sora-admin --config /etc/sora/migrate.toml import maildir --email anna@example.com \
  --maildir-path /var/vmail/example.com/anna/Maildir --dovecot --incremental
```

Keep the time between the first pass and the cut-over short. Later passes bring in new messages, but they do not carry over changes to messages already imported:

- flags changed on Dovecot after the first pass stay as they were at the first pass;
- messages deleted on Dovecot stay in Sora;
- messages moved to another folder on Dovecot end up in both folders in Sora.

## Step 7: Cut over

Do this per user, per domain, or all at once:

1. **Stop delivery to Dovecot.** Have the MTA hold or defer mail for these users, for example by pausing the LMTP transport to Dovecot, so nothing new lands in the maildirs.
2. **Stop access to Dovecot.** Stop Dovecot's IMAP and POP3, or block these users from logging in, so no flags change and nothing moves.
3. **Final pass.**

   ```sh
   sora-admin --config /etc/sora/migrate.toml import maildir --email anna@example.com \
     --maildir-path /var/vmail/example.com/anna/Maildir --dovecot --incremental --cleanup-db
   ```

   `--cleanup-db` removes the `sora-maildir.db` file once the pass completes without errors. After a failed or interrupted pass the file stays, so you can run the same command again.
4. **Deliver to Sora.** Point the MTA's LMTP transport at Sora and release the held mail. See [Postfix Delivery setup](Setup-Postfix-Delivery).
5. **Move the clients.** Point the IMAP, POP3 and ManageSieve host names, or your load balancer, at Sora.

Do the final pass before Sora receives any mail for the user. Sora gives new mail the UIDs that follow Dovecot's last one. A Dovecot message imported after that may want a UID Sora has already used; it is then not imported and is reported as `preserved UID already in use in the target mailbox`.

## Step 8: After the cut-over

Do not run the importer again for users who are working on Sora: Dovecot messages could clash with UIDs Sora has handed out. Keep the old maildirs read-only for a while in case you need to look something up, then remove them.

## Check that it works

Log in over IMAP and compare UIDVALIDITY with Dovecot's. The `V` number in the first line of the folder's `dovecot-uidlist` is the UIDVALIDITY Dovecot used:

```sh
head -1 /var/vmail/example.com/anna/Maildir/dovecot-uidlist
openssl s_client -connect mail.example.com:993 -quiet
```

In the IMAP session, type:

```
a LOGIN anna@example.com S3cret-pass
b SELECT INBOX
c LOGOUT
```

The `SELECT` answer should show `[UIDVALIDITY ...]` with the same number, and an `EXISTS` count that matches the INBOX. Then:

- open the account in a mail client that had it cached on Dovecot: it should not download every message again;
- check that a few tagged messages show their tags, and that read and flagged state look right;
- send a test message through your MTA and see it arrive in Sora;
- check the user's filter in ManageSieve or with `sora-admin sieve show`.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `path '...' is not a valid maildir root` | `--maildir-path` points at the user's home or the domain directory. | Point it at the directory that has `cur/` and `new/`; the error suggests one. |
| `account not found for ...` | The account does not exist in Sora. | Create it first (step 2). |
| An error about `sora-maildir.db`, such as `failed to create messages table` | The user running `sora-admin` cannot write to the maildir. | Run as a user with write access, or import from a copy. |
| `message too large` in the failed list | Larger than `[admin_cli] import_message_limit`. | Raise the limit and run again with `--incremental`. |
| `xz-compressed maildir file is not supported` or `lz4-compressed maildir file is not supported` | The files are xz, or in the standard LZ4 frame format (not Dovecot's lz4). | Decompress those files, then run again with `--incremental`. |
| `refusing ...: ... is a symbolic link ...` | A link on the way to `--maildir-path` (or `--sieve`) was made by a user the importer does not trust for it. | Pass the directory the link leads to instead. |
| `refusing to keep the maildir database in ...` | On this system another user could plant links next to `sora-maildir.db`. | Run as the maildir's owner, or import a copy that belongs to you. |
| `preserved UID already in use in the target mailbox` | Sora already used that UID, usually for mail delivered after cut-over. | Import those files without `--dovecot` and `--preserve-uids` so they get new UIDs; list them with `--paths-file` and use `--incremental`. |
| Log line `Mailbox not empty and UIDVALIDITY mismatch` | The folder already had messages in Sora before the import. | Its messages get new UIDs and clients resynchronise that folder. Import before Sora receives mail. |
| Sieve script `imported-invalid`, inactive | The script does not compile with Sora's enabled extensions. | Fix it with `sora-admin sieve put` or over ManageSieve and activate it. See [Sieve and Vacation](Sieve-and-Vacation). |
| `password hash cannot be verified` when creating an account | The Dovecot hash scheme is not one Sora checks. | Create the account with `--password` and give the user the new password. |
