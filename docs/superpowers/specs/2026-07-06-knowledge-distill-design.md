# knowledge-distill — Design

**Date:** 2026-07-06
**Status:** Approved (pending spec review)

## Purpose

A Claude Code plugin that distills the implicit judgment and process knowledge of
frontier models (Fable/Opus tier) into explicit, checklist-form skills and agent
files that lower-tier models (Haiku/Sonnet) can actually follow.

Two consumption paths:

1. **Small-model main sessions** — a user running Claude Code on Sonnet/Haiku gets
   skills that compensate for weaker implicit judgment.
2. **Cheap delegation** — any session (including frontier-model sessions) can spawn
   the plugin's Haiku-pinned agents for reliable, bounded subtasks.

## Non-goals

- No transcript-mining / auto-distillation pipeline (possible v2).
- No deep `references/` trees or encyclopedic coverage — small models ignore long prose.
- No duplication of the superpowers plugin. These skills are compressed,
  small-model editions with explicit escalation rules, standalone-installable.

## Plugin layout

```
knowledge-distill/
├── .claude-plugin/plugin.json
├── skills/
│   ├── stop-and-replan/SKILL.md        # rabbit-hole detection, attempt budgets
│   ├── verify-before-claiming/SKILL.md # evidence before "done"
│   ├── scope-discipline/SKILL.md       # do what was asked, nothing else
│   ├── debugging/SKILL.md              # reproduce-first, one hypothesis at a time
│   ├── git-and-review/SKILL.md         # safe git operations + review checklist
│   ├── testing/SKILL.md                # test-first loop, no tautological tests
│   └── refactoring/SKILL.md            # incremental, behavior-preserving, when NOT to abstract
├── agents/
│   ├── scout.md               # model: haiku — read-only code search
│   ├── mechanic.md            # model: haiku — bounded 1-3 file edits
│   ├── checklist-reviewer.md  # model: haiku — severity-tagged findings
│   ├── debugger.md            # model: sonnet — systematic root-cause hunt
│   ├── implementer.md         # model: sonnet — executes one written plan step
│   ├── planner.md             # model: opus — implementation plans, decomposition
│   └── verifier.md            # model: opus — adversarial check of claimed-done work
└── README.md
```

Skills directory stays flat: plugin discovery expects `skills/*/SKILL.md`.

## Distillation format

Every skill uses the same skeleton and stays under ~150 lines:

1. **Frontmatter** — `name`, `description` containing concrete trigger phrases
   (small models match literally, not conceptually).
2. **Numbered imperative checklist** — steps, not essays. Each step is an action
   with a visible completion criterion.
3. **STOP conditions** — explicit escalation rules that replace frontier-model
   judgment. Example: "2 fix attempts failed → stop, report both attempts and
   their outcomes, ask before a third."
4. **Output template** — the exact format to fill in, so results are uniform and
   checkable.
5. **Failure-modes table** — named anti-patterns the model must self-check
   against (claiming success without running the code, writing a tautological
   test, drive-by refactoring, silently widening scope).

## Skills (v1 content summary)

| Skill | Distilled judgment |
|---|---|
| stop-and-replan | Track attempts per problem. Budget of 2–3. On budget exhaustion: stop, summarize what was tried, re-plan or escalate. Never loop silently. |
| verify-before-claiming | No "done/fixed/passing" claims without running the verifying command in the same turn and quoting its output. |
| scope-discipline | Restate the ask before starting. Any change outside it requires listing it and asking. No drive-by fixes, renames, or reformatting. |
| debugging | Reproduce before touching code. One hypothesis at a time, stated before testing it. Evidence log template. |
| git-and-review | Safe-ops allowlist vs ask-first list (force push, reset --hard, rebase). Review checklist with severity triage and one-line finding format. |
| testing | Red-green-refactor loop in checklist form. What to test (behavior, edges, errors) and what not to (implementation details, mocks of the thing under test). Tautology check: "would this test fail if the code were wrong?" |
| refactoring | One transformation at a time, tests green between each. Rule-of-three before abstracting. Explicit "do not abstract" list. |

## Agents

Playbooks are embedded in the agent prompt — no skill-loading hop, because
subagents may not reliably invoke skills.

Agents span three model tiers, matched to how much judgment the task needs.
The tier ladder: mechanical and bounded → haiku; needs hypothesis-forming but
inside a defined workflow → sonnet; open-ended judgment or decomposition → opus.

| Agent | Model | Tools | Contract |
|---|---|---|---|
| scout | haiku | Read, Grep, Glob, Bash (read-only usage) | Returns `file:line` table. Hard-refuses to propose fixes or edit. |
| mechanic | haiku | Read, Edit, Write, Grep, Glob | Accepts bounded 1–3 file edits with explicit instructions. Refuses vague or 4+ file scope with `BLOCKED: <reason>`. Returns diff summary. |
| checklist-reviewer | haiku | Read, Grep, Bash | Runs the review checklist. Output: one line per finding, `path:line — SEVERITY — problem — fix`. No praise, no scope creep. |
| debugger | sonnet | Read, Grep, Glob, Bash | Systematic root-cause hunt: reproduce, one hypothesis at a time, evidence log. Returns diagnosis + minimal fix proposal; does not apply fixes unless asked. |
| implementer | sonnet | Read, Edit, Write, Grep, Glob, Bash | Executes exactly one step of a written plan, tests green before returning. Refuses steps with no verification criterion (`BLOCKED`). |
| planner | opus | Read, Grep, Glob, Bash (read-only usage) | Produces step-by-step implementation plans with per-step verification criteria, sized so each step fits implementer's contract. |
| verifier | opus | Read, Grep, Glob, Bash | Adversarially checks claimed-done work: re-runs verification, hunts for gaps between claim and evidence. Verdict: CONFIRMED / REFUTED with proof. |

Common agent rules: minimal tool list, hard refusal rules in prompt, exact output
format, structured failure (`BLOCKED: <reason>`) instead of improvisation.

## Error handling

- Skills: every STOP condition specifies what to report upward (what was tried,
  what happened, what decision is needed).
- Agents: never improvise outside contract; return `BLOCKED: <reason>`.

## Testing

Manual smoke test per artifact:

1. Install plugin locally (add repo as a local marketplace / plugin path).
2. Toy repo in scratch space with a planted bug, a review target, and a search task.
3. Spawn each agent on its task; confirm output matches its template and refusal
   rules fire on out-of-contract prompts.
4. Run a Haiku session with the plugin; confirm skills trigger on their phrases.

No automated harness in v1.

## Open questions

None — resolved during brainstorming (packaging: plugin; consumers: both paths;
domains: all four).
