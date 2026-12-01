---
name: rental-buy
description: "Buy property from listing facts to deal math to vetted offer. Use for purchases."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: real-estate
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "buying property, rental purchase"
  steps: "listing-parse, rental-analyze, offer-worksheet, deal-review"
---

## What I do

- fact sheets
- deal verdict
- offer pack

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- buying property
- rental purchase

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `listing-parse` | Extract comparable facts from listings and disclosures. Use before touring or offering. | artifact feeds step 2 |
| 2 | `rental-analyze` | Analyze rental deals with cap rate, cash flow, and reserves. Use before offering on rentals. General info only. | artifact feeds step 3 |
| 3 | `offer-worksheet` | Build offer worksheets with contingencies and timelines. Use when ready to bid. Confirm with your agent. | artifact feeds step 4 |
| 4 | `deal-review` | Audit inspection reports and deal terms with repair math. Use during contingency. BLOCK on structural, mold, or title issues. | artifact feeds step 5 |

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
## Bought right: facts checked, math works, deal vetted
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.