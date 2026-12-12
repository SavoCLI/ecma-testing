# API integration testing with MSW (and real servers)

Load when: MSW, Mock Service Worker, API integration tests, fetch mocking, Supertest, backend contract tests, handler factories.

## Rule

Mock at the network boundary with MSW so tests exercise real client
code, serialization, and query layers against contract-shaped
handlers. Mocking `fetch` functions or generated-client methods tests
your mock's imagination, not the wire contract.

## MSW discipline

- Handlers mirror the OpenAPI paths/statuses the app actually calls,
  ideally generated or validated against the published schema
  (see `../contracts/contract-testing-openapi-pact.md`).
- `setupServer` (Node) for unit/component tests,
  `setupWorker` for browser-mode/dev. Lifecycle is explicit:
  `beforeAll(listen)`, `afterEach(resetHandlers)`,
  `afterAll(close)`, with `onUnhandledRequest: 'error'` so a missing
  handler fails loudly instead of hitting real network.
- Per-test overrides via `server.use(...)` for error/empty/loading
  states; reset between tests so overrides never leak.
- Delay simulation uses MSW's artificial delay helpers with fake
  timers care (see `../unit/async-timers-and-fake-time.md`), never
  real sleeps in unit tiers.

## Real-server integration

MSW proves client behaviour against your model of the API. A thin
tier of tests must hit the real server (Supertest-style against a
booted app, or Playwright APIRequest against staging) to prove the
model: status semantics, auth headers, error shapes
(ProblemDetails contracts), and pagination conventions. Keep that tier
small and contract-focused.

## Boundaries

MSW handlers shared across suites become contract code: review them
like API clients, version them with the schema, and generate where
feasible. Test-only endpoints/handlers that production code branches
on are design smells, not test conveniences.

## Check before merging

- Unhandled requests error; handlers reset between tests.
- Handlers match the published schema (generated/validated).
- Real-server contract tests cover auth/error/pagination shapes.
- No per-test fetch stubs bypassing the client layer.
