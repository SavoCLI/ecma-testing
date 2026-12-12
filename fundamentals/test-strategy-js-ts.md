# Test strategy for JS/TS projects

Load when: test strategy JS TS, test pyramid JavaScript, unit integration e2e levels, what to test frontend backend Node, test layers.

## Rule

Test behaviour at the cheapest level that can catch the failure:
pure-logic unit tests by the hundred, component/API integration tests
for wiring and contracts, and a handful of real-browser e2e journeys.
JS ecosystems make it easy to invert this accidentally because jsdom
tests feel like browser tests and e2e tools are pleasant to write.

## Levels in JS/TS terms

- **Unit**: pure functions, reducers, parsers, hooks with mocked IO,
  Node modules with injected dependencies. Milliseconds, no DOM/server.
- **Component**: Testing Library renders with user-event, MSW behind
  the fetch layer. Proves the UI behaviour users perceive, not layout.
- **Integration**: API <-> server round trips (Supertest-style or
  Playwright APIRequest), database/container fixtures, message flows.
  Proves contracts and wiring unit levels cannot see.
- **E2E/browser**: Playwright/Cypress against the production build for
  critical journeys only (see the ecma-vite-react pack for Vite apps).

## What earns which level

- Rules, calculations, state transitions: unit (+ property tests).
- Binding/serialization/auth/headers: HTTP integration.
- Query/mutation effects against a real backend shape: MSW component
  tests plus a thin set of real-server contract tests.
- Navigation, forms end to end, file download/upload: browser e2e.
- Every production bug: a regression test at the lowest level that
  reproduces it, before or with the fix.

## Boundaries

Coverage percentage is not a level strategy (see
`../quality/coverage-gates-js.md`). A small suite with strong
assertions on rules and contracts beats a broad suite of render-smoke
tests that assert snapshots of markup nobody reads.

## Check before merging

- New behaviour tested at the cheapest level that catches its failure class.
- E2E count stays journey-small; details live in component/integration tests.
- Bug fixes land with regression tests at the reproducing level.
- Suite tiers are labelled by speed and gated appropriately in CI.
