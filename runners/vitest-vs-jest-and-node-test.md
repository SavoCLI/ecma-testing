# Choosing a JS/TS test runner: Vitest, Jest, node:test

Load when: Vitest vs Jest, test runner choice, node:test, ESM tests, Jest ESM problems, Vitest pools, test environments jsdom happy-dom.

## Rule

Pick the runner your bundler and module system already speak: Vitest
for Vite/ESM-first codebases, Jest for established CJS/Jest ecosystems,
`node:test` for dependency-free Node services. Runner choice is
infrastructure, and migration happens for stated reasons, not fashion.

## Vitest

- Native ESM, Vite config sharing (aliases, transforms, env), fast
  watch mode, threads/forks pools, built-in coverage via V8 or istanbul
  providers, browser mode for real-browser component tests.
- Mocking via `vi.mock`/`vi.fn` with hoisting similar to Jest;
  `vi.useFakeTimers` mirrors Jest modern fake timers.
- Best fit: Vite apps (see the ecma-vite-react pack), ESM libraries,
  monorepos already on Vite tooling.

## Jest

- Deep ecosystem, mature matchers/snapshot/CI integrations, huge
  legacy-estate knowledge base. Costs in ESM-first codebases: Babel or
  VM-modules gymnastics, slower transforms, environment configuration
  (jsdom as separate package in modern versions).
- Best fit: existing Jest estates, CJS libraries, teams whose tooling
  (React Native, certain Angular setups historically) assumes Jest.

## node:test

- Built into Node 20+: zero-dependency runner (`node --test`), TAP/spec
  reporters, mock timers/modules in evolving APIs. Ideal for small
  Node services/libraries where adding a framework is the smell.
- Annotation/assertion ecosystem is thinner; coverage via Node's
  built-in V8 coverage flags. Verify the Node version floor your
  deployment actually runs before adopting newer test APIs.

## Environments

- Node environment for pure/server code; jsdom or happy-dom for DOM
  component tests (happy-dom is faster, jsdom is more faithful;
  Playwright browser mode is the real-browser option in Vitest).
- Test file naming conventions (`*.test.ts`, `*.spec.ts`) are discovered
  by glob config; align include patterns deliberately so e2e files do
  not leak into unit runs.

## Boundaries

Runner features (fake timers, mock hoisting, module registry resets)
differ in API names across runners. Write tests against the chosen
runner's idioms and lint the forbidden cross-runner globals
(`jest.*` in a Vitest repo) in code review.

## Check before merging

- Runner choice matches bundler/module/environment reality.
- Environment per file/project is declared (node vs jsdom).
- No cross-runner global APIs; mocks use the runner's namespace.
- CI command, watch mode, and coverage provider documented.
