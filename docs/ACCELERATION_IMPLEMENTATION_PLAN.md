# Acceleration Implementation Plan

This plan is evidence-led and incremental. Effort is relative (S: days, M: roughly one to two weeks, L: multiple weeks, depending on scope and validation); not a schedule commitment.

| Priority | Work | Dependencies | Acceptance criteria | Effort / risk |
|---|---|---|---|---|
| P0 | Verify route authorization and tenant boundaries | Inventory organization schema and route tests | Every private read/write is server-side scoped; cross-tenant denial tests; documented privileged DB/RLS boundary | L; high risk until schema/role model clear |
| P0 | Telemetry idempotency, ordering and timestamp contract | Decide delayed-reading policy; migration forward-only | Duplicate retry cannot create duplicate reading/alert; source and receipt times retained; ordering cannot regress latest tank state; simulator regression tests | M; migration and dual DB semantics risk |
| P0 | Device provisioning and key lifecycle | Existing installations/device model | Revoke/rotate verified; no key disclosure; ingestion throttling and audit; documented operator process | M; avoid breaking deployed devices |
| P0 | Freshness and alert lifecycle | Device monitor, alert schema | Freshness visible, alert dedup/recovery verified; notification failure observable; no false healthy status | M |
| P0 | Hardware store-and-forward validation | Firmware, device flash capacity and sensor hardware | Bounded durable queue; retry/backoff/ack; restart recovery and tests; field limitations documented | M/L; physical validation required |
| P0 | Reproducible synthetic demo | Existing demo services and data controls | One documented script drives clearly-labelled synthetic data without production edits; no synthetic claims as pilot outcomes | M |
| P1 | Work order/technician vertical slice | Case/report model, roles and audit | Authorized creation/assignment/status/evidence/verification persisted and audited; API and workflow tests | L |
| P1 | Android network/offline efficiency | Existing Retrofit and auth | bounded polling/retries, user-visible stale/offline state; offline submission behavior explicit and tested | M |
| P1 | Backup, restore, deploy and observability | Hosting access/environment configuration | Tested restore procedure, health/readiness, actionable failure logs, secret inventory; no production credentials in repo | M |
| P1 | Pilot instrumentation and management reporting | Pilot customer agreement/data | Definitions for reliability, measurement accuracy, alert usefulness, response times and adoption; no fabricated outcomes | M |
| P2 | Explainable depletion anomaly, GIS correlation and authorized-data assistant | Reliable telemetry and report data | hypotheses clearly distinguished from facts; evidence and tenant scoping; evaluation before promotion | L |

## Sequence and immediate next step

1. Audit complete (repository state summarized in `ACCELERATION_READINESS_AUDIT.md`).
2. Install locked dependencies and rerun tests/builds to establish executable baseline.
3. Trace actual data model and all route/controller authorization. Prioritize safe fixes with cross-scope regression tests; do not claim tenant isolation until proven.
4. Harden telemetry duplicate/order semantics via additive migration and simulator/tests only after verifying supported DB dialect and historical consumers.
5. Verify device/alert lifecycle and then field-buffer behavior; retain physical validation as an explicit gate.
6. Build coherent demo and operations workflow in vertical slices.

## Progress log

- **2026-12-19 — Started:** repository inventory, architecture docs, telemetry controller, route registrations, test files, migrations, Android source presence, firmware and CI/deployment paths inspected. Drafted maturity audit and prioritized plan. Linear tracking created: [FIN-21](https://linear.app/final-year-projects-leo/issue/FIN-21/smartwater-acceleration-repository-audit-and-p0-pilot-readiness).
- **2026-12-19 — Baseline unblocked:** installed existing locked dependencies with `npm ci` in `BACKEND/` and `WEB/` (no manifest/lockfile changes). Web production build succeeded (Vite warns the minified JS chunk is 728.83 kB); web tests: 8/8 pass. Backend tests pass with CI-equivalent temporary env (`JWT_SECRET` and `IOT_API_KEY`): **65 passed, 1 skipped**, PostgreSQL integration skipped without `TEST_DATABASE_URL`. The earlier failure was missing local test environment, not a regression; CI already defines these variables. npm reports 1 moderate backend dependency advisory and 1 moderate + 1 critical web dependency advisory; not auto-fixed to avoid unreviewed dependency changes.
- **2026-12-19 — Authorization trace:** concrete unauthenticated aggregate/exposure paths documented in the audit: dashboard summary totals all data; optional-auth tank/station and alert list routes expose rows marked unowned. This repository currently models installation ownership by individual profile (`owner_id`), not organizations. No authorization behavior changed yet: silently closing public/shared views or inventing an organization model would be a product decision and may disrupt the existing demo. Next vertical slice should agree and test an explicit public/community-vs-utility visibility policy, then apply it consistently.
- **2026-12-19 — First bug-fix slice:** fixed station detail endpoint's missing `visibility`/`viewer` variables, which caused `/api/stations/:id` to return a generic 500. Added a regression test confirming visible station detail includes tank and recent-report arrays. Full backend suite: **66 passed, 1 skipped** (PostgreSQL integration unavailable without `TEST_DATABASE_URL`).
- **2026-12-19 — Public/private summary scope:** `/api/dashboard/summary` now uses the same profile-owner boundary as the asset list: anonymous users get unowned assets; authenticated users get unowned plus their own; administrators get all assets. Device, tank, active alert and station metrics use this scope. Added an integration regression test that temporarily assigns a seeded public asset to a profile and proves it disappears from anonymous summary/list results while remaining visible in admin totals; ownership is restored in `finally`. Backend suite: **67 passed, 1 skipped**. This is a transitional per-profile rule, not organization-level tenant isolation or a substitute for DB RLS.
