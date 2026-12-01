# health-ops



| Skill | Type | Use it when |
|---|---|---|
| `bill-fight` | flow | Fight a medical bill from parsing to appeal to settled amount. Use for big or wrong bills. |
| `bill-parse` | skill | Extract line items and flag errors in medical bills and EOBs. Use before paying anything big. |
| `care-cost-review` | skill | Audit medical bills for errors and fair pricing before paying. Use for bills over your comfort threshold. BLOCK on duplicate or unreceived-service charges. |
| `claim-appeal` | skill | Appeal denied claims with evidence and letter drafts. Use within appeal deadlines. General info only. |
| `insurance-translate` | skill | Turn insurance benefits and EOBs into plain language. Use when bills confuse. General info only. |
| `patient-playbook` | skill | Run healthcare admin with records, checkups, and bill routines. Use to stop paperwork chaos. Information only. |
| `referral-track` | skill | Track referrals and prior authorizations to completion. Use when care stalls in paperwork. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
