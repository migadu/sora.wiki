This page explains how searching mail works in Sora, what your users can and cannot find, what search costs your database, and the limits and settings that keep it in check. It is for operators who run Sora and want to answer "why did my search not find this?" or "why is search slow?". The full reference, with every limit and query shape, is [SEARCH.md](https://github.com/migadu/sora/blob/main/docs/SEARCH.md).

## The short version

- Every search runs in PostgreSQL. Sora never reads message bodies from S3 to answer a search.
- Headers are searched in columns Sora fills when a message arrives: Subject, the From, To and Cc addresses, Message-ID, In-Reply-To and References.
- Bodies are searched by word, through a full-text index that a background worker builds a few seconds after delivery.
- The body index is the only copy of the body's words in the database. Back it up. It cannot be rebuilt.
- Expensive searches are rate limited per account (60 per minute by default). Cheap ones, such as "show unread", are free.

## What users can search

| What the client asks for | What Sora compares | How |
|---|---|---|
| Subject | The decoded Subject (first 600 bytes) | The term appears anywhere in it, ignoring case. |
| From, To, Cc | Every From, To or Cc address and its display name | The term appears anywhere in one of them, ignoring case. |
| Bcc, Reply-To, Sender | Every address and display name of that header | The term appears anywhere in one of them, ignoring case. |
| Message-ID | The Message-ID | A whole `<id@example.com>` matches exactly, ignoring case; any other term matches anywhere in the field. |
| In-Reply-To, References | The stored message IDs | The term appears anywhere, ignoring case. `<` and `>` are optional. |
| A header with an empty term (`HEADER Subject ""`) | Whether the message has that header | Matches messages that have the header, even an empty one. |
| Any other header (`List-Id`, `X-...`) | Nothing | Never matches. |
| Body | The body's words | All words of the term appear in the body, in any order. |
| Text (header or body) | Body words, or Subject / From / To / Cc | Either matches. |
| Sent date (SENTON, SENTSINCE, SENTBEFORE) | The `Date:` header's day, in the header's own time zone | A message without a usable `Date:` header never matches. |
| Flags, keywords, arrival dates, sizes, UIDs | Indexed columns | Cheap and exact. |

Two of these surprise users most often:

- **Very long recipient lists are cut.** Sora keeps about 1300 bytes of From, To and Cc names and addresses per message, so the addresses at the end of a huge list cannot be found.
- **Body search matches whole words.** "report" does not find "reports" or "reporting". There is no stemming and no prefix matching. Word order does not matter: "quarterly report" finds a body with both words anywhere.

The User API search (`GET /user/mailboxes/{name}/search?q=...`) works like IMAP TEXT and returns the newest 100 matches. See [User API](User-API).

## How body search works

```mermaid
flowchart LR
    A[Message arrives] --> B[Sora extracts plain text<br/>and stages it]
    B --> C[(messages_fts_v2<br/>text, no vector yet)]
    C --> D[FTS worker,<br/>every 30 seconds]
    D --> E[(vector stored,<br/>text cleared)]
    E --> F[BODY and TEXT searches]
```

1. **Extract.** When a message is delivered (LMTP, IMAP APPEND, the Admin API, or an import), Sora takes the first plain-text part, after Sieve has run. If there is none, it converts the first HTML part to text. Attachments, attached messages and encrypted parts are not indexed, and a damaged part does not stop Sora from reading the parts after it. Only the first 64 KB of text are kept. The exact rules are in [SEARCH.md, section 3](https://github.com/migadu/sora/blob/main/docs/SEARCH.md#3-body-search).
2. **Stage.** Sora writes that text into the table `messages_fts_v2`, in the same transaction as the message. This is cheap and never makes delivery fail: if it goes wrong, the message is delivered but is not searchable by body.
3. **Index.** A background worker on every backend node turns staged text into a PostgreSQL `tsvector`, a list of words, and then deletes the text. It runs every 30 seconds. Several nodes share the queue safely.
4. **Share.** A newsletter sent to a thousand of your accounts is turned into words once. The worker copies the result to the other 999 accounts.

New mail is normally searchable by body within 30 seconds. Until then, header searches find it but body searches do not.

The worker drops "words" longer than 100 characters (mostly base64 and hex junk), and uses PostgreSQL's `simple` configuration: words are lowercased, nothing else.

Each account has its own copy of the index for the bodies it holds. That is what lets PostgreSQL search only one account's mail instead of everyone's. In a shared folder, the folder's owner's index is used, so every user allowed to read the folder can search it.

## Messages body search cannot find

Some messages have no body index entry, and that is normal:

- the message had no text (only an attachment);
- it was older than your `fts_retention` when it arrived, or its entry was pruned later;
- its text could not be parsed by PostgreSQL (rare; logged as `FTS: failed to index content_hash, marking poison`);
- the worker has not reached it yet.

For these messages, a body search does not match, "NOT body x" does match, and a TEXT search can still match on the headers. No error is raised anywhere: users get fewer results. That is why the queue metric below matters.

## The body index is data, not a cache

Sora deletes the staged text the moment it has computed the words. After that, the words in `messages_fts_v2` are the only copy in the database. To rebuild them, every body would have to be downloaded from S3 and parsed again, and Sora has no command for that.

So:

- include `messages_fts_v2` in your database backups (see [Database](Database));
- never truncate or drop it to "fix" search;
- think twice before you set `fts_retention`: what it prunes is gone.

## FTS retention

By default Sora keeps body search for all mail forever. If the index grows too big, you can limit it to recent mail:

```toml
[cleanup]
fts_retention = "365d"
```

- Age counts from the message's sent date (its `Date` header). When there is none, the delivery time or the APPEND date is used.
- Mail already older than the retention when it arrives (old mail being imported, for example) is not indexed at all. `--fts-retention` on `sora-admin import maildir` can choose another window for one import; see [Migrate from Dovecot](Setup-Migrate-from-Dovecot).
- The cleaner prunes expired entries once per cleanup cycle (`[cleanup] wake_interval`, default one hour), at most 10,000 entries per cycle across the whole deployment. On a large existing database, the first pruning takes many cycles.
- A negative value stops startup.
- The messages stay. Only searching their body stops working.
- Raising the retention later does not bring pruned entries back.
- `[cleanup]` is read at startup: restart after changing it.

See [Storage configuration](Config-Storage) for the rest of `[cleanup]`.

## What search costs

A header search reads one compact index covering the folder's messages. It costs in proportion to the size of the folder, never to the size of the whole database.

A body search has two ways to run, and Sora picks by folder size:

- In a folder with fewer than 10,000 messages, it checks each message's index entry.
- In a larger folder, it first asks the index for all of the account's bodies that contain the words, once, and then matches the folder's messages against that list.

Neither way is faster everywhere, which is why Sora switches between them. Each way has its own label in `sora_db_query_duration_seconds{operation=...}`, so you can see which one is slow. The labels are listed in [SEARCH.md, section 8](https://github.com/migadu/sora/blob/main/docs/SEARCH.md#8-how-a-search-is-run).

Searches run on your read replicas if you have them, except in a session that has already changed something: that session reads from the primary, so it sees its own changes. See [Database](Database#read-replicas).

## Limits your users can hit

| Limit | Default | What the client sees |
|---|---|---|
| Criteria too complex (more than 10 body or text terms in a group, terms over 1000 bytes, nesting deeper than 30, and others) | fixed | `NO [LIMIT] Search criteria too complex` |
| Malformed criteria (a term with a NUL character or invalid UTF-8, an empty header name) | fixed | `BAD [CLIENTBUG] Search criteria invalid` |
| More than 100,000 matching messages in SEARCH or SORT | fixed | `NO [LIMIT] Search matches too many messages, narrow the search` |
| More than N messages in THREAD | `limits.thread_max_messages = 50000` | `NO [LIMIT] THREAD matches more than N messages, narrow the search` |
| A search running too long | 30 s per IMAP command, 1 min in the database | `NO [UNAVAILABLE] Service temporarily unavailable, please try again later` |
| Too many expensive searches | 60 per minute per account | `NO [LIMIT] search rate limit exceeded: ...` |

Criteria that cannot match, such as SINCE after BEFORE, are valid: the search succeeds with no matches. An empty BODY or TEXT term matches every message.

A search whose only criterion is ALL is never capped, so clients and tools such as imapsync can list every message of a big folder. THREAD has no such exemption.

The IMAP command timeout and the database timeout both apply, and the shorter wins. If you want long searches to finish, raise both:

```toml
[database]
search_timeout = "2m"

[[server]]
type = "imap"
name = "imap"
addr = ":993"
timeouts.imap_command_timeouts.search = "90s"
timeouts.imap_command_timeouts.sort = "90s"
```

Before you raise them, look at which query shape is slow; a longer timeout also lets one user hold a database connection for longer.

## The search rate limit

Clients search all the time: "show unread" on every folder switch, "sort this page by date". Those are cheap and Sora does not count them. The rate limit counts only:

- SEARCH that looks at message content anywhere: BODY, TEXT, FROM, TO, CC, BCC, SUBJECT or any HEADER;
- SORT and THREAD that look at content, or that are not limited by a UID set to at most 1000 messages;
- THREAD answered with sequence numbers;
- multi-folder ESEARCH, which searches every folder in scope.

Each account has a bucket of searches, per IMAP server, refilled steadily. Set it in the IMAP `[[server]]` block:

```toml
[[server]]
type = "imap"
name = "imap"
addr = ":993"
limits.search_rate_limit_per_min = 60   # 0 turns the limit off
limits.search_rate_limit_window = "1m"
limits.search_rate_limit_burst = 30     # default: the same as search_rate_limit_per_min
```

With these values an account can run 30 expensive searches in a row, then one per second. The bucket lives in each server's memory: it is not shared between nodes and a restart empties it. The User API search is not rate limited. The other IMAP `[[server]]` keys are on [Protocol Servers configuration](Config-Protocol-Servers).

## Monitoring search

| Metric | Watch for |
|---|---|
| `sora_fts_queue_depth` | Entries waiting for the worker. It should drop back to near zero every minute. If it only grows, new mail is not becoming searchable by body. |
| `sora_fts_rows_indexed_total` | The worker's progress. |
| `sora_imap_search_refused_total{reason}` | `result_cap` and `rate_limit` refusals. A steady stream of `rate_limit` from many accounts means the limit is too tight for your clients. |
| `sora_db_query_duration_seconds{operation=~"search_.*"}` | Which search shape is slow. |
| `sora_large_body_storage_skipped_total` | Bodies whose text was cut to 64 KB. |

Useful log lines: `FTS Worker: generated vectors for messages batch` (the worker is working), `FTS Worker: failed to process batch, backing off briefly` (it is not), and `search refused at the result cap` (with the folder and its size). See [Monitoring](Monitoring).

## Upgrades that touch search

Several schema migrations change the search tables or the header index: 000050 (the per-account body index), 000052, 000059 and 000070 (the header search index), 000060 to 000062 (sent dates) and 000073 (raw Message-ID text). On a large database most of them need an index built by hand first, and they refuse to build it themselves on more than 25,000 messages. The list, with what to do for each, is in [SEARCH.md, Upgrades that change search](https://github.com/migadu/sora/blob/main/docs/SEARCH.md#upgrades-that-change-search); the general procedure is on [Upgrades and Migrations](Upgrades-and-Migrations).

None of them rewrites old messages. Mail stored before an upgrade keeps the search behaviour it had: for example, after 000059 an older message is found by its first From, To or Cc address only, until you run the optional `scripts/backfill_extra_addresses.sql`.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| A body search does not find a message that arrived a moment ago. | The worker has not indexed it yet. | Wait up to 30 seconds. If it never shows up, check `sora_fts_queue_depth` and the worker's log lines. |
| A body search never finds a message, but header searches do. | The message has no body index entry: no text, older than `fts_retention`, or unparseable text. | Expected. See [Messages body search cannot find](#messages-body-search-cannot-find). |
| Searching "invoic" does not find "invoice". | Body search matches whole words only. | Search for the whole word. |
| Clients show "too many results" errors. | More than 100,000 matches. | Narrow the search (a date range, a folder). |
| Clients show rate limit errors while browsing. | Too many content searches from one account, often several devices at once. | Raise `search_rate_limit_burst` or `search_rate_limit_per_min`. |
| Searches time out in a large folder. | A slow query shape, or a busy database. | Check `sora_db_query_duration_seconds` by `operation`, then the database itself. Raise the timeouts only if the query is reasonable. |
| Body search lost older mail after a config change. | `fts_retention` was set or shortened. | It cannot be undone. Restore `messages_fts_v2` from a backup if you need it back. |
