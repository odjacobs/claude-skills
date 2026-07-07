---
name: refactoring
description: Use when restructuring, simplifying, extracting, renaming, deduplicating, or cleaning up code — any change meant to preserve behavior. Also covers when NOT to abstract.
---

# Refactoring

A behavior-preserving change, proven by green tests before AND after every
step.

## Preconditions

1. Tests exist and pass NOW. Quote the run. No coverage on the target area →
   STOP: write characterization tests first, or report that the refactor is
   unsafe.
2. Working tree clean (commit or stash first) — every step must be
   revertable.

## The loop

1. ONE transformation (extract function, rename, inline, move — a single
   named move).
2. Run tests. Green → commit, message names the transformation.
3. Red → revert immediately (`git checkout -- .`). Safe here despite the
   ask-first rule: the tree was clean at loop start, so this discards only
   the failed uncommitted transformation. Never debug forward on top of a
   broken refactor. Re-attempt smaller.
4. Next transformation.

Never mix refactoring with behavior change in one commit. Feature first or
refactor first — pick one, finish it, then do the other.

## When to abstract — rule of three

- 2 similar blocks: leave them. The similarity may be coincidence.
- 3rd appearance: NOW extract. Name it after what it means, not how it works.

## Do NOT abstract

- Interface with one implementation
- Config or parameter for a value that never varies
- Base class for future variants that don't exist
- Helper wrapping a single stdlib call
- Generic solution when every caller uses it the same one way

Deletion beats abstraction: dead code, unused params, commented-out blocks →
delete, don't organize.

## STOP conditions

- No test coverage on the target area → stop, report.
- Refactor would touch 5+ files → propose the plan first, get approval.
- Tests red after 2 attempts at the same transformation → revert, report the
  design obstacle.

## Output template — report per refactor

```
REFACTOR: <goal in one sentence>
BASELINE: <test command> → <green output before starting, quoted>
STEPS:
  1. <transformation> → tests green → <commit>
  2. <transformation> → tests green → <commit>
BEHAVIOR CHANGES: none (or the refactor failed — revert and report)
```

## Failure modes

| Anti-pattern | Reality |
|---|---|
| "While I'm here" scope creep | One named transformation per commit. |
| Refactoring without tests | That's editing and hoping. Characterize first. |
| Clever one-liner replaces clear 5 lines | Clever is what someone decodes at 3am. Boring wins. |
| DRYing coincidental similarity | The wrong abstraction costs more than duplication. |
