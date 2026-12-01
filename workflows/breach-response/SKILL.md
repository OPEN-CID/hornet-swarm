---
name: breach-response
description: "Respond to a suspected hack from alert to locked-down accounts. Use when logins look wrong."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: security-privacy
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "suspected hack, strange login alerts"
  steps: "phishing-spot, account-lockdown, password-manager, backup-verify"
---

## What I do

- contained accounts
- passwords rotated
- monitoring on

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- suspected hack
- strange login alerts

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `phishing-spot` | Spot phishing with header and urgency checks. Use for suspicious mail. | artifact feeds step 2 |
| 2 | `account-lockdown` | Lock down email, bank, and social accounts after suspicious activity. Use when you suspect a hack. | artifact feeds step 3 |
| 3 | `password-manager` | Move all logins to a manager with 2FA recovery. Use for account security. | artifact feeds step 4 |
| 4 | `backup-verify` | Test that backups actually restore before you need them. Use quarterly or before big changes. | artifact feeds step 5 |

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
## Secured: suspicious activity contained, accounts locked, monitoring on
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.