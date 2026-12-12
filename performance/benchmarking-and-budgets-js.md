# Benchmarking and performance budgets in JS/TS

Load when: benchmarks JS, Vitest bench, bundle budgets, Lighthouse CI, web vitals, performance regression tests, bundle size checks.

## Rule

Benchmarks compare implementations; budgets guard the shipped product.
`vitest bench`/tinybench answers "which algorithm", bundle budgets and
Lighthouse CI answer "what did users download and feel", and load
testing answers system saturation (see the dotnet-testing pack for the
backend half).

## Microbenchmarks

- Vitest bench (tinybench under the hood): warm-up, representative
  input sizes, memory sampling where supported. Benchmark the naive
  reference beside the optimized path, and keep that reference as a
  property-test oracle where correctness equivalence matters.
- CI benchmarking is for regression alarms with wide tolerance bands
  on shared runners, trend-archived, not precise rankings. Publish
  benchmarks run on scheduled jobs with pinned inputs.

## Bundle budgets

- Track initial JS/CSS bytes (gzipped/brotli) per route/entry in CI:
  budgets fail PRs that add heavy dependencies to hot paths. Analyze
  with bundle visualizers before adding charting/editor/date libraries.
- Code-split routes and heavy widgets (see the ecma-vite-react pack's
  routing guide); budgets per route catch lazy-loading regressions
  that global totals hide.
- Dependency weight is reviewable surface: every new runtime dep above
  a size threshold argues its bytes in the PR.

## Web vitals in CI

- Lighthouse CI (or Playwright-driven lab runs) on key routes with
  budgets for LCP/INP/CLS proxies, run in production-like builds on
  throttled profiles. Lab scores are directional signals with budgets
  as alarms, not pass/fail truth about field users.
- Field data (RUM) closes the loop: lab regressions predict, field
  percentiles convict.

## Boundaries

Benchmarks in jsdom do not measure layout or paint. Performance
claims state environment, input sizes, and whether bytes or
milliseconds are being budgeted, mirroring the honesty rules in the
dotnet-testing and dotnet-performance packs.

## Check before merging

- New dependencies above size threshold justify their bytes.
- Route budgets pass; heavy features lazy-load.
- Microbenchmarks cite sizes and reference implementations.
- CI perf jobs are scheduled/trended, not per-PR gates at lab precision.
