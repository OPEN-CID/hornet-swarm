---
name: wardrobe-refresh
description: "Refresh a wardrobe from closet sort to capsule to buy list. Use each season."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: fashion-style
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "seasonal refresh, nothing to wear"
  steps: "closet-parse, capsule-build, color-match, wardrobe-review"
---

## What I do

- sorted closet
- capsule plan
- buy list

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- seasonal refresh
- nothing to wear

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `closet-parse` | Sort a closet inventory into keep, tailor, donate, and replace. Use for seasonal refreshes. | artifact feeds step 2 |
| 2 | `capsule-build` | Build a capsule wardrobe with outfit math and a shopping list. Use for simpler mornings. | artifact feeds step 3 |
| 3 | `color-match` | Match colors to skin tone with palettes and combos. Use when colors wash you out. | artifact feeds step 4 |
| 4 | `wardrobe-review` | Audit a wardrobe for gaps, wear, and cost-per-wear. Use before shopping seasons. | artifact feeds step 5 |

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
## Refreshed: closet sorted, capsule built, buy list set
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.