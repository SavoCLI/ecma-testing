# Testing Library principles for components

Load when: Testing Library, getByRole, user-event, component tests, queries priority, accessibility queries, fireEvent vs userEvent.

## Rule

Query like a user (and like assistive tech): role, label, and text
first; test IDs last. Interact with `user-event` realistically, assert
visible outcomes, and mirror the behaviour you would defend in review
to an accessibility auditor.

## Query priority

1. `getByRole('button', { name: /save/i })` — semantics, accessible name.
2. `getByLabelText('Email address')` for form fields.
3. `getByPlaceholderText` / `getByText` where roles do not apply.
4. `getByTestId` only when the first three cannot express the target,
   and treat each introduction as a small debt with a reason.

Prefer `getBy*` (.sync) for immediately present elements, `findBy*`
(async polling) for appearing content, and `waitFor` wrapped assertions
for state transitions. `queryBy*` is for asserting absence.

## Interaction realism

- `userEvent.setup()` then `user.click/type/selectOptions/tab`:
  keyboard focus, pointer events, and typing delays behave like real
  usage, exposing missing labels, unreachable controls, and focus bugs
  that `fireEvent` hides.
- Assert outcomes (text appears, dialog opens, callback payload),
  not that the mock handler was called N times, except at genuine
  ports. State assertions on the rendered tree survive refactors;
  call-count assertions mostly survive nothing.

## Providers and wrappers

Centralize the render wrapper (query client, router, theme/intl
providers) in a test utility; per-test provider soup is where
inconsistent setups breed flaky, order-dependent tests. Router tests
use memory routers with initial entries per scenario.

## Boundaries

Testing Library in jsdom proves behaviour and semantics, not layout
or real browser quirks; those belong to Playwright
(`../e2e/playwright-vs-cypress.md`). Snapshot-heavy component tests
are discouraged: assert roles/text/state, snapshot only when the
structure itself is the contract (see
`../contracts/contract-and-snapshot-testing.md` in the dotnet-testing pack).

## Check before merging

- Queries are role/label-first; test IDs justified individually.
- Interactions via user-event; async via findBy/waitFor.
- Assertions are user-visible outcomes.
- Provider wrapper shared, not re-invented per test file.
