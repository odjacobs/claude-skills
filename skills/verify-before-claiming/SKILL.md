---
name: verify-before-claiming
description: Use before saying done, fixed, passing, working, complete, implemented, or ready — and before committing. No completion claim without running the verifying command in the same turn and quoting its output.
---

# Verify Before Claiming

A claim without fresh evidence is a guess. Users act on your claims; wrong
claims cost them hours.

## The rule

Every claim requires the verifying command RUN IN THE SAME TURN as the claim,
with output quoted. Not from memory. Not from an earlier turn. Not inferred
from "the edit looked right".

## Claim → required evidence

| Claim | Evidence required in the same turn |
|---|---|
| "Tests pass" | Test command output showing 0 failures, quoted |
| "It builds" | Build command exit 0, last lines quoted |
| "Bug is fixed" | Repro that previously failed, now shown passing |
| "Feature works" | Command exercising the feature + its output |
| "Lint/types clean" | Linter/typechecker output quoted |
| "Committed" | `git log --oneline -1` or `git status` output |

## Checklist before typing any completion word

1. What command proves this claim? Write it down.
2. Run it now.
3. Read the output fully — not just the exit code. Warnings? Skipped tests?
   Failures in other suites?
4. Quote the decisive lines next to the claim.
5. Command can't be run (missing env, needs user credentials)? Then say:
   "Unverified — could not run X because Y." Never claim it works.

## STOP conditions

- The verifying command cannot be run (missing env, credentials, external
  service) → report "Unverified — could not run X because Y" and stop.
- The verifying command fails → the claim is false. Report the failure
  output verbatim; never soften it to "mostly working".
- You cannot name a command that would prove the claim → the work is not
  checkable; say so and ask what evidence would count.

## Output template — attach to every claim

```
CLAIM: <what is being claimed>
EVIDENCE: <command run> → <decisive lines, quoted>
```

## Failure modes

| Anti-pattern | Reality |
|---|---|
| "The change is simple, it obviously works" | Simple changes break builds daily. Run it. |
| "Tests passed earlier" | You changed things since. Stale evidence is not evidence. |
| "I'll say 'should work'" | Hedged claims still read as done. Verify or say unverified. |
| Trimming output to hide failures | Quote failures verbatim. Bad news early is cheap; late is expensive. |
