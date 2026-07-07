# knowledge-distill

Frontier-model judgment, distilled into artifacts lower-tier models can actually follow:

- **Skills** — checklist-form process knowledge (attempt budgets, evidence rules,
  scope boundaries) that replaces the implicit judgment big models apply and small
  models skip. Each skill: numbered checklist, explicit STOP/escalate conditions,
  an output template, and a failure-modes table.
- **Agents** — subagent definitions pinned to the cheapest model tier that can do
  the job, each with its playbook embedded in the prompt, minimal tool lists, and
  hard refusal rules (`BLOCKED: <reason>` instead of improvising).

## Install

From GitHub, in any Claude Code session:

```
/plugin marketplace add odjacobs/claude-skills
/plugin install knowledge-distill@knowledge-distill
```

Or from a local clone:

```
git clone git@github.com:odjacobs/claude-skills.git
/plugin marketplace add /path/to/claude-skills
/plugin install knowledge-distill@knowledge-distill
```

Private-repo note: manual installs use your existing git credentials; background
auto-updates need `GITHUB_TOKEN` (or `GH_TOKEN`) set in your environment.

## Skills

| Skill | Distilled judgment |
|---|---|
| stop-and-replan | Attempt budgets; stop and report instead of silently looping |
| verify-before-claiming | No done/fixed/passing claims without fresh quoted evidence |
| scope-discipline | Do what was asked; report, don't fix, the rest |
| debugging | Reproduce first; one hypothesis at a time; evidence log |
| git-and-review | Safe-ops vs ask-first git list; severity-tagged review checklist |
| testing | Red-green loop; behavior over implementation; tautology check |
| refactoring | One transformation at a time; rule of three; do-not-abstract list |

## Agents

Tier ladder: mechanical and bounded → haiku; hypothesis-forming inside a defined
workflow → sonnet; open-ended judgment or decomposition → opus.

| Agent | Model | Job |
|---|---|---|
| scout | haiku | Read-only code search → file:line table |
| mechanic | haiku | Bounded 1-3 file edits, refuses scope creep |
| checklist-reviewer | haiku | Severity-tagged one-line review findings |
| debugger | sonnet | Root-cause hunt → diagnosis + fix proposal |
| implementer | sonnet | Executes one plan step, tests green |
| planner | opus | Implementation plans with per-step verification |
| verifier | opus | Adversarial check of claimed-done work |
