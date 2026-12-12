# Property-based testing with fast-check

Load when: property-based testing JS, fast-check, fc arbitraries, invariants, shrinking, generators, edge cases JS.

## Rule

State the invariant over all generated inputs and let fast-check hunt
counterexamples: parsers round-trip, money arithmetic is consistent,
collection operations preserve counts. Example tests check the cases
you thought of; properties check the ones you did not.

## Shape (fast-check)

```ts
import * as fc from 'fast-check';

test('money add is commutative and associative-ish over cents', () => {
  fc.assert(
    fc.property(fc.integer(), fc.integer(), fc.integer(), (a, b, c) => {
      const left = add(add(a, b), c);
      const right = add(a, add(b, c));
      return left === right;
    }),
  );
});
```

- **Arbitraries** generate valid-domain inputs: constrained integers,
  records with invariants, unicode strings, dates in ranges. A
  generator producing invalid inputs tests your generator, not the code.
- **Shrinking** reduces failures to minimal cases automatically;
  record the seed (`{ seed: 1234 }` / numRuns) in failures, then distil
  shrunk counterexamples into named example tests.
- **Oracles**: invariants, round-trips (encode/decode), model-based
  comparisons against a naive reference implementation kept under test.

## Where it earns keep in JS/TS

- Parsers/formatters (dates, money, URLs, query strings).
- Reducers/state machines (never negative totals, idempotent applies).
- Encoders/codecs and generated-client shapes (round-trip fidelity).
- Sorting/grouping utilities (order preservation, partition invariants).

## Boundaries

UI behaviour and workflow sequencing are scenarios, not properties.
Keep property runs inside the unit gate by bounding `numRuns` and
generator sizes; heavy explorations belong to scheduled stages.

## Check before merging

- Invariant stated over a valid domain, not one example.
- Seeds/shrunk cases reported on failure and distilled to examples.
- Reference implementations (oracles) kept simple and obviously correct.
- Run budgets fit the CI stage the tests live in.
