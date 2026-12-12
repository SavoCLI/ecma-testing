# Debugging failing JS/TS tests

Load when: debugging tests, Vitest UI, Playwright trace viewer, watch mode pitfalls, test isolation debugging, snapshot updates, inspector tests.

## Rule

Debug from artifacts: captured DOM, traces, seeds, and isolated reruns.
Re-running the whole suite hoping the failure recurs is how flakes
survive; a test that cannot be reproduced on demand is not yet triaged.

## The workflow

1. **Isolate**: run the single file/test (`vitest run path -t "name"`,
   `playwright test path --debug` only interactively; `--trace retain-on-failure`
   and open the trace viewer for the replay).
2. **Read the artifact**: Testing Library prints the DOM on query
   failure — read which roles/names actually rendered versus expected.
   Playwright traces show actions, network, snapshots, and console per
   step. Vitest UI (`vitest --ui`) shows watch-mode results and module
   graphs when available in your setup.
3. **Check the usual JS suspects**: leaked fake timers, MSW handler
   overrides surviving `resetHandlers`, module-singleton state,
   order dependence (run with shuffled/isolated file), locale/timezone
   on the failing machine (see `../ci/flaky-parallel-shards-js.md`).
4. **Shrink the reproduction**: cut data/setup until it is a minimal
   test (or a script) that fails deterministically, then fix and add
   the regression assertion.

## Watch mode discipline

Watch mode is for the editing loop, not the gate: `--run` in CI (no
watch), explicit update flags for snapshots (`-u`) used deliberately
with diffs reviewed, never auto-update in CI. Snapshot received files
are reviewed like code changes before acceptance (dotnet-testing pack).

## Boundaries

Inspector debugging (`--inspect`) is a local technique; in CI rely on
artifacts and deterministic reruns. Attaching debuggers to diagnose
timing races changes timing: prefer gates/fake time over breakpoints
in async tests (see `../unit/async-timers-and-fake-time.md`).

## Check before merging

- Failing tests reproduced in isolation with artifacts captured.
- Snapshot updates (if any) reviewed as diffs, not blanket accepted.
- Root cause classed (determinism, isolation, environment, real bug).
- Regression test retained at the reproducing level.
