---
name: app-ship
description: "Ship a mobile app from spec to store listing to approved release. Use for launches."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: mobile-dev
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "launching an app, new release"
  steps: "app-spec-parse, push-plan, store-listing, app-review-prep"
---

## What I do

- fact sheet
- listing kit
- store approval

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- launching an app
- new release

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `app-spec-parse` | Extract buildable facts from app ideas and specs. Use before estimating or building. | artifact feeds step 2 |
| 2 | `push-plan` | Plan push notifications with triggers, copy, and opt-in flows. Use to lift retention without spam. | artifact feeds step 3 |
| 3 | `store-listing` | Write app-store listings with screenshots and keyword plans. Use before submitting. | artifact feeds step 4 |
| 4 | `app-review-prep` | Audit apps against store rules before submission. Use before every release. BLOCK on crashes, broken purchases, or privacy-label gaps. | artifact feeds step 5 |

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
## Shipped: spec parsed, listing ready, review passed, live
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.