---
phase: quick-260701-100-percent-completion
plan: 01
type: planning
created: 2026-07-01
owner: Codex + Shako
status: draft-ready
core_value: Never miss a credible treatment lead for Aleksandra.
---

# ALEKSANDRA_BRAIN 100% Completion Plan

This plan defines "100%" as **production-trusted operation**, not just green
local builds. The system is complete only when:

1. The research loop runs on schedule and ingests new leads.
2. Memory stores are consistent and recoverable.
3. Communicator outputs are sourced, redacted, and linked to run provenance.
4. Family-facing viewer is deployed and honest about live vs mock data.
5. Phase 10/v7 compute surfaces use live DB/API data, not mock banners.
6. Ops, budget, backup, and rollback paths are documented and tested.

## Current Baseline (2026-07-01)

Green / working:

- Local Docker: Neo4j + Qdrant healthy.
- Qdrant local `papers`: DB embedded chunks covered (`missing=0`).
- Viewer: `npm run check` passes; Next.js build generates 19 routes.
- `verify_phase2_5`: 16/16 PASS with local Qdrant override.
- `verify_phase5 --mode code-complete`: 13/13 PASS.
- `verify_phase6 --mode code-complete`: 11/11 PASS.
- `verify_v7_foundation.py`: 25/25 PASS.
- Railway worker `/healthz`: previously verified 200.
- Clinical trials verifier: 11/11 PASS; 225 rows; ACUMEN surfaced.

Still open:

- Git state: `main` is ahead 1 and behind 3; local worktree has uncommitted
  diagnostics repairs plus a pre-existing large `docs/FINDINGS-DIGEST-KA.md`
  change.
- Production OBS-02: FAIL, `recent_linked_digests=0`.
- `.env` Qdrant cloud endpoint returns 404; diagnostics used local
  `http://localhost:6333`.
- Vercel production deployment / env parity still needs confirmation after push.
- n8n workflows need activation checks: `daily-budget-gate`, daily digest,
  urgent alerts, and perception tick.
- Phase 10/v7 live DB tables and compute layer are not production-applied.
- 7 blank bilingual rows remain to rebuild manually via Phase 5 Manager.
- Phase 6 maintenance todos remain: migration 012 rollback artifacts and
  Georgian imperative-verb lexicon native-speaker review.
- Budget cap/cache-aware pricing follow-up remains open.

## Workstream 0 — Freeze, Backup, and Branch Hygiene

Goal: make all following work auditable and prevent accidental loss.

Owner: Codex, with Shako approval before push/merge if desired.

Tasks:

- [ ] Record current `git status --short --branch`.
- [ ] Separate pre-existing user work (`docs/FINDINGS-DIGEST-KA.md`) from Codex
      repairs in the final commit scope.
- [ ] Fetch origin and inspect the 3 incoming commits.
- [ ] Create a safety branch from the current worktree:
      `codex/260701-100-percent-completion`.
- [ ] Export a quick DB/ops baseline: Supabase row counts, Qdrant point counts,
      Neo4j health, Docker health.
- [ ] Decide commit order:
      1. diagnostics/code-complete repairs,
      2. production activation changes,
      3. v7 compute work,
      4. docs/state updates.

Done criteria:

- Branch exists.
- No user change is overwritten.
- Incoming origin changes are understood before any merge/rebase.

## Workstream 1 — Land Current Diagnostics Repairs

Goal: make today's green diagnostics reproducible from a clean checkout.

Owner: Codex.

Tasks:

- [ ] Review and commit the diagnostics repair set:
      - Docker Qdrant healthcheck.
      - Ruff cleanups.
      - Communicator JSON/fallback robustness.
      - verifier drift fixes.
      - Qdrant missing-points repair utility.
      - Phase 5 ActionPreview UI + typed apply helper.
- [ ] Keep `docs/FINDINGS-DIGEST-KA.md` out of this commit unless Shako says it
      belongs to the same change.
- [ ] Run:
      - `python -m ruff check ...`
      - `cd viewer && npm run check`
      - `python -X utf8 -m scripts.verify_phase2_5`
      - `python -X utf8 -m scripts.verify_phase5 --mode code-complete`
      - `python -X utf8 -m scripts.verify_phase6 --mode code-complete`
      - `python -X utf8 scripts.verify_v7_foundation.py`

Done criteria:

- All above pass.
- Commit message uses Conventional Commit, e.g.
  `fix(diagnostics): restore code-complete verifier chain`.

## Workstream 2 — Production Activation: Viewer, Worker, n8n

Goal: move from "code-complete green" to "production loop actually alive".

Owner: Codex for verification/runbooks; Shako for dashboards/secrets where needed.

Tasks:

- [ ] Push the repaired branch or main after reconciling `origin/main`.
- [ ] Confirm Vercel root directory is `viewer/`.
- [ ] Confirm Vercel env vars:
      - `NEXT_PUBLIC_SUPABASE_URL`
      - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
      - `PHASE5_MANAGER_WORKER_URL`
      - `PHASE5_VOICE_WORKER_URL` if separate
      - `PHASE5_WORKER_AUTH_TOKEN`
      - `NEXT_PUBLIC_API_URL` once v7 worker endpoints exist
- [ ] Trigger Vercel deploy and verify:
      - `/ka`
      - `/en`
      - `/ka/brain`
      - `/ka/research`
      - `/ka/research/trials`
      - `/ka/history`
- [ ] Confirm Railway worker endpoints:
      - `/healthz`
      - `/apply-actions`
      - `/manager/email` or equivalent route behind viewer API
      - `/perception-tick` if exposed
- [ ] Reactivate/import n8n workflows:
      - `perception_tick`
      - `daily-budget-gate`
      - `daily_digest`
      - `urgent_alerts`
      - `daily_spend_report`
- [ ] Run one safe dry/smoke cycle for each workflow where supported.
- [ ] Confirm Phase 2.5 B.1 still sees a recent `perception_tick` run.

Done criteria:

- Vercel production deploy is green.
- Viewer can talk to worker.
- n8n schedules are active.
- No PHI is sent through Telegram/Gmail/Notion.

## Workstream 3 — Fix Production OBS-02 Run Provenance

Goal: every delivered digest/alert/draft can be traced back to a `runs.id`.

Owner: Codex for code and safe smoke; Shako for approving any real delivery.

Tasks:

- [ ] Verify migrations 009 and 010 are applied:
      - `runs.digest_id`
      - `alerts_log.originating_run_id`
      - `outreach_log.originating_run_id`
      - `briefs.originating_run_id`
- [ ] Run a dry delivery path that creates a `runs` row and a digest/draft row
      with `originating_run_id`.
- [ ] If no safe dry path writes delivery rows, add a dedicated smoke mode that:
      - writes a clearly marked `smoke` row,
      - uses redacted/non-PHI content,
      - links to the originating run,
      - does not send external email/Telegram.
- [ ] Rerun:
      `python -X utf8 -m scripts.verify_phase4 --gate obs-02`
- [ ] Rerun full:
      `python -X utf8 -m scripts.verify_phase4 --mode production`

Done criteria:

- Production OBS-02 passes with `recent_linked_digests >= 1`.
- Linkage is created by the real writer path or a sanctioned smoke path, not by
  hand-editing provenance.

## Workstream 4 — Qdrant Production Decision

Goal: eliminate the current local/cloud split.

Owner: Shako decision; Codex implementation.

Decision:

- Option A: Keep Qdrant local for development only, and provision a working
  Railway/Qdrant service for production.
- Option B: Repair/replace Qdrant Cloud URL + API key and use cloud in all
  deployed workers.

Tasks:

- [ ] Pick production Qdrant target.
- [ ] Update Railway env `QDRANT_URL` / `QDRANT_API_KEY`.
- [ ] Update local `.env` only if Shako wants cloud parity locally.
- [ ] Run repair utility against production Qdrant if needed.
- [ ] Add an ops note: local override is allowed only for diagnostics.
- [ ] Rerun Phase 2/2.5 verifiers without manual local override in the target
      environment.

Done criteria:

- No deployed service points at a dead Qdrant endpoint.
- `paper_chunks` embedded count and Qdrant point count match in production.

## Workstream 5 — Data Repair: 7 Blank Rows

Goal: remove the known bilingual backfill scars.

Owner: Shako for content approval; Codex can operate Phase 5 Manager once approved.

Rows from AGENTS:

- Hypotheses:
  - `93426696`
  - `c155e7eb`
  - `dbb0e9f4`
- Therapies:
  - `7d8f2f7c`
  - `fbf4f27f1`
  - `3b47f6ce`
- Plus one remaining blank row from the Phase 6.1 incident audit, to identify
  from live DB scan.

Tasks:

- [ ] Query live DB for blank `{en,ka}` title/name/description fields.
- [ ] Build Phase 5 Manager preview cards for each repair.
- [ ] Shako reviews before/after diff.
- [ ] Apply selected cards through the manager apply route.
- [ ] Verify no blank visible rows remain.
- [ ] Update the incident note / STATE.

Done criteria:

- Viewer no longer surfaces blank titles/names for known rows.
- All changes are audited in `manager_actions`.

## Workstream 6 — Phase 6 Maintenance Closure

Goal: close the two P2 hygiene items that keep production-mode evidence weaker
than code-complete evidence.

Owner: Codex + Shako.

Tasks:

- [ ] Migration 012 rollback artifacts:
      - capture current `pg_dump` snapshots,
      - capture policy snapshots,
      - write `post_apply_smoke.txt`,
      - rerun `verify_phase6 --mode production --bucket B`,
      - move todo to completed.
- [ ] Georgian lexicon native-speaker review:
      - Shako approves/removes/adds D-05 patterns,
      - remove `TODO(shako-review)` markers,
      - rerun `pytest tests/test_imperative_verb_lint_georgian.py`,
      - rerun `verify_phase6 --bucket C --mode code-complete`,
      - move todo to completed.

Done criteria:

- No Phase 6 P2 maintenance files remain pending.
- Production bucket B and code-complete bucket C are green.

## Workstream 7 — Budget and Cost Hardening

Goal: prevent both runaway spend and false budget shutdowns.

Owner: Codex.

Tasks:

- [ ] Raise default daily cap from `$1.50` to `$5.00` in code and n8n workflow.
- [ ] Update runbooks that mention `$1.50/day`.
- [ ] Refactor LLM cost accounting for:
      - input tokens,
      - cache creation tokens,
      - cache read tokens,
      - output tokens.
- [ ] Add tests for Sonnet and Haiku cache-aware pricing.
- [ ] Verify `check_daily_budget()` still blocks with `raise_on_over=True`.
- [ ] Restart `daily-budget-gate` in n8n with the same cap.

Done criteria:

- Spend ledger is not materially over/under-counting cache hits.
- Daily budget gate works in code and n8n.

## Workstream 8 — Phase 10 / v7 Live Compute Layer

Goal: replace honest mock v7 surfaces with live compute-backed data.

Owner: Codex; Shako for DB/apply approval.

Required live tables from AGENTS:

- `016 belief`
- `018 scm`
- `019 sim`
- `020 active`

Tasks:

- [ ] Read existing v7 migration files and verifier expectations.
- [ ] Take Supabase backup/snapshot before applying new DDL.
- [ ] Apply missing migrations to live DB.
- [ ] Verify PostgREST no longer returns 404 for v7 tables.
- [ ] Implement/verify compute worker:
      - PyMC belief update,
      - DoWhy / SCM causal estimates,
      - TVB simulation hooks,
      - active-learning / next-best-question endpoints.
- [ ] Add GET endpoints expected by viewer.
- [ ] Set Vercel `NEXT_PUBLIC_API_URL`.
- [ ] Replace mock-banner state with live-data state only after endpoint
      contracts pass.
- [ ] Run v7 verifiers end-to-end.

Done criteria:

- v7 frontend is backed by live DB/API data.
- Mock banner is gone only where data is genuinely live.
- `verify_v7_*` chain passes.

## Workstream 9 — Clinical Trials and Outreach Completion

Goal: turn trial discovery into safe next actions.

Owner: Codex + Shako/clinician review.

Tasks:

- [ ] Keep 6h trials refresh wired into perception tick.
- [ ] Add or finish B5 outreach draft generation for PI/coordinator contacts.
- [ ] Ensure every outreach draft is Gmail draft-only, never auto-send.
- [ ] Add CTIS age-code lookup if available.
- [ ] Add WHO ICTRP / EudraCT / national registries only if API/legal path is
      clear; otherwise document manual/on-demand route.
- [ ] Add status-change alerts for trials moving recruiting -> closed or
      identified -> ineligible.

Done criteria:

- A newly identified trial can produce a sourced, redacted Gmail draft.
- Trial status changes are visible in brief/Telegram without PHI leakage.

## Workstream 10 — Backups, Restore, and Observability

Goal: make failure recoverable.

Owner: Codex for scripts; Shako for cloud credentials.

Tasks:

- [ ] Supabase weekly `pg_dump` to R2.
- [ ] Neo4j backup script + restore script.
- [ ] Qdrant snapshot/export path.
- [ ] R2 artifact inventory check.
- [ ] Daily spend report verified.
- [ ] Health monitor for:
      - Railway worker,
      - n8n schedules,
      - Vercel deploy status,
      - Qdrant/Neo4j reachability,
      - PostgREST 404 on critical tables.
- [ ] Run restore drill on non-production target.

Done criteria:

- A documented restore path exists for Supabase, Neo4j, Qdrant, and R2.
- Monitoring catches the current class of failures before a human notices.

## Workstream 11 — 14-Day Acceptance Window

Goal: prove the system fulfills its core value in real operation.

Owner: Shako + Codex.

Tasks:

- [ ] Define acceptance dashboard:
      - new evidence rows per day,
      - new/high-priority leads,
      - clinical trials identified/evaluating,
      - delivered digests,
      - spend,
      - failures.
- [ ] Run for 14 days.
- [ ] Confirm at least one credible lead has:
      - source provenance,
      - evidence grade/confidence,
      - family-readable explanation,
      - clinician-discussion framing,
      - no PHI leak,
      - action/outreach path.
- [ ] Review false positives and missed-lead risk.
- [ ] Update AGENTS.md / STATE / exit report.

Done criteria:

- The system can be trusted as an always-on research assistant.
- Remaining items are explicitly v2 enhancements, not v1 production blockers.

## Final Step List

1. Freeze git state, create a branch, and protect existing user changes.
2. Commit today's diagnostics repairs and rerun code-complete verifier chain.
3. Reconcile with `origin/main`, push, and verify Vercel production deploy.
4. Activate/verify Railway + n8n production workflows.
5. Fix production OBS-02 by generating a real/smoke linked digest through the
   writer path.
6. Choose and repair the production Qdrant target.
7. Rebuild the 7 blank bilingual rows through Phase 5 Manager.
8. Close Phase 6 maintenance todos.
9. Raise budget cap and implement cache-aware LLM pricing.
10. Apply Phase 10/v7 live DB migrations and worker endpoints.
11. Wire v7 viewer to live API and remove mock banners only after verification.
12. Finish clinical-trials outreach/status-change loop.
13. Add backup/restore/monitoring coverage.
14. Run the 14-day acceptance window and update canonical docs.
