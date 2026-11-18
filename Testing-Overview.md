This page is for contributors. It explains Sora's kinds of tests, what each one needs, how to run them before you send a change, and how the shared test database works. The integration suite has its own page, [Integration Tests](Integration-Tests). The full reference, with every target, variable and pitfall, is [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md).

## The tiers

| Tier | What it checks | Needs | How to run it |
|---|---|---|---|
| Unit tests | One package's logic, with any servers it needs running inside the test | Go only | `go test -short ./...` |
| Database tests | The SQL in the `db` package, and a few tests in other packages, against a real PostgreSQL | PostgreSQL | `go test ./db`, or `go test ./...` without `-short` |
| Integration tests | Real Sora servers, driven over TCP like a client would | PostgreSQL | `make integration-tests`, or `go test -tags=integration ...` |
| Race runs | The same tests under Go's race detector | as above | `make tests-race`, `make integration-tests-race` |
| Performance tests | How fast the search queries run on small data sets | PostgreSQL | `make performance-tests` |

Two things surprise people:

- **Most tests need PostgreSQL.** `-short` skips every test that does, so `go test -short ./...` runs without it. `make tests` runs `go test -v ./...` without `-short`, so it needs PostgreSQL.
- **No test needs S3.** The tests use an in-process fake S3, or skip the upload altogether.

GitHub runs no tests on a pull request; its only check looks at closing keywords ([Hacking Overview](Hacking-Overview#making-and-sending-a-change)). Tests run only when someone runs them, so say in your pull request which ones you ran.

## Setting up once

You need Go 1.26 or newer and PostgreSQL on `localhost:5432`. The integration helpers connect as the user `postgres` with an empty password, and the `db` tests send the password `password`. Only `trust` authentication accepts both, so PostgreSQL must trust local TCP connections. The quickest setup is a container:

```sh
docker run -d --name sora-test-pg -p 5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust postgres:16
createdb -h localhost -U postgres sora_test_db
```

If you already have PostgreSQL, see [Development Setup](Development-Setup#2-start-postgresql) for the `pg_hba.conf` and role settings.

You never create tables yourself. Every test helper migrates its database to the newest schema when it connects.

## Running the tests

### Before every pull request

```sh
go build ./...
go vet ./...
go vet -tags=integration ./...
go test -short ./...
```

The last `go vet` compiles every integration test without running it. It catches a broken test helper in seconds.

Then run the database and integration tests for the areas you changed:

```sh
go test ./db                                                           # if you changed db/
go test -tags=integration -count=1 -timeout=20m ./integration_tests/imap  # if you changed IMAP
```

### One package or one test

```sh
go test ./server/imap
go test -run '^TestValidateSearchCriteria_AcceptsTypicalCriteria$' -v ./server/imap
go test -tags=integration -count=1 -v -run '^TestIMAP_Namespace$' ./integration_tests/imap
```

`-run` takes a regular expression. Anchor it with `^...$` to run exactly one test.

### Quick and slow modes

- `-short` skips the tests that need PostgreSQL, the slow tests in many packages, and the long IMAP integration tests.
- `make integration-tests-quick` runs the whole integration suite but leaves out the 16-minute slowloris tests and runs IMAP with `-short`.

### Race detector

```sh
make tests-race                        # unit and database tests
make integration-tests-imap RACE=1     # any integration target
make integration-tests-race            # the whole integration suite
```

`RACE=1` doubles the integration time limit to 40 minutes per package. `make tests-race` gives each package 40 minutes, because the `db` package takes about 25 minutes under the race detector. If you run `db` by hand with `-race`, pass a longer timeout than Go's default of 10 minutes: `go test -race -timeout 40m ./db`.

## The test database

### One database, shared

By default, every test uses one database: `sora_test_db`. The `db` tests, all integration packages and the integration-tagged tests elsewhere use it, and `go test ./...` runs packages at the same time. No test empties it between tests. So while your test runs, other tests may add and delete accounts and messages in the same tables.

That has two consequences for test authors:

- **Never assert an exact count of a whole table.** "There are now N+3 accounts" fails whenever another package adds one at the same moment. Check that the three accounts *you* created are there.
- **Create your own data with unique names.** The helpers add a timestamp to every address they create.

The tests never touch your dev server's database, unless you give it one of the test database names.

### Your own test database

Set `SORA_TEST_DB_NAME` to give a run its own database:

```sh
createdb -h localhost -U postgres sora_test_db_mybranch
SORA_TEST_DB_NAME=sora_test_db_mybranch go test -tags=integration -count=1 ./integration_tests/imap
```

Do this when:

- **your branch adds or changes a migration.** The tests migrate whatever database they connect to. If your branch migrates the shared database, other branches then find a schema version they do not have, and their tests fail with `no migration found for version N`.
- **someone else is running tests at the same time** against the same PostgreSQL.

### Databases the tests create

Tests that empty whole tables, drop the schema or look at rows across the whole database use a database of their own. Most are named after the test database with a suffix, for example `sora_test_db_migrations`, `sora_test_db_uploader` and `sora_test_db_admin` (or your `SORA_TEST_DB_NAME` with the same suffixes). They create it the first time. Some tests create a fresh database for each run and drop it at the end. That is why the `postgres` role must be allowed to create databases. [TESTING.md, section 6.3](https://github.com/migadu/sora/blob/main/docs/TESTING.md#63-databases-the-tests-create-themselves) lists them all.

### Resetting the test database

```sh
make reset-test-db
```

This disconnects everyone from the test database (`sora_test_db`, or `SORA_TEST_DB_NAME` when set), drops its schema and extensions, and creates an empty schema. The next test migrates it from scratch. A reset that fails makes the target fail.

You can also name the database on the make command line: `make reset-test-db DB_NAME=sora_test_db_mine`. The tests the target runs then use the same database. A `DB_NAME` in your environment is ignored, so that a variable set for some other purpose never gets a database's schema dropped.

Every `make integration-tests-<scope>` target (except `relay`) runs this reset first. So:

- do not run a make target while another run uses the same database;
- with `SORA_TEST_DB_NAME` set, the target resets and tests your own database, and leaves the shared one alone:

```sh
SORA_TEST_DB_NAME=sora_test_db_mybranch make integration-tests-imap
```

## Results you should not trust

- **A fast `ok`.** If PostgreSQL is not reachable, or `sora_test_db` does not exist, the integration tests skip themselves and `go test` still prints `ok`. Run with `-v` and count: `grep -c '^--- PASS'` and `grep -c '^--- SKIP'`. Look for `Database unavailable, skipping integration test`.
- **A cached `ok`.** Without `-count=1`, `go test` may reuse an old result, because it cannot see that the database changed. The Makefile always passes `-count=1`.
- **A failure only on a well-used database.** Leftovers from earlier runs can trip tests that look at "the oldest N rows" of a whole table. Try a fresh database before you hunt for a regression.
- **A timing failure on a busy machine.** Some tests wait for real timeouts. Rerun the single test before you assume it is broken.

## Benchmarks and fuzzing

Benchmarks live in `db`, `helpers`, `pkg/lookupcache`, `server`, `server/delivery`, `server/idgen` and `server/relayqueue`:

```sh
go test -run '^$' -bench . -benchmem ./helpers
```

There are three fuzz targets: two in `helpers` (`FuzzExtractPlaintextBody`, `FuzzTransferEncodingMechanismAgreesWithGoMessage`) and one in `server/sieveengine` (`FuzzParseHeaderFields`). Fuzz one at a time:

```sh
go test -run '^$' -fuzz '^FuzzExtractPlaintextBody$' -fuzztime 60s ./helpers
```

If fuzzing finds a failing input, Go saves it under the package's `testdata/fuzz/` directory. Commit it with your fix, so it stays a regression test.

`make performance-tests` runs the search tests and benchmarks in `db`: first the validation tests, which need no database, then timed searches over an empty mailbox and over 500 messages, and a benchmark. `make performance-tests-short` runs only the empty-mailbox test. Both need PostgreSQL. The numbers describe your machine, not a production database; [Search](Search) explains what a search costs in production.

## See also

- [Integration Tests](Integration-Tests): the suite by area, writing a test, reading failures.
- [Development Setup](Development-Setup): PostgreSQL and the rest of a dev machine.
- [Hacking Overview](Hacking-Overview): conventions and how to send a change.
- [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md): the complete reference.
