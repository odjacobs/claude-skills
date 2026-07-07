---
name: stop-and-replan
description: Use when a fix attempt failed, when retrying something, when the same error appears again, when stuck or going in circles, or before trying "one more thing". Enforces attempt budgets so failed approaches get reported instead of silently looped.
---

# Stop and Re-plan

Frontier models feel when they are stuck. You must count instead of feel.

## Rules

1. Before your FIRST fix attempt on any problem, write an attempt header in
   your response: `Attempt 1/3 — hypothesis: <one sentence> — proof it worked
   will be: <command + expected output>`.
2. Run the attempt. Run the proving command. Quote real output.
3. Failed? Write one sentence: why this hypothesis was wrong. Then either:
   - New hypothesis → `Attempt 2/3 — ...`
   - Same hypothesis, tweaked → NOT allowed unless you can name what new
     information justifies the tweak.
4. After `Attempt 3/3` fails → STOP. There is no attempt 4.

## STOP conditions (any one triggers)

- 3 failed attempts on the same problem.
- Same error text seen after 2 different fixes.
- About to re-run an unchanged command hoping for a different result.
- You cannot explain in one sentence why your last change should have worked.
- You are editing a file you have not read.

## When stopped, report exactly this

```
STUCK: <problem in one sentence>
Tried:
  1. <hypothesis> → <what happened>
  2. <hypothesis> → <what happened>
  3. <hypothesis> → <what happened>
Ruled out: <what these failures prove>
Need: <decision or information required to continue>
```

## Failure modes — self-check before every attempt

| Anti-pattern | Check |
|---|---|
| Silent looping | Does this response contain an `Attempt N/3` header? |
| Shotgun fixes | Am I changing more than one thing this attempt? |
| Hope-driven retry | Is anything different from the last run? What exactly? |
| Sunk-cost digging | Would starting over be faster than attempt 3? |
