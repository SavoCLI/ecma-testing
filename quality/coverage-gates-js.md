# Coverage gates for JS/TS

Load when: code coverage JS, Vitest coverage V8 istanbul, coverage thresholds, patch coverage, source maps coverage.

## Rule

Gate on patch coverage and branch behaviour in domain code, merged
across unit/component/integration runs with source-map remapping, and
treat repo-wide percentages as thermometers, not targets. Coverage
without strong assertions is execution theatre (see mutation testing
for the sensitivity half).

## Provider choices

- **Vitest**: `v8` provider (fast, native V8 coverage, source-map aware)
  as default; `istanbul` when instrumentation fidelity for specific
  patterns matters more than speed. Both need source maps resolved so
  reports point at TS lines, not transpiled output.
- **Jest**: istanbul-based counting by default. ESM/TS transforms must
  produce usable maps or reports point at generated files.
- Merge reports across projects in a monorepo/pipeline (`nyc`/coverage
  merge tooling) before gating; a single layer's number misleads in
  both directions.

## Gate shape

- **Patch coverage** on changed files (fail under threshold, waive by
  review) is the high-value, cheap gate.
- **Branch coverage** on domain/reducer/parser code finds unexercised
  else-paths line coverage hides.
- Repo-wide floors are ratchets from current reality, published with
  denominator/exclusions stated; test code and generated clients are
  excluded from denominators with reasons.

## Failure modes

- Snapshot-only and smoke tests inflating line coverage while
  asserting nothing (mutation runs expose this).
- `/* istanbul ignore next */` sprinkled to hit numbers; each ignore
  needs a reason a reviewer can challenge.
- Coverage counted from transpiled JS with no source maps, blaming
  files developers cannot find.

## Boundaries

Coverage claims state layers merged, provider, and exclusions, with a
date, exactly like performance claims. A badge percentage without those
is marketing.

## Check before merging

- Patch coverage gate in CI; gaps reviewed not waived silently.
- Source maps verified (reports point at TS sources).
- Exclusions enumerated with reasons; tests/generated excluded.
- Assertions spot-checked on newly covered lines.
