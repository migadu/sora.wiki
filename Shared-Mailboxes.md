This page explains folder sharing in Sora: what a shared mailbox is, how to turn sharing on, how shared folders are created and named, the access rights and how to grant them, and what users see. Sharing is a supported feature and is **off by default**. The page is for operators who decide whether to offer it and for the people who support users of it. The full reference, with every command answer, is [SHARED_MAILBOXES.md](https://github.com/migadu/sora/blob/main/docs/SHARED_MAILBOXES.md). The settings are on [Sieve, Relay and Sharing configuration](Config-Sieve-Relay-and-Sharing#shared_mailboxes).

## What a shared mailbox is

A shared mailbox is an IMAP folder that several users of one domain can open, such as a team inbox or a common archive. In Sora:

- Each shared mailbox has one **owner** account. Its messages are stored under that account.
- It lives under a common prefix, `Shared/` by default: `Shared/Sales`, `Shared/Support/Tickets`. Everyone who may see it sees it under that same name.
- Its **access control list** (ACL, RFC 4314) lists who may do what, as a set of one-letter rights per user.
- The owner always has every right.
- Sharing never crosses domains: a folder owned by `owner@example.com` can be shared with `bob@example.com`, never with `eve@example.net`.
- Only folders under the prefix can be shared. Users cannot share their personal folders, and Sora has no "other users" namespace.

Mail clients that understand IMAP namespaces show the shared folders in their own section. Clients that do not still list them as ordinary folders named `Shared/...`.

## Turning sharing on

Add this to the configuration of every IMAP backend and restart:

```toml
[shared_mailboxes]
enabled = true
namespace_prefix = "Shared/"
```

A reload (`SIGHUP`) does not apply changes to this section; Sora logs that a restart is needed.

**Check for existing folders first.** The prefix is matched without regard to case. If users already have folders called `Shared` or `shared/Something`, those fall inside the namespace without being shared: a personal folder named exactly `Shared` can no longer be opened, and personal folders under it can only be renamed out. Count them with:

```sql
SELECT count(*), count(DISTINCT account_id) FROM mailboxes
 WHERE deleted_at IS NULL AND NOT COALESCE(is_shared, FALSE)
   AND (LOWER(name) = 'shared' OR LOWER(name) LIKE 'shared/%');
```

If there are many, choose another prefix, such as `Team/` or `#shared/`. Only the root and the names under the prefix are in the namespace: with `Shared/`, a folder called `SharedNotes` stays personal. The prefix must be a folder name followed by `/`, and must not be `INBOX/`; Sora refuses to start otherwise.

Turning sharing off later does not delete anything. Existing shared folders and their rights keep working for the users who have them; new folders under the prefix become ordinary personal folders.

## Creating a shared mailbox

The usual way is for an operator to create it for an owner:

```sh
sora-admin mailbox create --config /etc/sora/config.toml \
  --email owner@example.com --mailbox "Shared/Sales"
```

Pick an owner account that will stay: the messages belong to it. Missing parent folders are created too. This works whatever `allow_user_create` says, as long as the config file you pass has sharing enabled.

If you want users to create their own shared folders, set `allow_user_create = true`. A user who runs `CREATE Shared/Projects` in their mail client then becomes its owner. With the default `false`, users get `NO [NOPERM] Only administrators can create shared mailboxes`.

Either way, users with the create right (`k`) on a shared folder may create folders below it. Those subfolders belong to the owner of the folder above, and they start with a copy of its rights. Later changes to the parent's rights do not flow down to existing subfolders.

The namespace root itself (`Shared`) is only a container. It cannot be created on its own, opened, asked for `STATUS`, or hold messages; folder lists always mark it `\Noselect`.

Other ways folders appear:

- `sora-admin import maildir` imports a folder under the prefix as a shared folder the account owns.
- The User API never creates shared folders; it answers `403`.
- Restoring a deleted shared folder (`sora-admin messages restore` or the Admin API) brings it back as a shared folder with **owner-only rights**. Grant the other users access again afterwards.
- A folder can never be renamed into or out of the shared namespace, and neither can any folder below it.

## The rights

| Right | Lets the user |
|---|---|
| `l` | see the folder in the folder list |
| `r` | open it, read and search messages, copy them out |
| `s` | mark messages read or unread |
| `w` | set other flags and keywords (`\Flagged`, `\Answered`, tags) |
| `i` | add messages: save, copy or move into it, file into it with Sieve |
| `p` | nothing in Sora (stored and shown only) |
| `k` | create subfolders |
| `x` | delete or rename the folder |
| `t` | mark messages deleted (with `e`, also move them out) |
| `e` | expunge deleted messages (with `t`, also move them out) |
| `a` | manage the folder's rights |

Common combinations:

| Purpose | Rights |
|---|---|
| Read only, without changing read state for others | `lr` |
| Read and mark read | `lrs` |
| Work the folder like your own, without managing access | `lrswite` |
| Also create subfolders | `lrswitek` |
| Co-owner (can also manage access) | `lrswipkxtea` |

A user's rights are their own entry plus the `anyone` entry, if they are in the owner's domain.

## Granting access

### From a mail client

Clients that support the IMAP ACL extension (and their sharing dialogs) send `SETACL`. Anyone with the `a` right, including the owner, can manage access:

```text
a1 SETACL "Shared/Sales" bob@example.com lrswi
a2 GETACL "Shared/Sales"
a3 DELETEACL "Shared/Sales" bob@example.com
```

`SETACL` can also add (`+t`) or remove (`-t`) single rights. The user may be named by any of their addresses; Sora stores and shows the entry under their primary address.

### With sora-admin

```sh
sora-admin acl grant --config /etc/sora/config.toml \
  --email owner@example.com --mailbox "Shared/Sales" \
  --user bob@example.com --rights lrswi
sora-admin acl list --config /etc/sora/config.toml \
  --email owner@example.com --mailbox "Shared/Sales"
sora-admin acl revoke --config /etc/sora/config.toml \
  --email owner@example.com --mailbox "Shared/Sales" --user bob@example.com
```

`--email` is always the owner. `grant` replaces the user's rights. More on [Admin Tool](Admin-Tool).

### With the Admin API

`POST /admin/mailboxes/acl/grant`, `POST /admin/mailboxes/acl/revoke` and `GET /admin/mailboxes/acl?owner=...&mailbox=...`. See [Admin API](Admin-API).

### When a grant is refused

| Message | Why |
|---|---|
| `Only mailboxes in the shared namespace can be shared` | The folder is a personal folder. |
| `Mailboxes can only be shared with users in the same domain` | The user's primary address is in another domain. An alias in the right domain is not enough. |
| `The mailbox owner always holds every right` | You tried to change the owner's rights. |
| `Sharing with "anyone" is disabled on this server` | `allow_anyone_identifier` is `false`. |
| `user '...' does not exist` | No such user in the owner's domain. |

Taking rights away always works, even from a user who has since moved domain or been deleted.

## Sharing with the whole domain: "anyone"

The identifier `anyone` means every user whose primary address is in the owner's domain. It is handy for folders the whole company should read:

```sh
sora-admin acl grant --config /etc/sora/config.toml \
  --email owner@example.com --mailbox "Shared/Announcements" \
  --identifier anyone --rights lr
```

Granting rights to `anyone` needs `allow_anyone_identifier = true`. It is off by default because one grant then reaches every user of the domain. If you turn it off again, grants made earlier keep working until you remove them.

## What users should know

- **Flags are shared.** Sora keeps one set of flags per message, not one per user. When Bob reads a message in `Shared/Sales`, it is read for everyone. Give `lr` without `s` to users who should look without changing that.
- **A user without write rights sees the folder read-only.** When a user holds none of `i`, `e`, `s`, `t` and `w`, the folder opens read-only, and the client is told which flags it may change.
- **A user with `l` but not `r`** sees the folder in the list, but cannot open it; clients that ask for folder status with the list see it marked `\Noselect`.
- **Moving a message out** of a shared folder needs `t` and `e` on it, and `i` on the destination.
- **Their own folder wins.** If a user has a personal folder with the same name as a shared one they can see, they see their own.
- **Sieve can file into shared folders.** A user's filter can do `fileinto "Shared/Sales"` if the user has `i` there. Without it, the message goes to their INBOX. With `:create`, an existing shared folder is filed into the same way. See [Sieve and Vacation](Sieve-and-Vacation).
- **Search works** in shared folders for users with `r`.
- **Spam training** follows the `\Junk` and `\Trash` folder attributes, not names, so a folder called `Shared/Junk` does not train. See [Relay and Spam Training](Relay-and-Spam-Training).

## Storage and accounting

Messages in a shared folder belong to the owner, whoever put them there. Their bodies are stored in S3 under the owner's account, and they count in the owner's message totals in `sora-admin` and the Admin API. Sora has no storage quota. See [Mail Storage](Mail-Storage).

A `COPY` or `MOVE` between folders of different owners (into or out of a shared folder) may carry at most 1,000 distinct message bodies at once (copies of the same message count once). A larger one is refused with `NO [LIMIT] ...`, and nothing is copied; select fewer messages and repeat.

## Questions to settle before you offer sharing

- **Who creates shared folders?** Keep `allow_user_create = false` if you want to decide which shared folders exist, and create them with `sora-admin`.
- **Which account owns them?** When an account is deleted and purged, the shared folders it owns go with it, messages included. Use a dedicated account per team or per domain, so that a person leaving does not take the folder with them.
- **Do you want domain-wide sharing?** Leave `allow_anyone_identifier = false` unless you need it.
- **Which prefix?** Check for existing folders first.
