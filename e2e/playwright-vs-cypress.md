# Playwright vs Cypress for browser e2e

Load when: Playwright vs Cypress choice, browser e2e, webServer config, auth state fixtures, cross-browser tests, e2e flakiness JS.

## Rule

Default new browser e2e work to Playwright (real browsers, parallel-by-default,
trace tooling, API testing in the same harness). Choose Cypress only
for its in-browser developer experience where the team values it and
the single-browser constraint is accepted.

## Playwright essentials

- Real Chromium/Firefox/WebKit contexts, parallel workers, `webServer`
  config booting the production preview build (see the ecma-vite-react
  pack's Playwright guide for the Vite shape).
- Locator discipline identical to Testing Library (role/label/text
  first), web-first assertions, traces/screenshots/video on failure.
- `APIRequestContext` for seeding/auth fixtures; `storageState`
  artifacts per role saved once and reused by projects.
- Sharding built in (`--shard=1/4`), reporters for CI dashboards.

## Cypress essentials

- In-browser test runner with time-travel debugging that many teams
  love for development loops. Single-browser-at-a-time execution and
  architecture constraints (one tab/domain per test, no cross-origin
  iframe gymnastics without workarounds) are the trade-offs to accept
  knowingly.
- Custom commands encapsulate app actions; stubbing via intercepts is
  the network seam (compare MSW at unit tier).

## Shared discipline (either tool)

- Few golden journeys, API-seeded data, unique per-worker data,
  web-first waits, failure artifacts retained, retries with quarantine
  visibility rather than silent green (dotnet-testing pack CI guide).
- Cross-browser matrix on schedule/release gates, default browser in
  the PR gate unless the product matrix demands otherwise.

## Boundaries

E2E proves assembled behaviour in real browsers; it is the most
expensive place to debug rules. Component and API tiers catch most
failures cheaper (see `../fundamentals/test-strategy-js-ts.md`).

## Check before merging

- Tool choice recorded with rationale (ecosystem, matrix, DX).
- Journeys run against production builds, seeded via API.
- Traces/artifacts on failure; quarantine path for flakes.
- No sleeps; waits are auto-retrying assertions.
