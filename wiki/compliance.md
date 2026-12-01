# compliance



| Skill | Type | Use it when |
|---|---|---|
| `audit-prep` | skill | Assemble evidence and run a dry audit before the real one. Use 4 to 6 weeks before certification. |
| `compliance-playbook` | skill | Run compliance as a routine with control checks and renewal dates. Use when staying certified year-round. |
| `compliance-review` | skill | Audit controls and evidence against a framework with severity verdicts. Use before signing attestations. BLOCK on missing evidence for critical controls. |
| `gdpr-checklist` | skill | Handle GDPR data requests, consent records, and deletion workflows. Use when customers exercise privacy rights. General info only. |
| `policy-parse` | skill | Extract testable requirements and evidence needs from regulations or policies. Use before an audit or certification push. |
| `regulation-translate` | skill | Turn GDPR, SOC 2, or HIPAA requirements into plain language. Use when a regulation first lands on your desk. General info only, confirm with counsel. |
| `soc2-prep` | flow | Prepare for SOC 2 or similar certification from requirements to audit pack. Use 6 weeks before the audit. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
