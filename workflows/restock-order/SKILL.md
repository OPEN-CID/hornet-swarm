---
name: restock-order
description: "Restock from quotes to scored supplier to inventory plan. Use when reordering."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: supply-chain
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "reordering stock, new supplier needed"
  steps: "quote-parse, vendor-scorecard, supplier-review, inventory-plan"
---

## What I do

- quote winner
- supplier verdict
- reorder points

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- reordering stock
- new supplier needed

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `quote-parse` | Extract comparable facts from supplier quotes into one table. Use before choosing vendors. | artifact feeds step 2 |
| 2 | `vendor-scorecard` | Score vendors on quality, delivery, cost, and risk. Use quarterly or before renewals. | artifact feeds step 3 |
| 3 | `supplier-review` | Audit supplier performance on delivery, quality, and cost with evidence. Use before renewals. BLOCK on safety or compliance failures. | artifact feeds step 4 |
| 4 | `inventory-plan` | Plan inventory with reorder points and safety stock. Use when stockouts or overstocks hurt. | artifact feeds step 5 |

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
## Restocked: quotes compared, supplier picked, inventory set
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.