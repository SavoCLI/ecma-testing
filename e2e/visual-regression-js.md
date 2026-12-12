# Visual regression testing in JS/TS

Load when: visual regression, screenshot comparison, Playwright screenshots, Storybook visual tests, pixel diffs, baseline management.

## Rule

Screenshot diffs catch layout breakage DOM assertions cannot see, and
cry wolf over rendering noise until baselines are rubber-stamped. Pin
the rendering environment, freeze nondeterminism, scope thresholds per
area, and review baseline changes like design changes.

## Operating baselines

- **Pinned environment**: same browser binaries, fonts, OS rendering,
  viewport, device scale factor, colour scheme, and locale. The
  baseline generation environment is the comparison environment,
  ideally containerised CI images.
- **Frozen nondeterminism**: fake clocks, seeded data, disabled
  animations/transitions, fixed scroll positions, blocked external
  media/ads. A shot including "today's date" breaks daily for
  non-visual reasons.
- **Scoped thresholds**: allow antialiasing tolerance on text-heavy
  components, stricter comparison for layout-critical surfaces.
  Global thresholds either miss real regressions or flag everything.
- **Acceptance as review**: new baselines land in PRs as image diffs
  a human approves with a reason, never auto-accepted in CI.

## Tooling shapes

- Playwright native screenshots (`toHaveScreenshot`) with per-project
  snapshots and maxDiffPixels/Pixels thresholds.
- Storybook + Chromatic/Percy-style services for component-state
  matrices at scale, with the same baseline discipline: the service
  hosts the diffs, your repo owns acceptance policy.

## Boundaries

Visual tests prove appearance, not behaviour or accessibility. Pair
with semantic component tests and axe/keyboard passes (see
`../accessibility/accessibility-testing-js.md`); a pixel-perfect page
can still be keyboard-hostile. Keep the shot inventory small and
stable: hero pages and key components, not every route in every state.

## Check before merging

- Baselines generated in pinned environments, diffs reviewed.
- Animations/clocks/random data frozen in every shot.
- Thresholds scoped per area with reasons.
- Shot list stays small; each shot maps to a failure users would see.
