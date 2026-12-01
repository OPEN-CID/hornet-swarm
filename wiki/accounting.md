# accounting



| Skill | Type | Use it when |
|---|---|---|
| `accounting-playbook` | skill | Run small-business accounting as a routine with weekly, monthly, and quarterly cadences. Use for year-round clean books. |
| `accounting-translate` | skill | Turn profit-loss statements, balance sheets, and ledgers into plain language. Use when financial reports are confusing. General info only. |
| `bookkeeping-setup` | skill | Set up bookkeeping with a chart of accounts and monthly routine. Use when starting business books. |
| `books-review` | skill | Audit month-end close for reconciliations, missing receipts, and miscodes. Use before filing taxes or reporting. BLOCK on unreconciled bank balances. |
| `month-end-close` | flow | Close the month from receipts to reconciled books and payroll. Use at every month-end. |
| `payroll-run` | skill | Run payroll with deductions, filings, and pay stubs. Use every pay period. Confirm filings with your provider. |
| `receipt-parse` | skill | Extract transactions from receipts and invoices into clean bookable rows. Use when catching up on books. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
