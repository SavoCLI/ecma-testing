# ECMAScript Testing

Testing JavaScript/TypeScript properly, one small guide at a time.
This file is the router: keep it lean, load the detail only when a
topic is in play. Framework-specific setup (Vite/React) lives in the
ecma-vite-react pack; general test theory is mirrored from the
dotnet-testing pack where it transfers.

## When this skill runs

At **initial design/planning**, before code exists: test levels per
change, runner/environment choices, seam design (clocks, ports, MSW
handlers), and contract strategy shape the implementation.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: audit new tests for weak assertions,
sleep-based synchronization, mock-methodology leaks, flake sources,
and missing regression coverage. Tests reviewed only for green drift
into theatre in JS ecosystems as surely as anywhere. Run it at both.

## Stage discipline

- **Research**: route from the task signals below and decide the level
  for each new behaviour before writing it (unit, component,
  integration, contract, e2e).
- **Confirm**: name the test plan: levels, fixtures/containers, CI
  stage placement, and contract/snapshot movements expected.
- **Execute**: deterministic time/network/data by design; failures
  print seeds, DOM, or traces needed to reproduce.
- **Quality control / review**: check assertion strength, flake
  sources (timers, shared state, order), and that bug fixes carry
  regression tests at the reproducing level.

## Routing table

| When the task mentions | Load |
| --- | --- |
| test strategy JS/TS, pyramid, unit vs integration vs e2e levels | `fundamentals/test-strategy-js-ts.md` |
| Vitest vs Jest, node:test, ESM test setup, jsdom vs happy-dom environments | `runners/vitest-vs-jest-and-node-test.md` |
| unit testing modules, ESM mocking, hoisted mocks, dependency injection in tests | `unit/unit-testing-modules.md` |
| fake timers, vi.useFakeTimers, async tests, AbortSignal, debounce/delay testing | `unit/async-timers-and-fake-time.md` |
| Testing Library, getByRole, user-event, component tests, query priority | `component/testing-library-principles.md` |
| MSW, API integration tests, fetch mocking, Supertest, real-server contract checks | `integration/api-integration-and-msw.md` |
| Testcontainers Node, Postgres/Redis/Kafka fixtures, container readiness | `integration/database-testcontainers-node.md` |
| Playwright vs Cypress, browser e2e choice, auth fixtures, traces | `e2e/playwright-vs-cypress.md` |
| visual regression, screenshot diffs, baselines, Playwright screenshots | `e2e/visual-regression-js.md` |
| contract testing, OpenAPI snapshots, Pact, consumer-driven contracts | `contracts/contract-testing-openapi-pact.md` |
| property-based testing, fast-check, invariants, shrinking | `property/property-based-fast-check.md` |
| mutation testing, StrykerJS, survivor mutants, weak assertions | `quality/mutation-testing-stryker-js.md` |
| coverage, Vitest coverage providers, patch coverage, thresholds | `quality/coverage-gates-js.md` |
| flaky JS tests, parallel pools, Playwright sharding, quarantine, retries | `ci/flaky-parallel-shards-js.md` |
| accessibility testing JS, axe-core, jest-axe, keyboard/screen reader passes | `accessibility/accessibility-testing-js.md` |
| Vitest bench, bundle budgets, Lighthouse CI, web vitals, perf regressions | `performance/benchmarking-and-budgets-js.md` |
| debugging tests, Vitest UI, Playwright trace viewer, watch mode, snapshot updates | `tooling/debugging-tests-js.md` |
