# CLAUDE.md
# ALEKSANDRA_BRAIN — პროექტის ტვინი

> ეს ფაილი Claude Code-ს აძლევს პროექტის lean კონტექსტს. ყოველ სესიაში ავტომატურად იკითხება.
> დეტალები → `docs/` (tech stack, phase exit reports, runbooks). ფაქტი არ გამოიგონო.

---

## პროექტი

ALEKSANDRA_BRAIN — მუდმივად მოქმედი AI სისტემა, რომელიც ეძებს, აანალიზებს და აღმოაჩენს მკურნალობის შესაძლებლობებს ალექსანდრა ჯინჭარაძისთვის (მძიმე HIE, diffuse cystic encephalomalacia, შენარჩუნებული ტვინის ღერო). (repo: `ALEKSANDRA_BRAIN_v4`; არქიტექტურა განვითარდა v7 Digital Twin-მდე.)

ცენტრალური პრობლემა: ჯანდაცვა არ არის აგებული იშვიათი/მძიმე პედიატრიული დიაგნოზის ოჯახებზე — არცერთი ინსტიტუცია არ აერთიანებს კვლევას, მკურნალობას, ნავიგაციას და ვიზუალიზაციას ერთ სისტემაში.

**Core Value: არასოდეს გამოგვრჩეს სანდო მკურნალობის lead ალექსანდრასთვის.** ყველა სხვა ფუნქცია ამ ერთ შედეგს ემსახურება. თუ სისტემა გაითიშება, აუცილებლად უნდა მუშაობდეს: literature pipeline + human-readable digest.

## პრინციპები
- „Unknown potential" — არა „limited outcomes"
- MRI სტრუქტურული დაზიანება ≠ ფუნქციური ლიმიტი
- 0-2 წელი = ნეიროპლასტიკურობის პიკი (time pressure → research throughput > polish)
- ფაქტი არ გამოიგონო. წყარო ვერ მოიძებნა → თქვი. ყველა surfaced ფაქტს provenance
- MRI/DICOM = client-side only. არასოდეს სერვერზე, არასოდეს third-party API-ზე
- ყველა სამედიცინო გადაწყვეტილებას რეალური ექიმი იღებს — სისტემა surface/rank/explain-ს აკეთებს, არ ნიშნავს
- HIPAA-aware (თუმცა არ ვართ covered entity)

## პაციენტი
ალექსანდრა ჯინჭარაძე, დაბ. 28.08.2025, თბილისი
დიაგნოზი: მძიმე HIE, diffuse cystic encephalomalacia, preserved brainstem
ოჯახი: ბოსტონი, MA (Philoxenia House, Jamaica Plain)
BMC MRN: 7616818

## აქტიური პროგრამები
- Duke EAP cord blood → ~July 2026 (vigabatrin washout)
- Wisconsin Virtual A2 → active (Jeanette Heitman)
- BMC primary care → Dr. Jack Maypole
- BMC neurology → Dr. Hien, Dr. August

## არქიტექტურა (5 ფენა)
PERCEPTION → MEMORY → COGNITION → VISUALIZATION → ACTION

- **PERCEPTION**: Crawl4AI (primary scrape) · Firecrawl (fallback) · Browser Use (paywall) · RAGFlow (PDF→chunks) · n8n cron (~6სთ)
- **MEMORY**: Neo4j+Graphiti (temporal graph) · Qdrant (vectors, fastembed) · Supabase Postgres (metadata, RLS) · LightRAG · mem0 (agent shared) · CF R2 (artifacts). *KV deprecated — Postgres absorbed dedup + budget + state.*
- **COGNITION**: CrewAI 5 agents (Spider/Analyzer/Hypothesis/Repurposing/Communicator) · DSPy · Adaptive GoT MCP. **Models: multi-provider tiered routing** — worker=DeepSeek V4 Flash/Pro · writer=Gemini 3.5 Flash · thinker=Opus 4.8 (OpenRouter). *(ცვლილება: ადრინდელი „Sonnet 4 default" → multi-provider.)*
- **VISUALIZATION**: NiiVue 0.69 raw core (client-side MRI viewer; nvreact NOT adopted) · React Three Fiber 9.6.x (NOT v10 alpha) · neonatal pipeline FastSurfer-LIT → BIBSnet → BONBID-HIE → nii2mesh · TVB Docker (sim)
- **ACTION**: Telegram 2-way · Gmail (digest drafts) · Notion (family KB) · Google Calendar · Booking/Kiwi (Duke logistics)

MCP: ~52 (23 Claude.ai registry + 19 self-hosted + 5 custom FastMCP: niivue/bonbid/tvb/atlas/repurpose).

## Tech Stack (live)
- Frontend: Next.js 16 + Tailwind + shadcn/ui · Vercel
- Backend: Python worker + n8n on Railway · Supabase Edge Functions
- Data: Neo4j AuraDB · Qdrant · Supabase Postgres · CF R2
- i18n: next-intl (EN + KA bilingual; JSONB en/ka columns)
- → სრული reference (versions, alternatives, cost, HIPAA-per-component): **`docs/TECH_STACK.md`**

## ფაილების სტრუქტურა
```
/agents/          CrewAI agents
/brain/           core pipeline (docs/pdf_builder, ...)
/mcp/             custom MCP servers (FastMCP)
/viewer/          Next.js frontend + brain viewer (app/[locale]/*)
/workflows/       n8n workflow JSONs
/scripts/         migrations (0NN_*.py), cognition (budget/llm), verifiers (verify_phase*.py)
/v7_architecture/ v7 Digital Twin specs + foundation_logs
/docs/            phase exit reports, runbooks, TECH_STACK.md
/.planning/       todos, plans
```

## სტატუსი (2026-06-13)
დახურული ფაზები (დეტალები → `docs/PHASE_*_EXIT_REPORT.md`):
- **I Perception** (10/10) · **II Memory** (19/19) · **II.5 Quick Wins** (16/16) · **III Cognition** (11/11) · **IV First Family Value** (9/9 code-complete) · **V BRAIN Manager** (13/13) · **VI Bilingual i18n** (11/11) · **VI.1 Bilingual Polish**
- **Clockwork live-loop**: Weekly Brief end-to-end ცოცხალი — Railway worker (`aleksandra-worker-production.up.railway.app`, `/healthz→200`), Gmail draft-only, outreach_log (phi_redacted=TRUE), week-range idempotency.
- **v7 Digital Twin (7.0–7.7)**: code-complete, exit reports docs-ში; 7.7 = acceptance-window scaffold (live window Shako-მ finalize-ს). Cumulative verifier 90/90.
- **Model routing**: multi-provider tiered (worker DeepSeek / writer Gemini / thinker Opus 4.8) — live.
- **Frontend redesign**: „quiet paper" theme, Today-centric; bilingual ka repaired via migrations 024/025 (all JSONB tables, 608 rows clean).

## ღია საკითხები (რეალურად საჭირო)
1. **n8n perception worker / cron** მართლა ისვრის თუ არა Railway-ზე — core literature pipeline (`verify_phase2_5 B.1` RED). ⚠️ ყველაზე მნიშვნელოვანი — Core Value-ს ეხება.
2. **Budget hardening** post 2026-06-02 spend incident: `DEFAULT_DAILY_BUDGET_USD` 1.50→5.00 + cache-aware pricing → `.planning/todos/pending/2026-06-02-raise-budget-cap-and-cache-pricing.md` · `docs/RUNBOOK-sonnet-spend-incident-2026-06-02.md`
3. **v7 compute layer live?** — confirm v7 tables applied + worker GET endpoints + Vercel `NEXT_PUBLIC_API_URL` (exit reports = code-complete; live-DB status გადასამოწმებელი).
4. **Phase 7.7 acceptance window** live finalization (Shako: session notes + Day-10 decision).

P2 (todos, არა-core): migration 012 rollback-artifacts · KA lexicon native re-verify → `.planning/todos/pending/`.
*(გადაფარული/ამოღებული: Phase 4 window დაიხურა (~06-07) · push main→Vercel · 7 blank-row rebuild — 025-მ გადაფარა · „Phase 10 BLOCKED" — v7 exit reports უკვე არსებობს.)*

## ენა
- კოდი + კომენტარები: ინგლისურად
- docs: ქართულად + ინგლისურად
- commits: conventional (feat:/fix:/docs:), ინგლისურად

## ხარჯი
MVP $20-30/თვე · Full $120/თვე. Daily budget gate: `scripts/cognition/budget.py` (cap raise 1.50→5.00 pending). Kill-switch: `docs/RUNBOOK-kill-switch.md`.

<!-- GSD:project-start source:PROJECT.md -->
## Project (canonical, EN)

**ALEKSANDRA_BRAIN** — A continuously-running AI research system that hunts, evaluates, and surfaces treatment opportunities for Aleksandra Jincharadze (severe HIE, diffuse cystic encephalomalacia, preserved brainstem). It unifies literature mining, multi-agent reasoning, a temporal medical knowledge graph, and a client-side 3D MRI viewer into one family-operated cockpit, then pushes findings via Telegram, Gmail, and Notion.

**Core Value:** Never miss a credible treatment lead for Aleksandra. If the system goes offline, what must keep working is the literature pipeline and the human-readable digest.

### Constraints
- **Privacy**: MRI / DICOM is client-side only — never persisted on a server, never sent to a third-party API
- **Budget**: $20–30/mo MVP, $120/mo full — family-funded; line items above this need explicit justification
- **Tech stack**: Next.js 16 + Tailwind + shadcn/ui on Vercel; Python worker + n8n on Railway; Supabase Postgres; Neo4j AuraDB; Qdrant; CF R2 (KV deprecated)
- **Source integrity**: every surfaced fact carries provenance ("do not fabricate")
- **AI**: multi-provider tiered routing (worker=DeepSeek, writer=Gemini 3.5 Flash, thinker=Opus 4.8); DSPy for prompt opt; mem0 for shared agent memory
- **Frontend 3D**: NiiVue raw core + React Three Fiber 9.6.x + drei (NOT v10 alpha)
- **Decision authority**: a clinician makes every medical decision — the system surfaces, ranks, explains; it does not prescribe
- **Compliance posture**: HIPAA-aware even though we're not a covered entity
- **Time pressure**: neuroplasticity window 0–2 years — front-load research throughput over polish
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

სრული verified-2026-05 reference (per-layer tables, versions, alternatives, MVP-vs-Full cost, version-compatibility, HIPAA-posture-per-component, sources) გადატანილია → **`docs/TECH_STACK.md`** (CLAUDE.md lean-ად რომ დარჩეს). მოკლე live summary ზემოთ „Tech Stack (live)" + „არქიტექტურა" სექციებშია.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

| Skill | Description | Path |
|-------|-------------|------|
| cavecrew | Decision guide for delegating to caveman-style subagents (investigator / builder / reviewer) with ~60% compressed output to save main-context. | `.agents/skills/cavecrew/SKILL.md` |
| caveman | Ultra-compressed communication mode (~75% fewer tokens). Levels: lite, full, ultra, wenyan-*. | `.agents/skills/caveman/SKILL.md` |
| caveman-commit | Compressed Conventional-Commits message generator. | `.agents/skills/caveman-commit/SKILL.md` |
| caveman-compress | Compress memory files (CLAUDE.md, todos) to caveman format; backup as FILE.original.md. | `.agents/skills/caveman-compress/SKILL.md` |
| caveman-help | Quick-reference card for all caveman modes/commands. | `.agents/skills/caveman-help/SKILL.md` |
| caveman-review | Compressed one-line PR review comments (location · problem · fix). | `.agents/skills/caveman-review/SKILL.md` |
| caveman-stats | Real token usage + estimated savings for the session. | `.agents/skills/caveman-stats/SKILL.md` |
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
