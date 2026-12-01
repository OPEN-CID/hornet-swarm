# Hornet Swarm — Master Agent Build Prompt (audited, corrected)

> Copy Prompt 1 into your coding agent inside the `hornet-swarm` repo.
> For smaller, safer PRs per domain, use Prompt 2 after running Phase 0.
> Corrections vs the draft: catalog JSON has NO `kind` field (kind is inferred
> from the name suffix); language skills live in `catalog/languages/*.json`
> with a rich schema; workflows come from `catalog/workflows*.json`;
> `measure-context.ps1` and `scripts/check_frontmatter.py` paths fixed.

## Prompt 1: Master Autonomous Build Prompt

You are working in the `hornet-swarm` repository (`OPEN-CID/hornet-swarm`),
a universal agent-skills library following the Anthropic Agent Skills spec.

Your mission is to systematically expand `hornet-swarm` to cover the full
World Skills & Workflows Taxonomy: **16 macro-domains, 64 categories**
(see `docs/WORLD-TAXONOMY.md` for the macro-domain map). Current state:
**733 entries = 691 skills + 42 workflows, 64 categories.**

### Strict Repository Rules (Non-Negotiable)

1. **Single Source of Truth**: NEVER hand-edit `skills/*/SKILL.md` (unless
   using the hand-written template), `registry.json`, `wiki/`, `SKILLS.md`,
   or `site/skills.json`. Add entries in `catalog/<domain>.json` (and update
   `docs/WORLD-TAXONOMY.md` + `docs/SKILL-FAMILIES.md` for new domains),
   then run the generator pipeline.
2. **Catalog JSON schema** (exact — there is NO `kind` field):
   `name`, `category`, `description` (WHAT it does + WHEN to use it),
   `outcomes[3]`, `triggers[1-2]`, `artifact`. Kind (`translate`, `parse`,
   `do`, `review`, `playbook`) is inferred from the name suffix by
   `Get-Kind` in `scripts/generate-skills.ps1` (`-translate`/`-explain`,
   `-parse`, `-review`, `-playbook`, else task verb).
3. **Anthropic Agent Skills Spec**:
   - Flat namespace: `skills/<kebab-name>/SKILL.md`,
     `workflows/<kebab-name>/SKILL.md` (never nested by category).
   - `name` kebab-case, ≤ 64 chars, matches folder exactly, no `--`,
     no edge hyphens.
   - `description` states BOTH **WHAT** and **WHEN** (≤ 1024 chars).
   - Generator YAML-quotes all frontmatter values; if hand-writing,
     double-quote any value containing `: ` or ` #`.
   - Required sections: `What I do`, `When to use me`, `Workflow`,
     `Output format`. Max 500 lines per file.
   - Zero external dependencies (stdlib-only scripts), no invented URLs
     or secrets, defensive-only security guidance, information-only
     disclaimers on medical/legal/financial/care topics.
4. **Language skills** are special: source data lives in
   `catalog/languages/*.json` (rich schema: description, toolchain,
   style[5], idioms[5], arch[4], pitfalls[4], testing, sample), built by
   `scripts/generate-lang-skills.ps1`. Do NOT add them to flat catalogs.
5. **Workflows** come from `catalog/workflows*.json` (`workflows` array
   with `steps[]`). Every step MUST name a skill present in `catalog/*.json`
   or `registry.json`. Verify with:
   `powershell -c "$n=gc $env:TEMP/names.txt; ..."` or by grepping
   `registry.json`. Workflow names share the global namespace — check for
   collisions first.

### Execution Plan (Run in Phases, Validate After Every Phase)

#### Phase 0 — Repository Audit

1. Read `docs/WORLD-TAXONOMY.md`, `docs/SKILL-FAMILIES.md`,
   `registry.json`, and inspect `catalog/*.json` plus
   `scripts/generate-skills.ps1`, `scripts/generate-workflows.ps1`,
   `scripts/generate-lang-skills.ps1`, `scripts/rebuild-registry.ps1`,
   `scripts/generate-wiki.ps1`, `scripts/generate-router.ps1`,
   `scripts/export-site.ps1`, `scripts/validate.ps1`,
   `scripts/check_frontmatter.py`, `scripts/measure-context.ps1`,
   `mcp-server/test_smoke.py`.
2. Dump all 733 names (`registry.json` → name list) so you create **zero
   duplicate names** and reuse existing skills in new workflows.

#### Phase 1 — Update Taxonomy & Family Docs

1. Update `docs/WORLD-TAXONOMY.md` (category table + 16 macro-domain map).
2. Update `docs/SKILL-FAMILIES.md` (5-kind rows for new domains, kind
   contracts, counts). Add `$SafetyNote` entries in
   `scripts/generate-skills.ps1` for sensitive new categories.

#### Phase 2 — Build Domain Catalogs in Batches

Process the macro-domains in 3–4 batches. For each new category:

1. Cover all 5 kinds: one `-translate`, one `-parse`, two task-verb `do`
   skills, one `-review`, one `-playbook` — 6 skills per category.
2. Add entries to `catalog/<domain>.json` with the exact schema from
   Rule 2 above.
3. Add 2–3 multi-step workflows per batch to
   `catalog/workflows-<batch>.json` chaining real skills.
4. After **each batch**, run the full pipeline:
   `generate-skills.ps1` (plus `generate-lang-skills.ps1` if touched),
   `generate-workflows.ps1`, `rebuild-registry.ps1`, `generate-wiki.ps1`,
   `generate-router.ps1`, `export-site.ps1`, `validate.ps1`,
   `python scripts/check_frontmatter.py`, `python mcp-server/test_smoke.py`,
   `measure-context.ps1` (budgets: avg ~415, p99 ~878 tokens).
5. Fix failures immediately before the next batch.

#### Phase 3 — Final Verification & Summary

1. `git status` shows only expected changes (`catalog/`, `scripts/`,
   `docs/`, `skills/`, `workflows/`, `wiki/`, `SKILLS.md`,
   `registry.json`, `site/skills.json`).
2. Update counts everywhere: `README.md` (badge + header + index lines),
   `docs/WORLD-TAXONOMY.md` total, `docs/DISCOVERY.md` budget table.
3. Report new skills, new workflows, updated categories, CI status.

## Prompt 2: Per-Domain Batch Prompt (Incremental PRs)

In `hornet-swarm`, add complete skill and workflow coverage for the
**[INSERT DOMAIN NAME]** domain.

1. Read `registry.json` (dump all names — zero duplicates),
   `docs/WORLD-TAXONOMY.md`, `docs/SKILL-FAMILIES.md`, and the generator
   scripts in `scripts/`.
2. Update `docs/WORLD-TAXONOMY.md` (new rows + macro-domain map) and
   `docs/SKILL-FAMILIES.md` (new 5-kind row) if categories are new. Add
   `$SafetyNote` entries in `scripts/generate-skills.ps1` for sensitive
   categories.
3. Add 6 entries per new category to `catalog/<domain>.json`
   (`name`, `category`, `description` WHAT + WHEN, `outcomes[3]`,
   `triggers`, `artifact` — NO `kind` field; suffix drives kind:
   `-translate`, `-parse`, task verb, `-review`, `-playbook`).
4. Add 2–3 workflows to `catalog/workflows-<batch>.json` chaining skills
   that exist in `catalog/*.json` or `registry.json`.
5. Run the full pipeline: `generate-skills.ps1`,
   `generate-workflows.ps1`, `rebuild-registry.ps1`, `generate-wiki.ps1`,
   `generate-router.ps1`, `export-site.ps1`, then `validate.ps1`,
   `check_frontmatter.py`, `test_smoke.py`, `measure-context.ps1`.
6. Never hand-edit generated files. Fix YAML quoting, line-count, or
   naming issues in `catalog/*.json` and regenerate until all checks pass.
