---
name: testing
description: Test strategy and patterns — what to test, how to structure tests, mocking rules, and flaky-test prevention. Use when writing tests, setting up a test suite, or deciding how to verify code works.
---

# Testing

Tests exist to let you change code with confidence. A test suite that breaks on every refactor, or passes while the app is broken, is worse than fewer, better tests.

## What to test (priority order)

1. **Core business logic** — the rules that make the product the product. Pure logic: cheap to test exhaustively.
2. **Boundaries and contracts** — API request/response shapes, DB queries, serialization. Where integrations break.
3. **The bug you just fixed** — every bugfix gets a regression test that fails without the fix.
4. **Edge cases with teeth** — empty, null, zero, negative, duplicate, huge, unicode, concurrent. Test the boundary, not just the middle.
5. **Error paths** — what the code does when the dependency fails is a feature; test it.

What **not** to test: framework behavior, getters/setters, private implementation details, third-party libraries, exact log messages, UI pixel positions. Testing these creates change-detector tests that punish refactoring.

## The shape of a good test

```
test("rejects checkout when cart contains an out-of-stock item", () => {
  // Arrange — minimal setup, intent visible
  const cart = cartWith([inStockItem(), outOfStockItem()]);

  // Act — one action
  const result = checkout(cart);

  // Assert — one behavior (can be several assertions about that ONE behavior)
  expect(result.ok).toBe(false);
  expect(result.error).toBe("OUT_OF_STOCK");
});
```

- **Name = behavior sentence**: `rejects expired tokens`, not `test token 2`. A failing test name should tell you what broke without reading the test.
- **Test behavior through the public interface.** If you can only test it by reaching into privates, the design wants restructuring (extract the logic into a pure function).
- One behavior per test. Ten small tests beat one mega-test — failures localize instantly.
- **No logic in tests**: no `if`, no loops computing expectations, no re-implementing the algorithm to derive the expected value. Hard-code the expected output. If the expectation is wrong, you want the test to fail, not agree.
- Tests must be independent and order-agnostic: each test creates its own data, cleans up after itself, and never depends on another test having run.

## Test data

- Use **builders/factories with named intent**: `userWith({ role: "admin" })` — defaults for everything irrelevant, explicit only what the test is about.
- Make the relevant values *obviously* relevant: `price: 100, discount: 0.5 → expect 50` beats realistic-looking noise.
- Never share mutable fixtures across tests.

## Mocking rules

- **Mock what you don't own or can't control**: network, clock, randomness, filesystem, third-party APIs.
- **Don't mock what you do own** (your own classes/modules) — that welds tests to implementation. Use the real thing or restructure.
- If a test needs 5+ mocks, the code under test has too many dependencies. That's design feedback, not a mocking problem.
- Inject the clock (`now()` as a parameter/dependency). Tests that call the real clock become flaky at midnight, month-end, and DST.
- Verify **state/outputs**, not interactions ("was method X called with Y") — interaction tests break on refactor. Exception: the interaction *is* the contract (e.g., "sends exactly one email").

## The pyramid (as a default budget)

- **Many unit tests**: pure logic, milliseconds each, run on every save.
- **Some integration tests**: your code + real DB / real HTTP layer (testcontainers, in-memory servers). These catch what units can't: SQL typos, serialization mismatch, config errors.
- **Few end-to-end tests**: the 3–5 flows that make money (signup, checkout, core action). Anything more becomes a flaky maintenance tax.

For vibe-coded / AI-generated code specifically: prioritize integration tests — they verify the assembled behavior actually works, which is where generated code most often silently deviates from intent.

## Flaky tests

A flaky test is a production incident for your CI. Causes, in order of likelihood:
1. Time: real clock, timeouts too tight, sleep-based waiting → inject clock; await conditions, never `sleep(500)`.
2. Order dependence: shared state, leaked globals, DB rows from a previous test → isolate per-test.
3. Async races: assertions before work completes → await the actual signal (event, promise), not a delay.
4. External network in unit tests → mock it or move to integration tier.

Rule: quarantine or fix a flaky test the day it's discovered. A suite people retry is a suite people ignore.

## TDD — when it pays

Use test-first when: the requirements are crisp (parsers, calculations, validators, bugfixes), or the API design is unclear (writing the test first forces you to design the interface as a consumer). Skip test-first for exploratory/UI work — write tests once the shape stabilizes, and always before the merge.
