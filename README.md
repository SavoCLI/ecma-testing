# ecma-testing

A Savo skill pack for testing JavaScript and TypeScript properly. It is
a set of small, single-topic guides an LLM loads on demand through
Savo, so only the context a task actually needs enters the
conversation: test strategy across unit/component/integration/e2e,
runner choice (Vitest, Jest, `node:test`) and environments, ESM mocking
and module seams, fake timers and async determinism, Testing Library
query discipline, MSW API integration against generated clients,
Testcontainers for data/brokers, Playwright vs Cypress, visual
regression, OpenAPI/Pact contract testing, fast-check property tests,
Stryker mutation testing, coverage gates, flaky/parallel/sharded CI,
accessibility testing, benchmarks and bundle budgets, and debugging
failing tests from artifacts.

This pack runs at two moments that matter. At **initial design and
planning**, because test levels, runner/environment setup, seams for
clocks and ports, and contract strategy shape the code that gets
written. And again at **review** (quality-control and final-review
stages), where new tests are audited for weak assertions, sleep-based
synchronization, mock-methodology leaks, flake sources, and missing
regression coverage.

## Install and use

```bash
savo install github:SavoCLI/ecma-testing
savo install github:SavoCLI/ecma-testing -g   # global
savo get-skills testing
savo read ecma-testing unit/async-timers-and-fake-time.md
savo stage review                              # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. Framework-specific
wiring (Vitest inside Vite/React) is covered in the sibling
`ecma-vite-react` pack; this pack owns the testing discipline itself.

## Categories

| Category | Guides |
| --- | --- |
| `fundamentals/` | JS/TS test strategy: levels, gates, and what earns which tier |
| `runners/` | Vitest vs Jest vs `node:test`, environments (jsdom/happy-dom/Node) |
| `unit/` | Module seams and ESM mocking, fake timers and async determinism |
| `component/` | Testing Library query priority and user-event realism |
| `integration/` | MSW network-boundary tests, real-server contract checks, Testcontainers (Node) |
| `e2e/` | Playwright vs Cypress choice discipline, visual regression baselines |
| `contracts/` | OpenAPI snapshots and Pact consumer-driven contracts |
| `property/` | fast-check invariants, shrinking, oracle patterns |
| `quality/` | StrykerJS mutation testing, coverage gates with source-map honesty |
| `ci/` | Flaky triage, pools/parallelism, Playwright sharding, quarantine |
| `accessibility/` | axe automation plus keyboard/screen-reader passes |
| `performance/` | Microbenchmarks, bundle budgets, Lighthouse/RUM signals |
| `tooling/` | Debugging from traces/DOM/seeds, watch-mode and snapshot discipline |

## Stance

Tests prove behaviour at the cheapest level that can catch the
failure: pure logic in milliseconds, components through roles and
realistic events, APIs through contract-shaped handlers and a thin
real-server tier, browsers only for golden journeys. Determinism is
designed in (fake time, seeded data, isolated fixtures); retries and
sleeps are treated as bugs with tickets, not strategies.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
