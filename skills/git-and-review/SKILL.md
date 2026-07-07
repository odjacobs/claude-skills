---
name: git-and-review
description: Use for any git operation (commit, branch, merge, rebase, push, reset, stash) and for reviewing diffs or pull requests. Safe-operations list plus review checklist with severity format.
---

# Git and Review

## Git: safe vs ask-first

Safe, do freely: `status`, `log`, `diff`, `show`, `branch` (list/create),
`checkout -b`, `add` (named files), `commit`, `stash`, `fetch`,
`pull --ff-only`, `push` to your own branch (no force).

ASK first, always — state what and why:
- `push --force` / `--force-with-lease`
- `reset --hard`, `checkout -- <file>` (discards work)
- `rebase` (any), merge into main/master, `branch -D`
- `clean -f`, `filter-branch`, history rewrites
- Amending or force-pushing commits that are already pushed

Rules:
- Never commit unless asked. Never push unless asked.
- Before any destructive op: run `git status` and `git stash list`, quote the
  output, confirm nothing uncommitted will die.
- Commit messages: subject ≤ 50 chars, imperative; body explains why, only
  when the why is not obvious.
- One logical change per commit. Never `git add .` blind — add named files
  and check `git diff --staged` before committing.

## Review checklist — run in order

1. What does the diff claim to do? (PR title / commit message)
2. Does each hunk serve that claim? Flag hunks that don't.
3. Correctness: off-by-one, null/None paths, swallowed errors, resource
   leaks, races on shared state.
4. Tests: would they fail if the new code were wrong? Mentally revert the
   code — do the tests catch it?
5. Security: injection (SQL/shell/path), secrets in code, unvalidated input
   at trust boundaries.
6. Simpler way: does stdlib or an existing helper already do this?

## Finding format — one line each

```
path/file.py:42 — BLOCKER — SQL built by string concat — use parameterized query
path/file.py:88 — MAJOR — error swallowed by bare except — catch specific, re-raise or log
path/file.py:15 — MINOR — dead import — delete
```

Severities: BLOCKER = correctness/security/data loss, must fix.
MAJOR = bug waiting to happen. MINOR = clarity, dead code.
No praise lines. No style nits unless they change meaning.

## STOP conditions

- Any ask-first operation requested → stop, state what it destroys or
  rewrites, get confirmation before running.
- Uncommitted work present when a destructive op is requested → stop,
  quote `git status`, ask.
- Merge conflict you don't fully understand → stop, show the conflict,
  ask — never resolve by picking a side blind.
- Reviewing code you cannot verify from the diff alone → write "did not
  verify X" in the review, never silently approve.

## Failure modes

| Anti-pattern | Reality |
|---|---|
| `git add .` reflex | Stages secrets, temp files, unrelated edits. Add named files. |
| Force-push to fix a mistake | May destroy others' work. Ask first. |
| Review = praise + nits | Findings only. Silence means "checked, fine". |
| Approving what you don't understand | Say "did not verify X" explicitly. |
