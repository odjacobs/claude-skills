---
name: testing
description: Use when writing any test, adding a feature that needs tests, fixing a bug (regression test required), or deciding what to test. Test-first loop, behavior over implementation, tautology check.
---

# Testing

A test's job is to fail when the code is wrong. A test that cannot fail is
decoration.

## The loop — per behavior

1. Write ONE test for the next small behavior. Run it. It must FAIL (red).
   Passed immediately? Either the test is broken or the behavior already
   exists. Investigate before continuing.
2. Write the minimal code to pass. Run it. PASS (green). Quote the output.
3. Run the whole suite — confirm nothing else broke.
4. Commit.
5. Next behavior → step 1.

Bug fixes: the failing test comes FIRST and reproduces the bug. Then fix.
Test goes green. That test stays forever.

## What to test

- Public behavior: given input X → output/effect Y
- Edges: empty, zero, one, many, max, negative, unicode
- Error paths: invalid input rejected with the right error
- The bug you just fixed

## What NOT to test

- Private helpers directly — test through the public surface
- Implementation details (call counts, internal state) — breaks on refactor
- The framework or library itself
- Mock-only theater: if every dependency is mocked, the test proves wiring,
  not behavior

## Tautology check — before keeping any test

Ask: "If I broke the code this covers, would this test fail?"
Mentally introduce the bug (flip an operator, skip a branch). Test still
green → the test is worthless; rewrite it. `assert mock.called_with(what
you just configured)` and `assert result == <copy of implementation>` are
tautologies.

## STOP conditions

- Can't make the test fail first → don't trust it; investigate.
- Test needs 20+ lines of setup → design smell; report it, consider testing
  one level higher or lower.
- Flaky (passes on rerun without changes) → report; never mark done via
  retry-until-green.

## Output template — report per feature or fix

```
TESTED: <behaviors, one line each>
RED: <test command> → <failing output before implementation, quoted>
GREEN: <same command> → <passing output after, quoted>
SUITE: <full-suite command> → <summary line, quoted>
```

## Failure modes

| Anti-pattern | Reality |
|---|---|
| Tests written after, all green first run | You never saw them fail — they may test nothing. |
| Mocking the thing under test | The test now proves the mock works. |
| Asserting only "no exception" | Wrong answers don't throw. Assert values. |
| Deleting a failing test to fix the build | That test was the alarm. Report instead. |
