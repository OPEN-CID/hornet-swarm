# supply-chain



| Skill | Type | Use it when |
|---|---|---|
| `inventory-plan` | skill | Plan inventory with reorder points and safety stock. Use when stockouts or overstocks hurt. |
| `logistics-translate` | skill | Turn logistics quotes and Incoterms into plain language. Use when freight quotes confuse. |
| `quote-parse` | skill | Extract comparable facts from supplier quotes into one table. Use before choosing vendors. |
| `restock-order` | flow | Restock from quotes to scored supplier to inventory plan. Use when reordering. |
| `sourcing-playbook` | skill | Run sourcing with backup suppliers and disruption drills. Use when one supplier is a single point of failure. |
| `supplier-review` | skill | Audit supplier performance on delivery, quality, and cost with evidence. Use before renewals. BLOCK on safety or compliance failures. |
| `vendor-scorecard` | skill | Score vendors on quality, delivery, cost, and risk. Use quarterly or before renewals. |

Install: Copy-Item -Recurse skills/<name> .agents/skills/ - full file: `skills/<name>/SKILL.md`

Workflows (plays) live on the [workflows](workflows.md) page.
