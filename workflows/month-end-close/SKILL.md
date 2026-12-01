---
name: month-end-close
description: "Close the month from receipts to reconciled books and payroll. Use at every month-end."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: accounting
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "month-end close, payroll week"
  steps: "receipt-parse, bookkeeping-setup, books-review, payroll-run"
---

## What I do

- transactions booked
- payroll paid
- close verdict

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- month-end close
- payroll week

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `receipt-parse` | Extract transactions from receipts and invoices into clean bookable rows. Use when catching up on books. | artifact feeds step 2 |
| 2 | `bookkeeping-setup` | Set up bookkeeping with a chart of accounts and monthly routine. Use when starting business books. | artifact feeds step 3 |
| 3 | `books-review` | Audit month-end close for reconciliations, missing receipts, and miscodes. Use before filing taxes or reporting. BLOCK on unreconciled bank balances. | artifact feeds step 4 |
| 4 | `payroll-run` | Run payroll with deductions, filings, and pay stubs. Use every pay period. Confirm filings with your provider. | artifact feeds step 5 |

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
## Closed: reconciled books, payroll paid, accountant pack ready
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.