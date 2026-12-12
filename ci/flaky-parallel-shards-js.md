# Flaky tests, parallelism and sharding in JS CI

Load when: flaky JS tests, Vitest parallel pools, Playwright sharding, test retries, quarantine, CI test stages, order dependence.

## Rule

A flaky test is a failing test with extra steps. Isolate resources,
control time/order, and quarantine visibly with tickets; retries that
green the gate without visibility train everyone to ignore red.

## Parallelism mechanics

- **Vitest pools**: `threads` (isolated workers, fake-timer/module
  state per file) vs `forks` (process isolation, heavier, safer for
  native/module state). Choose per suite realities; sequence options
  for suites that cannot isolate, declared with reasons.
- **Module registry leakage**: ESM imports are cached per worker/file
  isolation boundaries. Shared singletons in app code leak across
  tests in the same worker unless reset (`resetModules`, fresh
  providers in wrappers, MSW resetHandlers).
- **Playwright**: workers parallel by default with per-worker data/
  contexts; shard across CI machines balancing by duration history,
  merge blob reporters for one result.

## Flake sources specific to JS

- Real timers/sleeps (see `../unit/async-timers-and-fake-time.md`).
- Order dependence via shared DOM (`document` pollution in jsdom),
  localStorage, timers left running, MSW handlers leaking overrides.
- Network reality in unit tiers (unhandled MSW requests hitting real
  endpoints) and port collisions in server-booting integration tests.
- Date/locale boundaries on CI runners (set TZ/culture explicitly).

## Operating quarantine

Known flake → mark quarantined (visible in reports, excluded from
gate), attach failing artifacts (seed, trace, screenshot), ticket
with owner/date. Job-level retries are for infrastructure transits
(one stage retry, first failure still reported), never per-test
silent pass-on-retry semantics.

## Boundaries

Speed comes from isolation and sharding, not from weakening
assertions. If a suite cannot parallelize safely, that is design
information about shared state in production code too.

## Check before merging

- No sleeps, shared ports/dbs/handlers, or order assumptions added.
- Parallel suites document isolation or explicit serialization.
- Flakes quarantined with tickets and artifacts; gate stays honest.
- Shard balance reviewed when suite duration grows.
