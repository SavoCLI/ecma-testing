# Accessibility testing for JS/TS UIs

Load when: accessibility testing JS, axe-core, jest-axe, playwright axe, WCAG checks, keyboard tests, screen reader tests.

## Rule

Accessibility is testable behaviour: names/roles, keyboard paths,
focus order, and contrast. Automated axe scans in component and e2e
suites catch the static third; keyboard walks and screen-reader passes
catch the dynamic rest. Neither replaces the other.

## Automated layer

- `jest-axe`/`vitest-axe` assertions in Testing Library suites and
  `@axe-core/playwright` in e2e runs against key pages/states
  (loading, empty, error, success; modals open).
- Violations fail like broken tests, not warnings: missing labels,
  contrast failures, landmark misuse, duplicate ids, aria misuse.
- Rule suppressions are per-instance with reasons and expiry; blanket
  disables convert the tool into a rubber stamp.

## Interactive layer

- Keyboard-only journeys in Playwright: tab order, visible focus,
  Escape closing menus/dialogs, focus return after modal close,
  skip links. Drive with `keyboard.press` deliberately, not clicks
  pretending to be keyboard users.
- Screen reader pass (VoiceOver/NVDA/JAWS per your audience) on
  critical flows at release milestones: names/roles announced,
  live-region outcomes spoken, form errors associated and described.
- Zoom/reflow checks: 200% zoom and narrow viewports without clipped
  controls or horizontal-scroll traps.

## Component specifics

Headless libraries (Radix, React Aria, Angular CDK a11y) implement
APG patterns; test that your composition preserves them (labels,
focus management, keyboard contracts) instead of re-implementing
widgets from ARIA attributes. Custom widgets get pattern tests from
the WAI-APG examples for that widget type.

## Boundaries

State the WCAG target level per product/surface. Perfect axe scores
with unusable keyboard flows are a known failure mode: the manual
pass is part of the suite, scheduled and recorded.

## Check before merging

- Key pages/states pass axe in component + e2e tiers.
- New interactive components are keyboard-operable with visible focus.
- Icon-only controls named; form errors associated/announced.
- Critical journeys have scheduled screen-reader/zoom passes.
