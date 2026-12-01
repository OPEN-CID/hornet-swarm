# Hornet Swarm Wiki

Universal agent skills: one folder per skill, every domain covered.

## Start here

- New? Read docs/PLAN.md (vision), docs/WORLD-TAXONOMY.md (all domains), docs/SKILL-FAMILIES.md (the 5 kinds).
- Use a skill: copy skills/<name> into .agents/skills/ (or .claude/skills/, .opencode/skills/).
- Add a skill: 6 lines of JSON in catalog/ plus scripts/generate-skills.ps1 (see docs/SKILL-FACTORY.md).

## Domains (64) - 733 skills

- [accounting](accounting.md) (7) - 
- [business-ops](business-ops.md) (24) - Validate, sell, hire, and operate.
- [career](career.md) (16) - Apply, interview, negotiate, grow.
- [civic](civic.md) (8) - Volunteer, fundraise, organize, and vote.
- [cloud](cloud.md) (11) - Kubernetes, Terraform, AWS, DNS, TLS, and costs.
- [company-arch](company-arch.md) (10) - Architecture by company function: frontend, backend, data, ML, security, platform.
- [compliance](compliance.md) (7) - 
- [cooking](cooking.md) (17) - Bake, grill, ferment, brew, and season with confidence.
- [craft](craft.md) (14) - Draw, paint, shoot, knit, sew, and make.
- [creative-media](creative-media.md) (22) - Write, film, record, and publish.
- [culture](culture.md) (7) - Roots, media literacy, debate, and museums.
- [customer-success](customer-success.md) (7) - 
- [data-ai](data-ai.md) (13) - Query, clean, prompt, retrieve, evaluate.
- [data-pipeline](data-pipeline.md) (13) - Move, check, and present data.
- [data-platforms](data-platforms.md) (12) - Snowflake, Databricks, BigQuery, dbt, Kafka, Postgres and more. Watch the bill.
- [devops-infra](devops-infra.md) (17) - Ship and run software reliably.
- [diy-maker](diy-maker.md) (14) - Build and fix things safely with real plans.
- [docs-research](docs-research.md) (7) - Understand systems and explain them well.
- [eco](eco.md) (8) - Recycle, compost, save water, and cut carbon.
- [education](education.md) (25) - Learn anything with tutoring and study systems.
- [events](events.md) (9) - Weddings, parties, budgets, and toasts.
- [everyday-tech](everyday-tech.md) (18) - CLI, passwords, backups, wifi, and AI tools.
- [fashion-style](fashion-style.md) (7) - 
- [fitness](fitness.md) (18) - Run, lift, stretch, and coach. Info only - pros for injuries.
- [frameworks](frameworks.md) (8) - React, Next.js, Vue, Django, Rails, FastAPI, Spring, Laravel.
- [gamedev](gamedev.md) (8) - Unity, Unreal, Godot, pixel art, audio, publishing, Roblox, Minecraft.
- [git-release](git-release.md) (6) - Clean history, reviewable PRs, safe releases.
- [hardware](hardware.md) (8) - GPUs, PC builds, Pi projects, home servers. Safety first.
- [health-ops](health-ops.md) (7) - 
- [home-life](home-life.md) (23) - Meals, cleaning, maintenance, moves, pets, safety.
- [housing](housing.md) (15) - Rent, buy, inspect, renovate, and decorate.
- [knowledge](knowledge.md) (9) - Notes, inbox, calendar, reports, and research.
- [languages](languages.md) (20) - Idiomatic code in 20 languages: toolchain, style, idioms, arch patterns, pitfalls.
- [law-life](law-life.md) (12) - Tenants, claims, wills, and scam defense. Info only - not advice.
- [leadership](leadership.md) (8) - Manage, give feedback, speak, and facilitate.
- [legal-finance](legal-finance.md) (13) - Organize money and paperwork. General info - confirm big decisions professionally.
- [medical-health](medical-health.md) (16) - Organize health information. Info only - always consult a professional.
- [meta](meta.md) (3) - Skills about skills: create and onboard.
- [mind](mind.md) (12) - Habits, focus, memory, calm, and clear thinking.
- [mobile-dev](mobile-dev.md) (7) - 
- [music](music.md) (11) - Guitar, piano, voice, theory, and recording.
- [outdoors](outdoors.md) (15) - Hike, camp, paddle, and read the wild safely.
- [parenting](parenting.md) (16) - Newborns to teens plus elder care. Info only - consult professionals.
- [people-hr](people-hr.md) (6) - 
- [pets](pets.md) (11) - Dogs, cats, tanks, birds, hens, and bees.
- [play](play.md) (11) - Chess, poker, game nights, and game design.
- [productivity](productivity.md) (6) - Plan work and run better meetings.
- [product-ux](product-ux.md) (7) - 
- [quality-testing](quality-testing.md) (9) - Prove it works: tests, reviews, QA, performance, security.
- [real-estate](real-estate.md) (7) - 
- [relationships](relationships.md) (12) - Communicate, repair, befriend, and network.
- [saas-tools](saas-tools.md) (8) - Notion, Figma, Slack, Stripe, Shopify and everyday company tools.
- [safety](safety.md) (9) - First aid, fire, storms, and scams. Call emergency first.
- [sales-marketing](sales-marketing.md) (7) - 
- [science-big](science-big.md) (9) - Stars, weather, genes, minds, and markets.
- [science-lab](science-lab.md) (10) - Run trustworthy experiments and read papers well.
- [security-privacy](security-privacy.md) (7) - 
- [senior-care](senior-care.md) (7) - 
- [software-build](software-build.md) (21) - Design, write, fix, and reshape code.
- [supply-chain](supply-chain.md) (7) - 
- [travel](travel.md) (21) - Trips, packing, visas, itineraries, and safety.
- [vehicles](vehicles.md) (9) - Buy, inspect, ride, charge, and fix transport.
- [wealth](wealth.md) (11) - Invest, insure, retire, and review. Education only - not advice.
- [writing](writing.md) (10) - Fiction, poetry, scripts, grants, and publishing.
- [workflows](workflows.md) (plays that run skills in order)

## Family pattern

Every domain follows Translate, Parse, Do, Review, Playbook. Details: docs/SKILL-FAMILIES.md.