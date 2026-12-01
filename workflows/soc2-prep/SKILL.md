---
name: soc2-prep
description: "Prepare for SOC 2 or similar certification from requirements to audit pack. Use 6 weeks before the audit."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: compliance
  version: 1.0.0
  author: hornet-swarm
  kind: workflow
  triggers: "certification coming up, enterprise deal requires SOC 2"
  steps: "policy-parse, audit-prep, compliance-review, security-audit"
---

## What I do

- requirement map
- evidence pack
- dry-run pass

This is a workflow: I play 4 skills in order, carrying each step's output into the next. Do not skip steps; each gate exists for a reason.

## When to use me

Use when:

- certification coming up
- enterprise deal requires SOC 2

Don't use when:

- You only need one of the steps below - load that skill directly instead.
- The situation changed mid-play - stop, restate, and re-plan rather than forcing the sequence.

## Workflow

The play, in order:

| # | Skill | Job | Handoff |
|---|---|---|---|
| 1 | `policy-parse` | Extract testable requirements and evidence needs from regulations or policies. Use before an audit or certification push. | artifact feeds step 2 |
| 2 | `audit-prep` | Assemble evidence and run a dry audit before the real one. Use 4 to 6 weeks before certification. | artifact feeds step 3 |
| 3 | `compliance-review` | Audit controls and evidence against a framework with severity verdicts. Use before signing attestations. BLOCK on missing evidence for critical controls. | artifact feeds step 4 |
| 4 | `security-audit` | Hunt OWASP-style vulnerabilities with severity and concrete fixes. Use when auditing auth, inputs, secrets, or before releases. | artifact feeds step 5 |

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
## Certified: evidence pack complete, dry-run clean, auditor ready
- Steps run: <names in order>
- Step artifacts: <one line each>
- Confidence: <high/medium/low + what would raise it>
```

## References

- Steps live in skills/<name>/SKILL.md (loaded on demand, never pasted here).
- If the play grows new branches, split it: propose a new workflow, don't bloat this one.