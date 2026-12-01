# customer-success



| Skill | Type | Use it when |
|---|---|---|
| `churn-save` | skill | Run churn saves with reason-matched offers and scripts. Use when cancellation requests spike. |
| `help-center-write` | skill | Write help-center articles that deflect tickets. Use for the top repeated questions. |
| `success-playbook` | skill | Run customer success with health scores, onboarding, and QBRs. Use to cut churn systematically. |
| `support-quality-review` | skill | Audit support quality by scoring tickets on empathy, accuracy, and resolution. Use monthly. BLOCK on unresolved legal or safety issues. |
| `support-translate` | skill | Turn support policies and SLAs into plain language for customers. Use when policies cause confusion. |
| `ticket-parse` | skill | Extract real problems and frequency from support tickets. Use for weekly triage. |
| `winback-run` | flow | Win back churn from reasons to save scripts to help articles. Use when churn spikes. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
