This page is for contributors. It explains Sora's kinds of tests, what each one needs, how to run them before you send a change, and how the shared test database works. The integration suite has its own page, [Integration Tests](Integration-Tests). The full reference, with every target, variable and pitfall, is [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md).

## The tiers

| Tier | What it checks | Needs | How to run it |
|---|---|---|---|
| Unit tests | One package's logic, with any servers it needs running inside the test | Go only | `go test $(go list ./... \| grep -v '/sora/db$')` |
| Database tests | The SQL in the `db` package, against a real PostgreSQL | PostgreSQL | `go test ./db` |
| Integration tests | Real Sora servers, driven over TCP like a client would | PostgreSQL | `make integration-tests`, or `go test -tags=integration ...` |
| Race runs | The same tests under Go's race detector | as above | `make tests-race`, `make integration-tests-race` |
| Performance tests | How fast the search queries run on small data sets | PostgreSQL | `make performance-tests` |

Two things surprise people:

- **Most tests need PostgreSQL.** Only the unit tests outside `db` run without it. `make tests` runs `go test -v ./...`, which includes `db`, so it needs PostgreSQL too.
- **No test needs S3.** The integration tests use an in-process fake S3, or skip the upload altogether. The only exceptions, the spam-training tests, skip themselves unless `S3_ENDPOINT` is set.

The repository has no CI. Tests run only when someone runs them, so say in your pull request which ones you ran.

## Setting up once

You need Go 1.25 or newer and PostgreSQL on `localhost:5432`. The integration helpers connect as the user `postgres` with an empty password, and the `db` tests send the password `password`. Only `trust` authentication accepts both, so PostgreSQL must trust local TCP connections. The quickest setup is a container:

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
go test $(go list ./... | grep -v '/sora/db$')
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

- `-short` skips the slow tests in about a dozen packages, and the long IMAP integration tests.
- `make integration-tests-quick` runs the whole integration suite but leaves out the 16-minute slowloris tests and runs IMAP with `-short`.

### Race detector

```sh
make tests-race                        # unit and database tests
make integration-tests-imap RACE=1     # any integration target
make integration-tests-race            # the whole integration suite
```

`RACE=1` doubles the integration time limit to 40 minutes per package. `make tests-race` keeps Go's default of 10 minutes per package, which the `db` package can run out of under the race detector. If you see `panic: test timed out`, run `db` alone with `go test -race -timeout 60m ./db`.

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

One test does not follow the variable: `TestIMAP_MaildirImport_UIDStability` runs `sora-admin` with `config-test.toml`, which names `sora_test_db`. It fails when you use another database.

### Databases the tests create

Tests that empty whole tables or drop the schema use a database of their own, named after the test database: `sora_test_db_migrations`, `sora_test_db_uploader` and `sora_test_db_admin` (or your `SORA_TEST_DB_NAME` with the same suffixes). They create it the first time. That is why the `postgres` role must be allowed to create databases.

### Resetting the test database

```sh
make reset-test-db
```

This disconnects everyone from `sora_test_db`, drops its schema and extensions, and creates an empty schema. The next test migrates it from scratch. The target hides the script's output and ignores its exit status, so a reset that could not connect looks like a success.

Every `make integration-tests-<scope>` target (except `relay`) runs this reset first. So:

- do not run a make target while another run uses the same database;
- to reset your own database, pass its name to make as `DB_NAME`. The reset reads `DB_NAME`, not `SORA_TEST_DB_NAME`:

```sh
SORA_TEST_DB_NAME=sora_test_db_mybranch make integration-tests-imap DB_NAME=sora_test_db_mybranch
```

## Results you should not trust

- **A fast `ok`.** If PostgreSQL is not reachable, or `sora_test_db` does not exist, the integration tests skip themselves and `go test` still prints `ok`. Run with `-v` and count: `grep -c '^--- PASS'` and `grep -c '^--- SKIP'`. Look for `Database unavailable, skipping integration test`.
- **A cached `ok`.** Without `-count=1`, `go test` may reuse an old result, because it cannot see that the database changed. The Makefile always passes `-count=1`.
- **A failure only on a well-used database.** Leftovers from earlier runs can trip tests that use fixed addresses or look at "the oldest N rows" of a whole table. Try a fresh database before you hunt for a regression.
- **A timing failure on a busy machine.** Some tests wait for real timeouts. Rerun the single test before you assume it is broken.

## Benchmarks and fuzzing

Benchmarks live in `db`, `helpers`, `server`, `server/delivery`, `server/idgen` and `server/relayqueue`:

```sh
go test -run '^$' -bench . -benchmem ./helpers
```

The `helpers` package has one fuzz target:

```sh
go test -run '^$' -fuzz '^FuzzExtractPlaintextBody$' -fuzztime 60s ./helpers
```

If fuzzing finds a failing input, Go saves it under `helpers/testdata/fuzz/`. Commit it with your fix, so it stays a regression test.

`make performance-tests` runs the search tests and benchmarks in `db` with a few hundred messages. It needs PostgreSQL. The numbers describe your machine, not a production database; [Search](Search) explains what a search costs in production.

## See also

- [Integration Tests](Integration-Tests): the suite by area, writing a test, reading failures.
- [Development Setup](Development-Setup): PostgreSQL and the rest of a dev machine.
- [Hacking Overview](Hacking-Overview): conventions and how to send a change.
- [TESTING.md](https://github.com/migadu/sora/blob/main/docs/TESTING.md): the complete reference.
