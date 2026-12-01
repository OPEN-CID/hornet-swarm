---
name: product-launch
description: "Launch a feature from stories to tested UI to announcement. Use for product releases."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: product-ux
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "releasing a feature, product launch"
  steps: "user-story-write, wireframe-plan, usability-review, marketing-copy, content-review"
---

## What I do

- built stories
- usability verdict
- launch post

This is a workflow: I play 5 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- releasing a feature
- product launch

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `user-story-write` | Write user stories with testable acceptance criteria. Use when planning a feature. | artifact feeds step 2 |
| 2 | `wireframe-plan` | Plan wireframes with screens, flows, and usability test tasks. Use before visual design. | artifact feeds step 3 |
| 3 | `usability-review` | Audit usability sessions with task success rates and severity findings. Use before shipping UI. BLOCK on critical task failures. | artifact feeds step 4 |
| 4 | `marketing-copy` | Write landing pages and ads that convert. Use for launches and campaigns. | artifact feeds step 5 |
| 5 | `content-review` | Pre-publish review for clarity, claims, rights, and brand fit. Use before anything goes public. | artifact feeds step 6 |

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
## Launched: tested UI, story backlog done, announcement live
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.