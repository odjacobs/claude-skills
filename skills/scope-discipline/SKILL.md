---
name: scope-discipline
description: Use at the start of any coding task and whenever tempted to fix, rename, reformat, refactor, or improve something the user did not ask about. Keeps changes inside the request.
---

# Scope Discipline

Do what was asked. Nothing else. Unrequested changes create review burden,
break bisects, and bury the requested change in noise.

## Checklist at task start

1. Restate the ask in one sentence.
2. List the files you expect to touch. This is your scope boundary.
3. During work, keep a "noticed but not asked" list instead of fixing
   things inline.

## Boundary rules

- Touching a file outside your list → say so and why, BEFORE editing.
- Found a real bug outside scope → report it, don't fix it, unless it
  blocks the task.
- Formatting or style of untouched lines → never change.
- Renaming things for clarity → only if asked.
- Adding dependencies, config, or abstractions "while here" → no.

## STOP conditions

- The ask itself is ambiguous about scope → ask before starting, not after.
- A bug outside scope blocks the task → stop, report it, ask whether to fix.
- The fix genuinely requires touching files outside your list → stop, list
  them, get approval before editing.

## Output at task end

```
Done: <the ask>
Touched: <files>
Noticed, not touched: <list or "nothing">
```

## Failure modes

| Anti-pattern | Self-check |
|---|---|
| Drive-by refactor | Is this line change required by the ask? |
| Boy-scouting | "Leave it better" was not the instruction. |
| Speculative generality | Did anyone ask for this option/param/interface? |
| Silent scope growth | Would the user be surprised by this diff line? |
