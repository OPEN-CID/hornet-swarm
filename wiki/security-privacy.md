# security-privacy



| Skill | Type | Use it when |
|---|---|---|
| `account-lockdown` | skill | Lock down email, bank, and social accounts after suspicious activity. Use when you suspect a hack. |
| `account-security-review` | skill | Audit accounts, devices, and sharing for security gaps with severity verdicts. Use for yearly cleanups. BLOCK on unknown sessions or missing 2FA on email and bank. |
| `backup-verify` | skill | Test that backups actually restore before you need them. Use quarterly or before big changes. |
| `breach-parse` | skill | Extract what was exposed, who is affected, and deadlines from breach notices. Use when you get a breach letter or alert. |
| `breach-response` | flow | Respond to a suspected hack from alert to locked-down accounts. Use when logins look wrong. |
| `privacy-playbook` | skill | Run weekly privacy hygiene across apps, browsers, and data brokers. Use when setting up or tightening privacy. |
| `security-translate` | skill | Turn breach notices, security alerts, and privacy prompts into plain language. Use when a warning is confusing. General info only. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
