---
name: sales-pipeline
description: "Build pipeline from funnel to lead magnet to customer interviews. Use when starting acquisition."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: sales-marketing
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "starting acquisition, empty pipeline"
  steps: "funnel-build, lead-magnet, customer-interviews, pricing-review"
---

## What I do

- live funnel
- converting magnet
- interview insights

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- starting acquisition
- empty pipeline

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `funnel-build` | Build a marketing funnel with conversion math and content per stage. Use when leads are random. | artifact feeds step 2 |
| 2 | `lead-magnet` | Design lead magnets with landing copy and follow-up emails. Use to grow an email list. | artifact feeds step 3 |
| 3 | `customer-interviews` | Run customer interviews that reveal real jobs-to-be-done. Use before building. | artifact feeds step 4 |
| 4 | `pricing-review` | Audit pricing against competitors and willingness to pay. Use before changing prices. Evidence required for every claim. | artifact feeds step 5 |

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
## Pipeline: funnel live, magnet converting, interviews booked
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.