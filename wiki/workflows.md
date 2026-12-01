# Workflows - plays that run skills in order

A workflow is a skill whose job is a sequence: load each step fully, carry outputs forward, stop on red gates.

## `ace-exam` (education)

Pass exams with prep, mocks, and readiness proof. Use before test day.

Steps: `exam-prep, practice-test-maker, exam-readiness-review`

## `app-ship` (mobile-dev)

Ship a mobile app from spec to store listing to approved release. Use for launches.

Steps: `app-spec-parse, push-plan, store-listing, app-review-prep`

## `bill-fight` (health-ops)

Fight a medical bill from parsing to appeal to settled amount. Use for big or wrong bills.

Steps: `bill-parse, insurance-translate, claim-appeal, care-cost-review`

## `breach-response` (security-privacy)

Respond to a suspected hack from alert to locked-down accounts. Use when logins look wrong.

Steps: `phishing-spot, account-lockdown, password-manager, backup-verify`

## `buy-and-move` (housing)

Buy and move into a home from search to settled. Use for house hunters.

Steps: `buy-home, home-inspect, mortgage-basics, moving-checklist`

## `buy-car` (vehicles)

Buy a used car with research, inspection, and insurance. Use when car shopping.

Steps: `car-buy, used-car-review, insurance-guide`

## `care-circle` (senior-care)

Set up elder care from needs map to schedule to proofed home. Use when care begins.

Steps: `needs-parse, caregiver-plan, fall-proofing, care-quality-review`

## `career-switch` (career)

Switch careers with skills, proof, and network. Use for pivots.

Steps: `career-playbook, curriculum-plan, resume-writer, networking-guide`

## `college-application` (education)

Apply to college with essays, interviews, and funding. Use for admissions season.

Steps: `college-apps, essay-feedback, interview-prep, scholarship-search`

## `first-apartment` (housing)

Get a first apartment from hunt to settled. Use for first moves.

Steps: `rent-guide, lease-review, budget-plan, moving-checklist`

## `fitness-start` (fitness)

Get fit with training, food, habits, and sleep. Use for fresh starts.

Steps: `fitness-plan, nutrition-plan, habit-builder, sleep-improve`

## `fix-hotfix` (software-build)

Fix bugs with diagnosis, minimal fix, and regression proof. Use for any defect.

Steps: `debugging, test-generator, code-review, pr-create`

## `health-checkup` (medical-health)

Do an annual health review with data and tune-ups. Use once a year. Info only; doctors decide.

Steps: `med-symptom-triage, med-lab-reader, nutrition-plan, sleep-improve`

## `home-move` (home-life)

Move house from boxes to settled with safety audit. Use when relocating.

Steps: `moving-checklist, declutter-guide, home-safety-review, budget-plan`

## `incident-response` (devops-infra)

Run incidents from alert to verified fix with follow-ups. Use for production incidents.

Steps: `log-triage, debugging, deploy-checklist, meeting-notes`

## `job-search` (career)

Run a job search from resume to signed offer. Use when hunting for work.

Steps: `resume-writer, job-post-parse, application-review, interview-prep, salary-negotiate`

## `launch-channel` (creative-media)

Launch a channel from niche to published videos. Use for creators.

Steps: 

## `launch-post` (business-ops)

Take a launch post from idea to published with review. Use for launches and announcements.

Steps: `marketing-copy, blog-writer, content-review`

## `learn-topic` (education)

Master any topic from syllabus to exam pass. Use for serious learning.

Steps: `curriculum-plan, study-doc-parse, practice-test-maker, exam-prep`

## `migrate-database` (data-pipeline)

Migrate databases with zero-surprise cutover. Use for moves.

Steps: `db-migration, data-quality-check, deploy-checklist`

## `month-end-close` (accounting)

Close the month from receipts to reconciled books and payroll. Use at every month-end.

Steps: `receipt-parse, bookkeeping-setup, books-review, payroll-run`

## `newborn-arrival` (parenting)

Welcome a newborn with ready home, care basics, and fed parents. Use before due dates.

Steps: `baby-proof, newborn-care, meal-prep`

## `onboard-hire` (productivity)

Onboard a new hire to productive in 30 days. Use for every new team member.

Steps: `hiring-interview, onboarding-plan, repo-onboarder, meeting-notes`

## `plan-trip` (travel)

Plan a complete trip from idea to packed bag. Use for any vacation.

Steps: `trip-plan, itinerary-builder, budget-travel, packing-list, travel-safety`

## `product-launch` (product-ux)

Launch a feature from stories to tested UI to announcement. Use for product releases.

Steps: `user-story-write, wireframe-plan, usability-review, marketing-copy, content-review`

## `publish-newsletter` (creative-media)

Publish a newsletter issue from idea to sent. Use for weekly publishing.

Steps: `newsletter-writer, content-review`

## `renovate-room` (housing)

Renovate one room on budget without chaos. Use for refreshes.

Steps: `renovation-budget, paint-guide, declutter-guide`

## `rental-buy` (real-estate)

Buy property from listing facts to deal math to vetted offer. Use for purchases.

Steps: `listing-parse, rental-analyze, offer-worksheet, deal-review`

## `research-dossier` (docs-research)

Research any topic into a sourced dossier with recommendation. Use for decisions.

Steps: `tech-research, paper-summarizer, citation-check, report-writing`

## `restock-order` (supply-chain)

Restock from quotes to scored supplier to inventory plan. Use when reordering.

Steps: `quote-parse, vendor-scorecard, supplier-review, inventory-plan`

## `run-event` (events)

Run an event from idea to toast. Use for parties and celebrations.

Steps: `party-plan, event-budget, toast-speech`

## `sales-pipeline` (sales-marketing)

Build pipeline from funnel to lead magnet to customer interviews. Use when starting acquisition.

Steps: `funnel-build, lead-magnet, customer-interviews, pricing-review`

## `sell-home` (housing)

Sell a home from declutter to moved out. Use when selling.

Steps: `declutter-guide, renovation-budget, moving-checklist`

## `ship-feature` (software-build)

Ship a feature from branch to merged PR with tests and review. Use when building anything shippable.

Steps: `git-branch, task-planner, tdd-workflow, test-generator, code-review, pr-create`

## `ship-service` (devops-infra)

Ship a service from container to monitored production. Use for launches.

Steps: `docker-setup, ci-pipeline, deploy-checklist`

## `soc2-prep` (compliance)

Prepare for SOC 2 or similar certification from requirements to audit pack. Use 6 weeks before the audit.

Steps: `policy-parse, audit-prep, compliance-review, security-audit`

## `start-business` (business-ops)

Launch a business from idea to first paying customer. Use for founders.

Steps: `idea-validate, business-plan, llc-start, marketing-copy`

## `start-garden` (home-life)

Grow food from plan to harvest. Use for garden seasons.

Steps: `gardening-plan, compost-guide, water-save`

## `wardrobe-refresh` (fashion-style)

Refresh a wardrobe from closet sort to capsule to buy list. Use each season.

Steps: `closet-parse, capsule-build, color-match, wardrobe-review`

## `wedding-day` (events)

Run a wedding from plan to last dance. Use for engagements.

Steps: `wedding-plan, party-plan, toast-speech`

## `welcome-pet` (pets)

Welcome a pet with setup, training, and cover. Use for new pets.

Steps: `pet-care, dog-train, pet-insurance`

## `winback-run` (customer-success)

Win back churn from reasons to save scripts to help articles. Use when churn spikes.

Steps: `ticket-parse, churn-save, support-quality-review, help-center-write`

