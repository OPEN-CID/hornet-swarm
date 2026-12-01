# World Skills Taxonomy — every job gets a skill

Dev-only catalogs cover ~10% of agent work. This repo covers the rest:
16 macro-domains, 64 categories, open-ended via the skill factory.

## The 14 domains

| # | Domain | Category key | Skills | Covers |
|---|---|---|---|---|
| 1 | Software build | `software-build` | 5 | api design, components, migrations, debugging, refactoring |
| 2 | Quality & testing | `quality-testing` | 6 | tests, TDD, review, QA, perf, security |
| 3 | Git & release | `git-release` | 5 | commit, branch, PR, changelog, semver |
| 4 | Docs & research | `docs-research` | 5 | readme, api docs, ADR, explorer, tech research |
| 5 | DevOps & infra | `devops-infra` | 5 | docker, CI, env, deploy, logs |
| 6 | Data & AI | `data-ai` | 5 | sql, cleaning, prompting, RAG, evals |
| 7 | Productivity | `productivity` | 3 | tasks, meetings, breakdowns |
| 8 | Meta | `meta` | 2 | skill-creator, repo-onboarder |
| 9 | Medical & health | `medical-health` | 8 | triage prep, labs, discharge, meds, fitness, nutrition, sleep, stress |
| 10 | Legal & finance | `legal-finance` | 7 | contracts, invoices, budget, tax, expenses, offers, pricing |
| 11 | Education | `education` | 8 | math, physics, chemistry, languages, exams, essays, curricula, kids |
| 12 | Science & lab | `science-lab` | 6 | experiments, papers, citations, analysis, protocols, stats |
| 13 | Home & life | `home-life` | 8 | meals, groceries, cleaning, maintenance, moving, pets, routines, emergency |
| 14 | DIY & maker | `diy-maker` | 8 | plumbing, electrical safety, woodworking, 3D print, car, garden, energy, assembly |
| 15 | Business & ops | `business-ops` | 10 | ideas, plans, copy, outreach, support, hiring, onboarding, SOPs, KPIs, decks |
| 16 | Company architecture | `company-arch` | 6 | frontend, backend, data, ML, security, platform arch |
| 17 | Data pipelines | `data-pipeline` | 6 | ETL, quality, dashboards, spreadsheets, surveys, scraping |
| 18 | Creative & media | `creative-media` | 7 | blog, video, podcast, newsletter, photo, music, brand |
| 19 | Career | `career` | 6 | resume, cover letter, interviews, LinkedIn, negotiation, reviews |
| 20 | Languages | `languages` | 20 | python, typescript, javascript, go, rust, java, csharp, cpp, c, ruby, php, swift, kotlin, dart, r, scala, elixir, bash, powershell, lua — each with toolchain, style, idioms, arch patterns, pitfalls |
| 21 | Travel | `travel` | 10 | trip plans, packing, visas, itineraries, budget, safety, flights, road trips, solo, phrasebooks |
| 22 | Cooking & food | `cooking` | 12 | baking, knives, spices, meal prep, grilling, fermentation, coffee, tea, cocktails, wine, food safety, pantry |
| 23 | Parenting & family | `parenting` | 10 | newborns, toddlers, teens, elder care, homeschool, budget, siblings, screens, grandparents, baby-proofing |
| 24 | Relationships | `relationships` | 8 | communication, repair, dating, friendship, check-ins, apologies, boundaries, networking |
| 25 | Mind & habits | `mind` | 10 | habits, focus, procrastination, journaling, meditation, detox, gratitude, stoicism, memory, speed reading |
| 26 | Fitness & sport | `fitness` | 10 | running, strength, yoga, stretching, swimming, cycling, marathon, injury prevention, ergonomics, youth coaching |
| 27 | Outdoors | `outdoors` | 10 | hiking, camping, fishing, climbing safety, kayaking, survival, navigation, weather, wildlife, camp cooking |
| 28 | Housing | `housing` | 10 | renting, lease review, buying, mortgages, inspection, renovation, paint, flooring, declutter, interior design |
| 29 | Vehicles | `vehicles` | 6 | car buying, used-car review, motorcycles, EVs, bike repair, winter driving |
| 30 | Wealth | `wealth` | 8 | investing basics, retirement, insurance, estate notes, crypto basics, portfolio review, side hustles, tax habits |
| 31 | Everyday law | `law-life` | 8 | tenants, small claims, wills, copyright, privacy, warranty, scams, freelance contracts |
| 32 | Leadership | `leadership` | 8 | first-time managing, feedback, 1:1s, public speaking, decks, remote, exits, facilitation |
| 33 | Knowledge work | `knowledge` | 8 | notes, inbox zero, calendar, reports, data viz, typing, PKM tools, research briefs |
| 34 | Everyday tech | `everyday-tech` | 12 | linux CLI, regex, password managers, phishing, PC repair, backups, phones, smart home, wifi, AI tools, no-code, hardening |
| 35 | Cloud & infra | `cloud` | 8 | kubernetes, terraform, AWS, networking, DNS, TLS, monitoring, cost control |
| 36 | Big science | `science-big` | 8 | stargazing, weather, climate, genetics, psychology, economics, evolution, geology |
| 37 | Play & games | `play` | 8 | chess, poker, board nights, game tuning, game design, D&D, puzzles, go |
| 38 | Craft | `craft` | 12 | drawing, watercolor, photography, photo editing, calligraphy, knitting, sewing, pottery, origami, candles, jewelry, scrapbooking |
| 39 | Music | `music` | 6 | guitar, piano, singing, theory, recording, sheet reading |
| 40 | Writing | `writing` | 8 | fiction, poetry, screenwriting, grants, tech writing, self-publishing, editing, storytelling |
| 41 | Events | `events` | 6 | weddings, parties, budgets, holidays, memorials, toasts |
| 42 | Civic life | `civic` | 6 | volunteering, fundraising, organizing, voting, local government, block safety |
| 43 | Safety & emergency | `safety` | 8 | first aid, CPR awareness, fire, quakes, floods, storms, self-defense, scams |
| 44 | Eco living | `eco` | 6 | recycling, compost, waste-less, water, sustainable shopping, carbon cuts |
| 45 | Pets & animals | `pets` | 6 | dogs, cats, aquariums, birds, chickens, bees |
| 46 | Culture & thinking | `culture` | 6 | genealogy, media literacy, critical thinking, debate, art history, museums |
| 47 | Data platforms | `data-platforms` | 10 | Snowflake, Databricks, BigQuery, dbt, Airflow, Kafka, Postgres, MySQL, MongoDB, Redis |
| 48 | Hardware & chips | `hardware` | 5 | NVIDIA GPUs, AMD GPUs, PC builds, Raspberry Pi, home servers |
| 49 | SaaS & company tools | `saas-tools` | 8 | Notion, Figma, Slack, Zoom, Stripe, Shopify, Etsy, Google Workspace |
| 50 | Web frameworks | `frameworks` | 8 | React, Next.js, Vue, Django, Rails, FastAPI, Spring Boot, Laravel |
| 51 | Game development | `gamedev` | 8 | Unity, Unreal, Godot, pixel art, game audio, publishing, Roblox, Minecraft |
| 52 | Cybersecurity & privacy | `security-privacy` | 6 | alerts in plain language, breach facts, lockdowns, backup tests, security audits, privacy hygiene |
| 53 | Product & UX | `product-ux` | 6 | UX translation, feedback themes, user stories, wireframes, usability audits, product routine |
| 54 | Sales & marketing | `sales-marketing` | 6 | metrics in plain language, campaign facts, funnels, lead magnets, pricing audits, growth routine |
| 55 | Customer success | `customer-success` | 6 | policy translation, ticket triage, help centers, churn saves, quality audits, CS routine |
| 56 | People & HR | `people-hr` | 6 | policy translation, resume screening, job posts, salary bands, hiring audits, HR routine |
| 57 | Accounting | `accounting` | 6 | statements in plain language, receipt parsing, bookkeeping setup, payroll, close audits, books routine |
| 58 | Regulatory compliance | `compliance` | 6 | regulation translation, requirement extraction, GDPR requests, audit prep, control audits, compliance routine |
| 59 | Supply chain | `supply-chain` | 6 | logistics in plain language, quote comparison, vendor scorecards, inventory plans, supplier audits, sourcing routine |
| 60 | Real estate investing | `real-estate` | 6 | listing translation, fact sheets, rental math, offer packs, deal audits, landlord routine |
| 61 | Healthcare admin | `health-ops` | 6 | insurance in plain language, bill parsing, referral tracking, claim appeals, bill audits, patient routine |
| 62 | Fashion & style | `fashion-style` | 6 | fit translation, closet sorts, capsules, color matching, wardrobe audits, style routine |
| 63 | Senior care | `senior-care` | 6 | care options in plain language, needs maps, caregiver schedules, fall-proofing, care audits, caregiving routine |
| 64 | Mobile development | `mobile-dev` | 6 | stack trade-offs, app specs, push plans, store listings, review prep, ship routine |

(64 category keys. Total: **733 entries = 691 skills + 42 workflows** — and growing via `docs/INTAKE.md`.

## Macro-domain map (16 domains → categories)

| Macro-domain | Categories |
|---|---|
| Software Engineering | `software-build`, `quality-testing`, `git-release`, `docs-research`, `languages`, `frameworks`, `mobile-dev` |
| DevOps / Cloud / SRE | `devops-infra`, `cloud`, `data-platforms` |
| Cybersecurity / Privacy | `security-privacy`, `safety`, `everyday-tech` |
| Data / AI / ML | `data-ai`, `data-pipeline`, `company-arch` |
| Product / UX | `product-ux`, `creative-media` |
| Business / Ops | `business-ops`, `company-arch`, `saas-tools`, `supply-chain` |
| Finance / Accounting | `legal-finance`, `wealth`, `accounting` |
| Legal / Compliance | `law-life`, `compliance` |
| Sales / Marketing | `sales-marketing`, `creative-media` |
| Customer Success / Support | `customer-success`, `business-ops` |
| People / HR / L&D | `people-hr`, `leadership`, `education` |
| Writing / Publishing | `writing`, `creative-media` |
| Science / Education | `education`, `science-lab`, `science-big` |
| Healthcare Ops | `medical-health`, `health-ops` |
| Physical World / Trades / Supply Chain / Real Estate | `diy-maker`, `housing`, `real-estate`, `vehicles`, `outdoors`, `eco`, `pets`, `events`, `safety`, `supply-chain` |
| Personal Productivity / Life | `productivity`, `knowledge`, `mind`, `relationships`, `parenting`, `senior-care`, `travel`, `cooking`, `fitness`, `craft`, `music`, `play`, `civic`, `culture`, `fashion-style`, `everyday-tech`, `meta` |

**Workflows are plays, not a category.** Anything multi-step becomes a workflow
(`workflows/<name>/SKILL.md`, generated from `catalog/workflows*.json`): it loads
existing skills in order and carries outputs forward. Plus `compose-play`, the
orchestrator skill that builds custom plays at runtime for goals no stored
workflow covers — infinite workflows, zero extra files. Single job = skill,
sequence = play, novel goal = compose. See `wiki/workflows.md` for the playbook.)

## Naming convention (avoids collisions across the world)

- Flat namespace: `skills/<name>/`, regex `^[a-z0-9]+(-[a-z0-9]+)*$`.
- Domain prefix where the word is generic: `med-`, `diy-`, no prefix where unique (`meal-plan`, `resume-writer`).
- One job = one skill. If a skill answers two jobs, split it.

## The nice way to define a skill for anything (factory)

Adding a skill is **6 lines of JSON + 1 command** — no hand-writing boilerplate:

```json
{ "name": "meal-plan",
  "category": "home-life",
  "description": "Plan a week of dinners around budget and diet. Use for weekly cooking.",
  "outcomes": ["7-day dinner plan", "prep order", "leftover reuse"],
  "triggers": ["weekly cooking", "grocery planning"],
  "artifact": "## Meal plan (Mon–Sun): ..." }
```

Then: `powershell scripts/generate-skills.ps1` scaffolds a spec-valid
`SKILL.md` (frontmatter + all 4 required sections + category safety rules),
`scripts/rebuild-registry.ps1` updates `registry.json`,
`scripts/generate-wiki.ps1` rebuilds the browsable wiki.

Full spec for skill authors: `docs/SKILL-FACTORY.md`.
Catalog source of truth: `catalog/world.json`.
