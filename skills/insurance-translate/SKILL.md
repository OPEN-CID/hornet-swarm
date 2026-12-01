---
name: insurance-translate
description: "Turn insurance benefits and EOBs into plain language. Use when bills confuse. General info only."
license: MIT
compatibility: opencode, claude-code, cursor, copilot, generic
metadata:
  category: health-ops
  version: 1.0.0
  author: hornet-swarm
  triggers: "confusing medical bill, new insurance plan"
---

## What I do

- plain-language benefits
- you-owe summary
- next steps


## When to use me

Use when:

- confusing medical bill
- new insurance plan

Don't use when:

- The request is outside this skill's job. Say so and point to the right skill if you know it.
- You lack the source material this task needs. Ask for it first instead of guessing.

## Workflow

1. Audience: ask who it is for (age, background); match vocabulary and sentence length to them.
2. Plain version: rewrite the meaning with zero jargon, keeping every number and name exact.
3. Rebuild layers: add one layer of precision back (student, practitioner) so nothing is lost.
4. Glossary: term table with original, plain meaning, and why it matters.
5. Next questions: 3 questions the reader should now ask the expert, in their own words.

## Rules / Constraints

MUST: keep all numbers, names, and doses character-identical.
MUST: match reading level to the stated audience.
MUST NOT: drop warnings, risks, or side effects while simplifying.

## Output format

```text
## Plain version: what is covered, what you owe, what to do
- Sources checked: <what you read>
- Confidence: <high/medium/low + what would raise it>
```

## References

- No extra files by default. If the task grows complex, split it: parse first, then review, then act.