This page is for contributors who run, write or debug Sora's integration tests. These tests start real Sora servers inside the test process and talk to them over TCP, the way a mail client, an MTA or a proxy would. The page lists the suite by area, shows how to write a new test, and explains how to read a failure. For the test tiers and the test database, start with [Testing Overview](Testing-Overview). The full reference is [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md#5-integration-tests).

## How the suite is put together

- Each area is a Go package under [`integration_tests/`](https://github.com/migadu/sora/tree/main/integration_tests): `imap`, `lmtp`, `imapproxy`, and so on.
- Every file starts with `//go:build integration`. Without `-tags=integration`, Go sees no tests and prints `[no test files]`.
- Shared helpers are in [`integration_tests/common`](https://github.com/migadu/sora/tree/main/integration_tests/common). They connect to the test database, create accounts and start servers.
- The servers run in the test process, on free ports on `127.0.0.1`. Message bodies go to a no-op S3 or to `FakeS3`, an in-memory S3 server. No external S3 is needed.
- The database is a real PostgreSQL: `sora_test_db`, or the name in `SORA_TEST_DB_NAME`. The helpers migrate it when they connect.

Some tests outside `integration_tests/` also carry the build tag: in `cmd/sora`, `cmd/sora-admin`, `db`, `pkg/health`, `pkg/resilient`, `server` and several of its packages (`cleaner`, `imapproxy`, `lmtp`, `lmtpproxy`, `managesieve`, `managesieveproxy`, `pop3`, `pop3proxy`, `proxy`, `uploader`), and `tlsmanager`.

## The suite by area

| Package | Make target | What it covers |
|---|---|---|
| `imap` | `integration-tests-imap`, `integration-tests-imap-quick` | IMAP commands and extensions: SELECT, FETCH, SEARCH, SORT, THREAD, STORE, APPEND, COPY, MOVE, IDLE, CONDSTORE and QRESYNC, METADATA, ACL and shared mailboxes, keywords, previews, and maildir import through `sora-admin`. By far the largest package. |
| `imap_slowloris` | `integration-tests-imap-slowloris` | The slow-client disconnect. Uses real waits: about 16 minutes. |
| `lmtp` | `integration-tests-lmtp` | Delivery: Sieve fileinto, redirect, vacation, editheader and imap4flags, subaddressing, SMTPUTF8, XCLIENT, TLS, timeouts. |
| `pop3` | `integration-tests-pop3` | POP3 commands, master users, line limits, timeouts, TLS. |
| `managesieve` | `integration-tests-managesieve` | ManageSieve commands, Sieve extension checks, master users, timeouts, TLS. |
| `imapproxy` | `integration-tests-imapproxy` | The IMAP proxy: backend choice, affinity, remote lookup, named pools, maintenance, PROXY protocol, ID forwarding, caches. |
| `pop3proxy` | `integration-tests-pop3proxy` | The POP3 proxy, including SASL and XCLIENT. |
| `lmtpproxy` | `integration-tests-lmtpproxy` | The LMTP proxy: routing, pools, backend health, XCLIENT, SMTPUTF8 end to end. |
| `managesieveproxy` | `integration-tests-managesieveproxy` | The ManageSieve proxy. |
| `userapiproxy` | `integration-tests-userapiproxy` | The user API proxy: JWT checks, pools, PROXY protocol. |
| `connection_limits` | `integration-tests-connection-limits` | IMAP connection limits. |
| `lmtp_connection_limits`, `pop3_connection_limits`, `managesieve_connection_limits`, `proxy_connection_limits` | `integration-tests-lmtp-connection-limits` and so on | Connection limits for the other servers and the proxies. |
| `adminapi` | `integration-tests-adminapi` | The admin HTTP API, its delivery endpoint, account purges. |
| `userapi` | `integration-tests-userapi` | The user HTTP API. |
| `config` | `integration-tests-config` | Loading config files, IPv6 proxy addresses, and the real `sora` program: SIGHUP handling and refused uploader settings. |
| `relay` | `integration-tests-relay` | The outbound SMTP and HTTP relay clients against in-process servers, with and without TLS. No database. |
| `delivery` | `integration-tests-delivery` | Delivery shared by LMTP and the admin API: Sieve actions, vacation, attachment keywords, delivery into shared mailboxes. |
| `pools` | `integration-tests-pools` | Starts the real `sora` program from a config file with `[[pool]]` blocks. |
| `tls` | `integration-tests-tls` | How every TLS listener picks its certificate and checks client certificates, and STARTTLS on the LMTP and ManageSieve proxies. |
| `cmd/sora` | `integration-tests-sora` | How the server program turns a config into running services. |
| `cmd/sora-admin` | `integration-tests-sora-admin` | `sora-admin` import and export, ACLs, purges, mailbox commands. |
| the tagged tests next to the code | `integration-tests-packages` | The tagged tests in `db`, `pkg/...`, `server/...` and `tlsmanager` (listed above the table), in one run with a 30-minute limit. |

## Running the suite

### With make

```sh
make integration-tests            # every target in the table
make integration-tests-quick      # the same, IMAP with -short, without slowloris
make integration-tests-lmtp       # one area
make integration-tests-lmtp RACE=1
```

Each target first resets the test database (except `relay`), then runs `go test -v -tags=integration -count=1 -timeout=20m` in the package's directory. With `RACE=1` the limit is 40 minutes.

**The reset disconnects everyone using the database and drops its schema.** Do not start a make target while another test run, yours or a colleague's, uses the same database.

Each target resets the database named by `SORA_TEST_DB_NAME` (default `sora_test_db`), or by `DB_NAME` on the make command line: `make integration-tests DB_NAME=sora_test_db_mine`. To run everything without make:

```sh
go test -tags=integration -count=1 -timeout=40m ./...
```

### With go test

`go test` does not reset the database, so it is the safer choice when you share a PostgreSQL:

```sh
go test -tags=integration -count=1 -timeout=20m -v ./integration_tests/lmtp
go test -tags=integration -count=1 -v -run '^TestIMAP_Namespace$' ./integration_tests/imap
go test -tags=integration -count=1 -p 1 ./integration_tests/...
```

- `-count=1` stops Go from printing an old, cached result.
- `-timeout` matters for whole packages: Go's default is 10 minutes, the Makefile gives 20.
- `-p 1` runs the packages one after another instead of at the same time.
- `-short` skips the long IMAP tests.

### Tests that run the real programs

A few tests start `sora-admin` or `sora` as separate processes: four IMAP tests run `sora-admin`, and the `pools` test and some `config` tests run `sora`. They build the program from your working tree the first time they need it, into `integration_tests/sora-admin` or `integration_tests/sora`. Both files are ignored by git. `make build-test-sora-admin` builds the first one ahead of time. To use a binary you built yourself, set `SORA_ADMIN_BIN` or `SORA_BIN`.

## Writing an integration test

Put the test in the package for its area. Here is a complete, small one, from [`integration_tests/imap/namespace_test.go`](https://github.com/migadu/sora/blob/main/integration_tests/imap/namespace_test.go), shortened:

```go
//go:build integration

package imap_test

import (
	"testing"

	"github.com/migadu/go-imap/imapclient"
	"github.com/migadu/sora/integration_tests/common"
)

func TestIMAP_Namespace(t *testing.T) {
	common.SkipIfDatabaseUnavailable(t)

	server, account := common.SetupIMAPServer(t)
	defer server.Close()

	c, err := imapclient.DialInsecure(server.Address, nil)
	if err != nil {
		t.Fatalf("Failed to dial IMAP server: %v", err)
	}
	defer c.Logout()

	if err := c.Login(account.Email, account.Password).Wait(); err != nil {
		t.Fatalf("Login failed: %v", err)
	}

	namespaces, err := c.Namespace().Wait()
	if err != nil {
		t.Fatalf("NAMESPACE command failed: %v", err)
	}
	if len(namespaces.Personal) == 0 {
		t.Error("NAMESPACE response missing Personal namespace")
	}
}
```

What each part does:

1. **`SkipIfDatabaseUnavailable`** connects to the test database without migrating. If it cannot, the test is skipped instead of failing.
2. **`SetupIMAPServer`** connects (and migrates), creates an account with a unique address and its default mailboxes, and starts an IMAP server on a free port. Its upload worker runs synchronously, so a message you APPEND can be fetched at once.
3. **`imapclient`** from go-imap acts as the client. When you need exact bytes on the wire, or malformed input, write raw lines to a `net.Conn` instead.
4. **`defer server.Close()`** stops the server and its upload worker.

### The helpers you will use most

| Helper | Use it to |
|---|---|
| `SetupIMAPServer`, `SetupLMTPServer`, `SetupPOP3Server`, `SetupManageSieveServer` | Start a backend with a fresh account. |
| `...WithPROXY`, `...ForXCLIENT`, `...WithMaster`, `...WithTimeout` variants | Start a backend that expects the PROXY protocol, XCLIENT, master users or short timeouts, for proxy and limit tests. |
| `SetupIMAPServerWithRealS3` | Send a message through a real upload and download, using `FakeS3`. |
| `SetupSecondIMAPNode` | Start a second, independent IMAP server on the same database, to test behaviour across nodes. |
| `SetupTestDatabase`, `CreateTestAccount`, `CreateTestAccountWithEmail` | Build your own setup. |
| `SetupTestDatabaseWithOutage` | Get a database connection you can cut off and restore, to test what clients see while PostgreSQL is down. |
| `GetRandomAddress` | Get a free `127.0.0.1` port. |
| `server.WaitForUploads(t)` | Wait until the server's pending uploads are done. |
| `server.FlushFTSQueue()` | Run full-text indexing now, before a body SEARCH. |
| `CaptureLogs(t)` and `WaitForLine` | Check what the server logged. `WaitForLine` waits up to ten seconds, because servers often log after they answer. |

### Rules that keep tests reliable

- **Assert only on your own data.** The database is shared with every other package, and they run at the same time. Count messages in your own mailbox; never count all accounts.
- **Use the unique accounts the helpers create.** A fixed address such as `test@example.com` fails on the second run, because the first run's account is still there.
- **Wait for readiness, not for time.** If you start a server yourself, poll its port until it accepts a connection. A fixed sleep fails on a busy machine. `waitForLMTPListener` in [`integration_tests/lmtp/lmtp_test.go`](https://github.com/migadu/sora/blob/main/integration_tests/lmtp/lmtp_test.go) is an example.
- **Do not empty tables.** If a test must truncate tables or drop the schema, it needs a database of its own, like the `db` and `sora-admin` tests that use `sora_test_db_uploader` or `sora_test_db_admin`.
- **Check that it compiles** with `go vet -tags=integration ./integration_tests/...`. It takes seconds and runs nothing.
- **A new package needs a make target.** If you add a package with integration tests, add it to `make integration-tests`. A test of the Makefile fails until you do.

## Reading failures

### First, check that the tests ran

An integration run where every test skipped still ends with `ok`. That happens when PostgreSQL is down or `sora_test_db` does not exist. Look for the skip message, and count:

```sh
go test -tags=integration -count=1 -v ./integration_tests/pop3 > pop3.log 2>&1
grep -c '^--- PASS' pop3.log
grep -c '^--- SKIP' pop3.log
grep -m1 'Database unavailable' pop3.log
```

A run that finishes in seconds instead of minutes is the usual sign.

### Then, read the failure

| What you see | What it usually means |
|---|---|
| `Failed to set up test database: ...` in every test | The helper could not connect or migrate. The rest of the line says which. |
| `... no migration found for version N` | Another branch migrated this database to a version your tree lacks. Reset it (`make reset-test-db`) or use your own `SORA_TEST_DB_NAME`. |
| `connection refused` on the first dial of a test | The server's listener was not up yet. Rerun the single test; if it passes alone, the test needs to wait for the port. |
| `should have N item(s), but has N+1` on a list of accounts or similar | The test counts a shared table. Another package added a row meanwhile. Fix the test to look only for its own rows. |
| `panic: test timed out after 20m0s` | The package ran out of time. The goroutine dump after it shows the test that was running. |
| `sorry, too many clients already` | The tests opened more connections than PostgreSQL allows (100 by default). Run fewer packages at once (`-p 1`), or raise `max_connections` on your test server. |
| `WARNING: DATA RACE` | A real data race, found by `-race`. The two stacks show the conflicting accesses. |
| A failure in `TestConfigLoading` | It parses your local, git-ignored `config.toml`. Fix or move that file. |

### Use the server's own log lines

The servers in a test log through Sora's logger to standard error, so their lines appear in the test output (always with `-v`, otherwise for failing packages). Every line written inside a session carries `session=<id>`. An IMAP backend that receives the proxy's session ID in a PROXY v2 header also logs it as `proxy_session=<id>`. Find the session of the failing connection and read its lines in order: you see what the server received, decided and answered. To see the protocol bytes, start the server with `Debug: true` in its options. It then writes the whole exchange to standard output, with passwords masked.

### Rerun before you bisect

Some tests wait for real timeouts or measure throughput, and a busy machine or the race detector can push them over a limit. Others look at "the oldest N rows" of a whole table and are disturbed by leftovers. Before you look for a regression:

1. Rerun the single test with `-count=1 -run '^TestName$'`.
2. Run it against a fresh database: `createdb -h localhost -U postgres sora_test_db_fresh` and `SORA_TEST_DB_NAME=sora_test_db_fresh`.
3. Run it on `main` against the same database. If it fails there too, the cause is the environment, not your change.

## See also

- [Testing Overview](Testing-Overview): all test tiers and the test database.
- [Hacking Overview](Hacking-Overview): conventions and how to send a change.
- [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md): every target, variable and pitfall.
