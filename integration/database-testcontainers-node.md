# Database and broker integration with Testcontainers (Node)

Load when: Testcontainers Node, Postgres tests JS, Redis integration tests, Kafka tests Node, ephemeral databases, container fixtures JS.

## Rule

When behaviour depends on a real engine (Postgres dialect, Redis
semantics, broker redelivery), test against the real thing in
containers scoped per suite, with readiness waits, not sleeps, and
per-test data isolation. In-memory fakes certify their own semantics.

## Fixture shape (@testcontainers/node)

```ts
export const postgres = new PostgreSqlContainer('postgres:16-alpine');
beforeAll(async () => { await postgres.start(); }, 60_000);
// connection string from postgres.getConnectionUri()
afterAll(async () => { await postgres.stop(); });
```

- Pin image majors matching production (Postgres 16 vs 17 behaviours
  differ); floating `latest` makes suites non-reproducible.
- Wait strategies: the library's wait-for-log/port helpers plus your
  own readiness probe (a real query) before tests run. Container-up is
  not database-ready.
- Isolation: unique database/schema per test file or suite via
  connection-string databases, truncation/reseed helpers between tests
  where per-test containers are too slow. Parallel suites need unique
  resources, never one shared database with hopeful test names.

## Brokers and services

Kafka/RabbitMQ/Redis containers follow the same pattern: wait for the
protocol port and a round-trip probe, isolate topics/queues/vhosts per
suite, and dispose in `afterAll` even on failure. Ryuk cleanup requires
Docker socket access in CI; missing Docker should skip with a clear
message in local runs and fail loudly where the suite is gated.

## Boundaries

Container suites belong in integration CI stages, not the seconds-fast
unit gate (see `../fundamentals/test-strategy-js-ts.md`). Data seeded
through migrations/production factories, not raw dumps, unless the
dump itself is under test.

## Check before merging

- Images pinned to production majors; readiness probed, never slept on.
- Per-suite isolation (db/schema/topic) with disposal guaranteed.
- CI Docker availability handled (clear skip locally, gate in CI).
- Seeding uses production paths/builders.
