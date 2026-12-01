---
name: bookkeeping-setup
description: "Set up bookkeeping with a chart of accounts and monthly routine. Use when starting business books."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: accounting
  version: 1.0.0
  author: hornet-swarm
  triggers: "starting business books, messy finances"
---

## What I do

- chart of accounts
- monthly routine
- tool setup


## When to use me

Use when:

- starting business books
- messy finances

Don't use when:

- The request is outside this skill's job. Say so and point to the right skill if you know it.
- You lack the source material this task needs. Ask for it first instead of guessing.

## Workflow

1. Inspect: gather the real inputs first (files, numbers, constraints); restate what you found.
2. Plan: propose the approach and the definition of done; ask clarifying questions when ambiguous.
3. Execute: do the work in smallest verifiable steps, cheapest test first.
4. Verify: check the result against the definition of done; show evidence, not claims.

## Rules / Constraints

MUST: verify inputs before acting; smallest steps first.
MUST: show evidence for the result.
MUST NOT: invent sources, URLs, or data.

## Output format

```text
## Books setup: chart of accounts, monthly routine, tool picks
- Sources checked: <what you read>
- Confidence: <high/medium/low + what would raise it>
```

## References

- No extra files by default. If the task grows complex, split it: parse first, then review, then act.