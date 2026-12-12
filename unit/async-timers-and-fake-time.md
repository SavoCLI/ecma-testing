# Testing async code, timers and fake time

Load when: fake timers, vi.useFakeTimers, setTimeout tests, async tests, promises, AbortSignal, fake system time, debounce testing.

## Rule

Control time explicitly. Sleeps in tests are flaky and slow; fake
timers and deferred promises make async behaviour deterministic and
instant, including the race and cancellation paths real timers hide.

## Fake timers done right

```ts
vi.useFakeTimers();
vi.setSystemTime(new Date('2026-01-01T00:00:00Z'));

const timer = debounce(save, 200);
timer('draft');
vi.advanceTimersByTime(200);
expect(save).toHaveBeenCalledTimes(1);
vi.useRealTimers(); // restore in afterEach
```

- `vi.useFakeTimers()` (Jest modern timers equivalent) replaces
  `setTimeout/setInterval/Date.now` (and performance roots where
  configured). Advance with `advanceTimersByTime[Async]`, run pending
  with `runOnlyPendingTimersAsync`, and always restore real timers in
  `afterEach` so a leaked fake clock does not poison the file.
- Fake timers also fake `Date`, which is usually the point: expiry,
  scheduling, and aging logic become deterministic.
- `advanceTimersByTimeAsync` flushes microtasks between timer firings;
  mixing sync advance with awaited code under test is the classic
  "promise never settles" trap. Prefer the async variants when code
  under test awaits between timers.

## Async discipline

- Every async test returns/awaits its promise; unhandled rejections
  fail the run (configure reporters to surface them, never swallow).
- `AbortSignal` paths: abort mid-flight with fake deferred fetch
  promises, assert no state update lands after abort.
- Deferreds (`Promise.withResolvers()` or manual `TS` helpers) gate
  async collaborators so the test controls completion order instead
  of racing real IO (see the dotnet-testing pack's concurrency guide
  for the same pattern).

## Boundaries

Some behaviour is genuinely timing-based (animation frames, real
network latency): smoke-test those in browser e2e with web-first
assertions, not fake-timer unit tests pretending to be clocks.

## Check before merging

- No real sleeps; timers are fake and restored per test/file.
- Async tests await everything and control completion via deferreds.
- Cancellation asserted on resulting state, not just signal plumbing.
- Unhandled rejections fail loudly in CI configuration.
