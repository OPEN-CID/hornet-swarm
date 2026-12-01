---
name: bill-fight
description: "Fight a medical bill from parsing to appeal to settled amount. Use for big or wrong bills."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: health-ops
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "big medical bill, wrong charges"
  steps: "bill-parse, insurance-translate, claim-appeal, care-cost-review"
---

## What I do

- error list
- appeal filed
- final amount

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- big medical bill
- wrong charges

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `bill-parse` | Extract line items and flag errors in medical bills and EOBs. Use before paying anything big. | artifact feeds step 2 |
| 2 | `insurance-translate` | Turn insurance benefits and EOBs into plain language. Use when bills confuse. General info only. | artifact feeds step 3 |
| 3 | `claim-appeal` | Appeal denied claims with evidence and letter drafts. Use within appeal deadlines. General info only. | artifact feeds step 4 |
| 4 | `care-cost-review` | Audit medical bills for errors and fair pricing before paying. Use for bills over your comfort threshold. BLOCK on duplicate or unreceived-service charges. | artifact feeds step 5 |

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
## Bill beaten: errors found, appeal filed, amount settled
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.