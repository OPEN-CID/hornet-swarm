---
name: winback-run
description: "Win back churn from reasons to save scripts to help articles. Use when churn spikes."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: customer-success
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "churn spike, cancellation wave"
  steps: "ticket-parse, churn-save, support-quality-review, help-center-write"
---

## What I do

- reason ranking
- save scripts live
- deflector articles

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- churn spike
- cancellation wave

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `ticket-parse` | Extract real problems and frequency from support tickets. Use for weekly triage. | artifact feeds step 2 |
| 2 | `churn-save` | Run churn saves with reason-matched offers and scripts. Use when cancellation requests spike. | artifact feeds step 3 |
| 3 | `support-quality-review` | Audit support quality by scoring tickets on empathy, accuracy, and resolution. Use monthly. BLOCK on unresolved legal or safety issues. | artifact feeds step 4 |
| 4 | `help-center-write` | Write help-center articles that deflect tickets. Use for the top repeated questions. | artifact feeds step 5 |

How to run me:
1. Start at step 1. Load that skill fully (read its SKILL.md) and complete it.
2. Carry its artifact into the next step as input - never redo completed work.
3. If a step returns a NO-GO / FIX-FIRST / fail verdict, stop the play and fix it before continuing.
4. Review-type steps are gates: nothing moves past them red.

## Rules / Constraints

- MUST: run steps in order; each step's output is the next step's input.
- MUST: load the full SKILL.md of each step - summaries are not enough.
- MUST NOT: skip verification or review steps to go faster.
- MUST NOT: invent outputs for a step you did not run.

## Output format

```text
## Won back: cancel reasons known, saves run, deflectors published
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.