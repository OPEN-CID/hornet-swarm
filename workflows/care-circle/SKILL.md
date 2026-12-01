---
name: care-circle
description: "Set up elder care from needs map to schedule to proofed home. Use when care begins."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: senior-care
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "care begins, parent needs help"
  steps: "needs-parse, caregiver-plan, fall-proofing, care-quality-review"
---

## What I do

- needs map
- care schedule
- proofed home

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- care begins
- parent needs help

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `needs-parse` | Turn assessments and doctor notes into a needs map. Use when care needs change. Information only, professionals decide care. | artifact feeds step 2 |
| 2 | `caregiver-plan` | Build a caregiving schedule with helpers and backup coverage. Use when family shares care. Information only. | artifact feeds step 3 |
| 3 | `fall-proofing` | Fall-proof a home room by room with gear and costs. Use before or after a fall. | artifact feeds step 4 |
| 4 | `care-quality-review` | Audit care quality with observations and incident notes. Use monthly. ESCALATE on neglect, abuse, or medical red flags. Information only. | artifact feeds step 5 |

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
## Circle ready: needs mapped, schedule set, home proofed
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.