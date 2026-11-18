This page is for people who want to change Sora's code. It gives you a map of the repository, shows how a client command reaches the database, lists the conventions every change follows, and explains how to prepare and send a change. To set up your machine, read [Development Setup](Development-Setup). To run the tests, read [Testing Overview](Testing-Overview). The full reference is [HACKING.md](https://github.com/migadu/sora/blob/main/docs/HACKING.md).

## The big picture in one minute

Sora is one Go module that builds two programs:

- `sora`, the server. One process can run any mix of IMAP, POP3, LMTP and ManageSieve servers, their proxies, the admin and user HTTP APIs, and a metrics endpoint. Each `[[server]]` block in the config file starts one of them.
- `sora-admin`, the command-line tool for accounts, mailboxes, migrations, imports and maintenance.

Message metadata lives in PostgreSQL. Message bodies live in S3. [Architecture Overview](Architecture-Overview) explains how the parts work together at run time.

Sora does not parse mail protocols itself. Migadu maintains its own versions of the protocol libraries (go-imap, go-pop3, go-managesieve, go-smtp, go-sieve and go-message). Each library reads commands from the network and writes responses. Sora implements the library's "session" interface: the library calls a Go method for each command, and Sora's method does the work. So if you need new protocol syntax, you start in the library.

## Where things live

These are the directories you will open most:

| Directory | What is in it |
|---|---|
| `cmd/sora` | The server's `main`: config loading, startup, reload on SIGHUP, shutdown. |
| `cmd/sora-admin` | The admin tool. |
| `config` | Every config key, its default, and validation. |
| `db` | All SQL. One file per area: `mailbox.go`, `message.go`, `search.go`, `fts.go`, ... |
| `db/migrations` | The schema migrations, numbered from `000001` upwards. Two numbers are unused (`000032` and `000063`), which is harmless. |
| `pkg/resilient` | Wrappers around `db` and `storage` that add timeouts, retries and circuit breakers. Server code calls these. |
| `server` | Pieces all protocol servers share: sessions and logging, connection limits, rate limiting, PROXY protocol, gossip. |
| `server/imap`, `server/pop3`, `server/lmtp`, `server/managesieve` | The protocol servers. In `server/imap` there is one file per command: `status.go`, `select.go`, `fetch.go`, ... |
| `server/*proxy` and `server/proxy` | The proxies, and the routing logic they share. |
| `server/adminapi`, `server/userapi` | The HTTP APIs. |
| `server/uploader`, `server/cleaner`, `server/fts`, `server/relayqueue` | Background workers: S3 uploads, cleanup, search indexing, outbound mail. |
| `storage`, `cache` | The S3 client and the local body cache. |
| `logger` | The logger every package uses. |
| `integration_tests` | End-to-end tests, one package per area. |
| `testutils` | Small helpers for tests that need less than a running server. |

[HACKING.md, section 1](https://github.com/migadu/sora/blob/main/docs/HACKING.md#1-repository-layout) describes every package in one line.

## Following one command

The quickest way to learn the code is to follow one command. Take IMAP `STATUS`:

```text
a1 STATUS INBOX (MESSAGES UNSEEN UIDNEXT)
```

```mermaid
flowchart LR
    A[Client] --> B[Listener<br/>PROXY header, TLS, limits]
    B --> C[go-imap<br/>parses STATUS]
    C --> D[meteredSession.Status<br/>metrics]
    D --> E[IMAPSession.Status<br/>server/imap/status.go]
    E --> F[pkg/resilient<br/>retries, breaker]
    F --> G[db<br/>SQL]
    G --> H[(PostgreSQL)]
```

1. **The listener** in `server/imap/server.go` accepts the TCP connection. It reads a PROXY protocol header if one is expected, sets up TLS and applies connection limits.
2. **go-imap** creates a session for the connection by calling Sora's `newSession`. Sora gives it an ID and logs `connected`.
3. **go-imap parses** the `STATUS` line, checks that the client is logged in, and calls `Status(ctx, "INBOX", options)` on the session.
4. **The metrics wrapper** in `server/imap/metered.go` times the call and counts it in `sora_commands_total`.
5. **The handler** in `server/imap/status.go` looks the mailbox up, checks the user's read right, reads the cached counters and fills in the items the client asked for.
6. **The database calls** go through `pkg/resilient`, which retries temporary failures, and then `db/mailbox.go`, which runs the SQL.
7. **go-imap writes** `* STATUS INBOX (...)` and `a1 OK`.

Every other IMAP command follows the same path. The other protocols are built the same way on their own libraries. [HACKING.md, section 4](https://github.com/migadu/sora/blob/main/docs/HACKING.md#4-how-a-command-flows-imap-status) has the details and a table of which file holds which command.

## Conventions

### Logging

Use the `logger` package, not Go's `log` package. Pass a short message and then key-value pairs:

```go
logger.Info("Starting server", "name", name, "addr", addr)
```

Inside a session, log through the session instead: `s.InfoLog`, `s.DebugLog`, `s.WarnLog` and `s.ErrorLog`. These add the session ID, the client address, the user and the account ID to every line, so an operator can find a whole session with one `grep`. Do not repeat those fields in your message.

```go
s.DebugLog("mailbox does not exist", "mailbox", mboxName)
```

Proxy sessions have methods with the same names. One difference: a proxy session's `DebugLog` only writes when that proxy's `debug` setting is on.

Code that runs before a session exists, such as the accept loop or a constructor, uses `logger` directly.

### Talking to the database

- Call the `...WithRetry` methods of `pkg/resilient`, not `db` directly.
- After a session writes, it pins itself to the primary database, so its next reads see the write. In IMAP handlers, wrap the context with `s.pinnedContext(ctx)` before you read.
- Do not hold the session lock while you wait for the database or S3.
- Production may run PostgreSQL behind PgBouncer in transaction mode. Do not rely on per-connection state such as session advisory locks.

### Errors

- The database layer returns named errors, such as `consts.ErrMailboxNotFound`. Test them with `errors.Is`.
- The resilient layer retries only temporary failures: deadlocks, too many connections, lost connections and timeouts.
- In an IMAP handler, return an `*imap.Error` with a fitting code for anything the client caused. For anything else, use `s.internalError(...)`. It answers `NO [UNAVAILABLE]` for temporary problems, so the client backs off, and `NO [SERVERBUG]` for real faults.

### Style

- Run `gofmt`. The tree is clean.
- `go vet ./...` and `go vet -tags=integration ./...` pass on `main`.
- In scripts, use `git --no-pager`.

## Common changes

### A new IMAP command or extension

1. Add the parsing and the session interface to go-imap, if they are not there yet.
2. Add a method on `IMAPSession` in a new file in `server/imap`.
3. Add a matching method on `meteredSession` in `metered.go`, so the command is counted. If go-imap checks for a new optional interface, add the compile-time check there too. Without it, a small signature mistake makes go-imap treat the command as unsupported, and nothing tells you.
4. Advertise the capability in `imap.New` in `server/imap/server.go`.
5. Add an integration test in `integration_tests/imap`.

### A new configuration key

1. Add the field to the right struct in `config/config.go`.
2. Give it a default in code, not only in `config.toml.example`.
3. If only some server types use it, add it to the table that lets Sora warn about the key in the wrong kind of `[[server]]` block (`serverTypeKeys`, `serverTableKeys` or `serverLimitKeys`).
4. If it is a password, key or token, tag the field `secret:"true"`, so `sora-admin config dump` masks it. A test fails for a secret-looking setting without the tag.
5. Decide whether a SIGHUP reload should apply it.
6. Document it in `config.toml.example` and the reference doc. A test fails when the example shows a `[[server]]` key the loader does not read.

[HACKING.md, section 8](https://github.com/migadu/sora/blob/main/docs/HACKING.md#8-adding-a-configuration-key) has the details. For the keys themselves, see [Configuration Overview](Configuration-Overview).

### A new database migration

1. Add two files with the next free number, for example `db/migrations/000074_short_name.up.sql` and `000074_short_name.down.sql`. Find the highest number with `ls db/migrations | tail -2`. The files are embedded into the binaries automatically.
2. Keep each file re-runnable (`IF NOT EXISTS`, `IF EXISTS`). One file runs as one transaction, so `CREATE INDEX CONCURRENTLY` must be alone in its file.
3. For big tables, write the operator's steps into a comment at the top of the file.
4. Before you open the pull request, check that nobody else took the same number.
5. Test it against a database of your own (`SORA_TEST_DB_NAME`), not the shared test database.

Numbering matters. If a database has recorded a migration version that your tree does not have, Sora refuses to migrate it with `no migration found for version N`. [HACKING.md, section 9](https://github.com/migadu/sora/blob/main/docs/HACKING.md#9-adding-a-database-migration) explains the rules and how migrations run at startup. Operators can read [Upgrades and Migrations](Upgrades-and-Migrations).

### A change in one of the protocol libraries

Work on both at once with a Go workspace. `go.work` is ignored by git:

```sh
cd sora
go work init . ../go-imap
go build ./...
```

When the library change is merged, bump the version in Sora and check the build without the workspace:

```sh
go get github.com/migadu/go-imap@<new tag>
go mod tidy
GOWORK=off go build ./...
```

go-smtp and go-message are pulled in through `replace` lines in `go.mod`, because their forks keep the original module names. Both point at release tags of the forks. Bump those with `go mod edit -replace=...` instead:

```sh
go mod edit -replace=github.com/emersion/go-smtp=github.com/migadu/go-smtp@<new tag>
go mod tidy
```

See [HACKING.md, section 3](https://github.com/migadu/sora/blob/main/docs/HACKING.md#3-dependencies-and-the-migadu-forks).

### Updating other dependencies

After `go get -u`, check the SQLite driver. `modernc.org/sqlite` must run on the exact `modernc.org/libc` and `modernc.org/memory` versions it was built with, and `go get -u` moves them past those. Look the versions up with `go mod graph | grep -E '^modernc.org/sqlite@v[^ ]+ modernc.org/(libc|memory)@'` and require exactly those. [HACKING.md, section 3.3](https://github.com/migadu/sora/blob/main/docs/HACKING.md#33-the-sqlite-driver-and-its-libc) has the steps.

## Making and sending a change

1. Create a branch from `main`.
2. Keep the change focused: one fix or one feature.
3. Add a test. For a bug, a test that fails without your fix.
4. Run the checks:

   ```sh
   go build ./...
   go vet ./...
   go vet -tags=integration ./...
   go test ./server/imap            # the packages you touched
   go test -tags=integration -count=1 -timeout=20m ./integration_tests/imap   # the areas you touched
   ```

   [Testing Overview](Testing-Overview) explains what each tier needs.
5. Write the commit message in the style of the history: `type(scope): summary`, for example `fix(imap): ...`, `test(proxy): ...` or `chore(deps): bump ...`.
6. Open a pull request against `main` and say which tests you ran. GitHub runs no tests on a pull request, so the reviewer depends on that list.
7. Use closing keywords (`Fixes #N`, `Closes #N`, ...) only for the Sora issues the pull request resolves. Refer to a pull request in a fork without a keyword, for example `Depends on migadu/go-imap#227`: GitHub would otherwise close that pull request unmerged when yours merges. The only check GitHub runs, `Closing references`, fails a pull request that breaks this rule. You can run it yourself: `go run ./scripts/check-closing-refs < body.md`.

## Building release binaries

`make build` stamps the version from `git describe` into both programs. Check it with `./sora -version`. For Linux you can build without a C compiler:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o sora-linux-amd64 ./cmd/sora
```

[HACKING.md, section 2](https://github.com/migadu/sora/blob/main/docs/HACKING.md#2-building) shows how to add the version flags to such a build, and lists the cross-build targets.

## Where to go next

- [Development Setup](Development-Setup): tools, a local database and S3, a running dev server.
- [Testing Overview](Testing-Overview) and [Integration Tests](Integration-Tests): how to test your change.
- [Architecture Overview](Architecture-Overview): how the running system fits together.
- [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md): the full testing reference.
