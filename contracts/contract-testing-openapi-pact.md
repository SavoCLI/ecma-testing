# Contract testing: OpenAPI consumers and Pact

Load when: contract testing JS, Pact, OpenAPI contract tests, consumer-driven contracts, schema snapshots, generated client verification.

## Rule

Contracts are tested where they change meaning: consumer expectations
published and verified by providers, plus schema snapshots that make
breaking diffs visible in review. A generated client that compiles is
necessary and nowhere near sufficient.

## Consumer-driven contracts (Pact pattern)

1. Consumers declare interactions (request/response pairs they depend
   on) as pacts. Pact consumer tests run in the consumer repo against
   a mock provider.
2. Pact files publish to the broker; the provider verifies every
   consumer's expectations in its own CI with provider states
   (setup callbacks seeding the data each interaction needs).
3. Breaking changes fail provider verification before deploy; consumer
   changes that nobody verified are unshipped risk.

In JS/TS the consumer side is usually the generated client plus
MSW-shaped handlers; keep interaction examples minimal and honest
(status, body shape, required headers), not full golden payloads
copied from production.

## OpenAPI snapshot contracts

- Render/publish the OpenAPI document in CI and snapshot it; diffs are
  reviewed as contract changes (see the dotnet-testing pack's contract
  guide for the general discipline).
- Generated TypeScript clients regenerate in the same PR; compile
  failure is the first gate, runtime contract tests are the second.
- Provider states for auth/pagination/error shapes are where contract
  value hides: test the 401/403/409/422 variants consumers code against.

## Boundaries

Contracts prove shape compatibility, not business correctness. A pact
can be green while both sides misunderstand a field's semantics (the
classic `total` in cents vs dollars); review interaction examples for
meaning, with units and nullability explicit.

## Check before merging

- Consumer interactions cover happy path plus error/pagination variants.
- Provider CI verifies all consumer packs before deploy.
- OpenAPI snapshots diff-reviewed; breaking changes versioned.
- Semantics (units, nullability, enum growth) stated in examples.
