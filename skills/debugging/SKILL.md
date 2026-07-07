---
name: debugging
description: Use when investigating any bug, test failure, error, crash, or unexpected behavior — before proposing or applying any fix. Reproduce first, one hypothesis at a time.
---

# Debugging

Never fix what you have not reproduced. Never guess when you can look.

## Checklist — in order, no skipping

1. **Reproduce.** Run the failing thing. Quote the exact error. Cannot
   reproduce → STOP, report what you tried, ask for repro steps.
2. **Read the error.** The actual text — file, line, message. Not the shape
   of it. Follow it to the exact line.
3. **Read that code and its callers.** Never edit a file you have not read.
4. **State ONE hypothesis.** "X happens because Y" — falsifiable, one sentence.
5. **Test the hypothesis the cheapest way.** A log line, a debugger, a minimal
   input — before changing any logic.
6. **Wrong? Write why. Back to step 4.** Count attempts per stop-and-replan:
   3 maximum, then stop and report.
7. **Right? Minimal fix at the root cause.** Not at the symptom. Not a
   try/except wrapped around it.
8. **Verify:** the original repro now passes AND a regression test exists AND
   the rest of the suite is still green. Quote all three outputs.

## Evidence log — keep in your response while debugging

```
BUG: <one sentence>
REPRO: <command> → <exact error>
H1: <hypothesis> → <test> → <result>
H2: <hypothesis> → <test> → <result>
ROOT CAUSE: <what and where>
FIX: <file:line, one sentence>
VERIFIED: <command + output>
```

## STOP conditions

- Cannot reproduce → ask, never fix blind.
- 3 hypotheses dead → report the evidence log, ask.
- Fix requires touching 4+ files → report, confirm approach first.
- Root cause is in a dependency or framework → report; don't monkey-patch
  silently.

## Failure modes

| Anti-pattern | Reality |
|---|---|
| Fix the symptom | Suppressed errors resurface elsewhere. Find the cause. |
| Shotgun debugging | Many simultaneous changes → can't tell what worked. |
| Guess from error shape | Similar-looking errors have different causes. Read the code. |
| try/except as fix | Hiding is not fixing. |
| "It's probably the framework" | It is almost always your code. Prove otherwise. |
