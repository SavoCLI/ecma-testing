# Unit testing JS/TS modules

Load when: unit tests modules, ESM mocking, vi.mock hoisting, dependency injection JS, isolating modules, fake timers basics.

## Rule

Unit-test modules through their exported behaviour with dependencies
injected or mocked at module boundaries. ESM mocking is hoisted and
static-shaped: plan seams in production code instead of fighting the
module system from tests.

## ESM mocking realities

- `vi.mock('./db.js', ...)` / `jest.mock(...)` factories are hoisted
  above imports by transforms; referencing outer variables requires
  the `vi.hoisted` pattern (or mock-prefixed variables in Jest).
  Tests that fight this with imports ordering hacks are signalling a
  missing seam.
- Prefer **dependency injection** for the dependencies that matter
  (clock, fetcher, repository, RNG): constructor/parameter injection
  removes mocking-framework dependence and keeps tests refactor-safe.
- Mock at the port level (your own interfaces), not deep library
  internals. Mocking `fetch` globally is acceptable for leaf modules;
  mocking three layers of a vendor SDK is testing the mock.

## Shape discipline

- Arrange with builder/factory defaults (see the dotnet-testing pack's
  test-data guidance, adapted here): the interesting variation is
  visible at the call site.
- Assert outcomes and observable state; interaction assertions only at
  ports whose contract is the call itself (analytics emit, message publish).
- Async units: await everything, assert resolved values/rejections,
  control timers explicitly (see `async-timers-and-fake-time.md`).

## Boundaries

Module-singleton state (caches, registries) needs reset hooks in tests
(`vi.resetModules()` + dynamic import for fresh instances) used
deliberately, not per-test voodoo. If resetting modules is needed
between most tests, the production design wants explicit instances.

## Check before merging

- Seams are injected ports, not incidental module mocks.
- Mock factories are hoisting-safe and minimal.
- No global state leaks between tests (module resets justified).
- Assertions check behaviour, not mock choreography, except at ports.
