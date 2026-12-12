# Mutation testing with StrykerJS

Load when: mutation testing JS, Stryker, weak assertions, survivor mutants, test effectiveness JavaScript.

## Rule

Coverage says code ran; mutation asks whether assertions noticed when
the code changed. Stryker mutates operators, constants, and conditions;
survivors are tests that executed lines without verifying behaviour.
Run it on core modules on schedule, not as a per-commit gate for
whole repos.

## Operating StrykerJS

- Scope to mutated packages/modules (`stryker.conf` mutate patterns,
  test runner integration for Vitest/Jest). Full-repo runs are
  nightly/scheduled jobs measured in minutes-to-hours.
- Thresholds as ratchets: fail below the current baseline, raise over
  time. Equivalent mutants (no observable difference) cap achievable
  scores; chasing the last points breeds assertion theatre.
- Survivor reports are a reading list: clusters of survivors usually
  mark "does not throw" tests, snapshot-only assertions, or logic
  whose outcomes nobody checks. Triage into behaviour assertions.

## JS-specific notes

- ESM/TypeScript projects need the runner's incremental/test-runner
  integration configured so mutations rerun only affected tests where
  supported; otherwise restrict mutate scope by package.
- Generated code, type-only files, and vendored code are excluded
  deliberately with reasons.
- Mutators on string literals and template logic catch the
  copy-paste assertions common in UI tests (snapshots rarely kill
  mutants; role/text assertions do).

## Boundaries

Mutation score measures sensitivity to code change within tested
behaviour. It cannot prove requirements correctness; pair with
coverage for reach and review for meaning (see the dotnet-testing
pack's quality guides for the general discipline).

## Check before merging

- Core modules have scheduled mutation runs with ratchet thresholds.
- Survivor clusters get assertion-strengthening tickets.
- Exclusions are explicit (generated/vendored), not score padding.
- New logic's obvious mutants are killed by its tests (spot-check).
