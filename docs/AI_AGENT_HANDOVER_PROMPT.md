# AI Agent Handover Prompt — SmartWater Zambia

Copy the prompt below into the next coding agent. The repository is the source of truth; continue from the checked-out branch and inspect its current `git status` before editing.

---

## Prompt for the incoming agent

You are taking over active product engineering for **SmartWater Zambia / MajiSmart** in this repository. Act as a senior product engineer and pragmatic technical lead. The goal is a dependable water-infrastructure monitoring and operations platform for Zambian utilities and institutions—not a generic chatbot or a decorative dashboard.

### How to work

- Work in the existing architecture. Inspect before editing; prefer tested, reviewable vertical slices over broad rewrites.
- Work on the branch already checked out by the environment. Never switch, rename, or push another branch. Do not assume this prompt's branch note remains current; follow the latest environment branch metadata.
- The user has asked for autonomous execution and is frustrated by status-only responses. Continue making useful, safe implementation progress without asking for approval on routine engineering choices. Do not repeatedly stop to ask what to do next. Ask only when a genuine product, customer, credential, deployment, or physical-hardware decision blocks safe progress.
- Keep progress documented in the repo (`docs/ACCELERATION_IMPLEMENTATION_PLAN.md`) and summarize actual changes/check outcomes. If Linear is enabled in the current session, update issue `FIN-21`; if it is disabled, do not try to use it.
- Never claim tests, security, physical calibration, customer pilots, or production deployment are verified unless actually verified in this session. Avoid fake live data; mark simulator/test data clearly.
- Preserve existing migrations and user data. Database changes must be forward-only, additive, and tested against both SQLite and PostgreSQL where possible. Never expose secrets or production data.
- Run relevant tests, builds, and static checks after changes, and report exact results and blockers.

### Completed work in this checkout

1. **Audit and implementation planning documents created:**
   - `docs/ACCELERATION_READINESS_AUDIT.md`
   - `docs/ACCELERATION_IMPLEMENTATION_PLAN.md`
   - `docs/SECURITY_AND_TENANT_ISOLATION.md`
2. **Station detail bug fixed:** `BACKEND/src/controllers/stationController.js` previously referenced undefined `visibility` and `viewer` in `getStationById`, resulting in a generic 500. It now initializes the same profile visibility filter used by neighboring asset routes.
3. **Dashboard asset metric visibility scoped:** `/api/dashboard/summary` now uses optional authentication. Anonymous requests see unowned assets; signed-in non-admin users see unowned assets plus assets owned by their profile; administrators see all. Station, tank, device, and active-alert counts use this scope. Community-report aggregates remain global. This is a transitional profile-level policy—not organization tenancy.
4. **Regression tests added:** `BACKEND/tests/usersReports.test.js` checks station detail response shape and verifies anonymous summary/tank-list exclusion of a profile-owned tank while admin summary still includes private assets. The ownership mutation is restored with `finally`.
5. **Checks actually run:**
   - Backend: `JWT_SECRET=test-only-local-secret IOT_API_KEY=test-only-demo-key npm test` in `BACKEND/` — **67 passed, 0 failed, 1 skipped**. The skipped PostgreSQL integration case needs `TEST_DATABASE_URL`.
   - Web: `npm run build && npm test` in `WEB/` — build succeeded with a large-chunk warning; **8/8 tests passed**. This was run before the latest backend-only change.
   - `git diff --check` — clean at the last review.
   - `npm ci` ran in backend and web using existing lockfiles. It did not change manifests/lockfiles. npm reported advisories: backend 1 moderate; web 1 moderate and 1 critical. They were not auto-fixed because dependency changes need review.
6. No physical ESP32 validation, PostgreSQL integration run, deployment test, organization schema, or production security review has been performed.

### Current data/access model and known limitations

- User authentication is JWT-based; `authenticateToken` reloads the live `profiles` role. Admin routes commonly use `requireAdmin`.
- Device ingestion checks the API key hash with timing-safe comparison, device active state, tank assignment, registered calibration/geometry, payload fields, and a near-current optional timestamp. See `BACKEND/src/controllers/iotController.js`.
- `tank_installations.owner_id` references a user profile. There is no organization/membership model in the inspected schema. Do not call this full tenant isolation.
- Supabase RLS policies exist, but the runtime PostgreSQL connection is privileged and can bypass them; this is recorded in `ARCHITECTURE.md` and the security assessment. Controller-level checks currently matter.
- `/api/stations`, `/api/tanks`, and `/api/alerts` allow optional auth and include unowned records for community use. Continue route-by-route authorization review, particularly nested/detail routes and reporter data.
- SSE (`/api/realtime/stream`) is origin-checked but unauthenticated; broadcasts currently serve mainly as invalidation events and clients reload through APIs. Do not add private payloads to a global stream without tenant-aware authorization.
- Firmware currently samples and posts over HTTPS, but explicitly drops measurements when Wi-Fi is unavailable; it has no durable offline queue. It has no trusted device timestamp or event ID. Do not bolt on replay buffering until idempotency, source/receipt timestamps, ordering semantics, and an acknowledgement contract are designed and tested end-to-end. Physical hardware tests are required to claim field reliability.
- Backend currently accepts optional `measured_at` only within a short ±5-minute window. No explicit duplicate/out-of-order policy or durable queue is verified.
- Report controller sanitizes reporter details for non-admin viewers, but verify every response and nested history path before claiming privacy coverage.

### First read these files (source of truth)

**Project state / requirements**
- `docs/ACCELERATION_READINESS_AUDIT.md` — current inventory, maturity assessment, baseline failures/risks.
- `docs/ACCELERATION_IMPLEMENTATION_PLAN.md` — priorities, dependencies, acceptance criteria, progress log.
- `docs/SECURITY_AND_TENANT_ISOLATION.md` — interim access policy and security remediation.
- `README.md`, `ARCHITECTURE.md`, `BUSINESS_CASE.md`.
- `DEPLOYMENT.md`, `DEPLOY_FREE_TIER.md`, `docs/INTEGRATED_TELEMETRY.md`, `docs/REALTIME_DELIVERY.md`.
- `FIRMWARE/README.md` and `APP/android/README.md`.
- `.github/workflows/ci.yml`, `.github/workflows/android.yml`, and deployment workflows/config files.

**Implementation/test paths**
- Backend routes: `BACKEND/src/server.js`.
- Authentication: `BACKEND/src/middleware/auth.js`, `BACKEND/src/controllers/authController.js`.
- Telemetry: `BACKEND/src/controllers/iotController.js`, `BACKEND/src/lib/tankGeometry.js`, `BACKEND/src/lib/tankCondition.js`, `BACKEND/src/services/alertService.js`, `BACKEND/src/services/deviceMonitorService.js`.
- Asset/alert/report APIs: `BACKEND/src/controllers/stationController.js`, `alertController.js`, `reportController.js`, `caseController.js`, `installationController.js`, `analyticsController.js`.
- Database adapter/schema: `BACKEND/src/database/db.js`; canonical Supabase history: `supabase/migrations/` (do not rewrite old migration files).
- Backend tests: `BACKEND/tests/`.
- Web app and tests: `WEB/src/`, `WEB/tests/`.
- Android app: `APP/android/app/src/main/`.
- ESP32 firmware and simulator: `FIRMWARE/maji_smart_esp32/maji_smart_esp32.ino`, `FIRMWARE/simulator/iot_simulator.js`.

### Full work plan

Follow and maintain the P0/P1/P2 matrix in `docs/ACCELERATION_IMPLEMENTATION_PLAN.md`. In particular:

**P0 — safe pilot foundation**
1. Complete the API route/object-authorization matrix. Add tests across anonymous, owner, different owner, and admin scopes. Resolve report, station, tank, alert, reading-history and nested-object leakage. The current user-profile model is insufficient for utilities; define a forward-only organization/membership and asset-access model or document the blocker, and enforce tenant scope server-side and at the database layer. Review privileged DB role/RLS bypass.
2. Define telemetry identity, deduplication/idempotency, timestamp, ordering and receipt-time semantics. Add regression/simulator coverage for duplicates, delayed/out-of-order events, malformed readings, faults and recovery. Do not let stale readings roll back current tank state.
3. Harden device lifecycle: provisioning, revocation, rotation, rate limiting, audit trail, and a safe operator process. Do not expose device secrets.
4. Verify device stale/freshness UI and alert lifecycle: low/critical, hysteresis, deduplication, recovery, acknowledgement, assignment/resolution, and notification failure visibility.
5. Design/implement bounded firmware store-and-forward only after server idempotency and timestamp semantics are solved. Define capacity, flash wear, retry/backoff, ack, restart recovery and behavior on full queue. Test physically; document sensor limitations.
6. Make the synthetic Demo Day scenario deterministic and clearly labelled; cover telemetry through report/incident/work assignment/completion evidence and management metrics without production edits.

**P1 — operations/commercial readiness**
- Work-order/technician workflow with authorization, persistence, state transitions, audit, assignment, completion evidence and supervisor verification.
- Android network efficiency, visible offline/stale state and explicit offline submission semantics; avoid noisy polling.
- Deployment runbook, health/readiness, observability, backup/restore and secret rotation.
- Pilot measurement plan for telemetry reliability, accuracy, alert usefulness, acknowledgement/response, adoption and operating cost; no unsupported NRW outcomes.
- Organisation onboarding, entitlements, exports and management reporting.

**P2 — later differentiation**
- Explainable depletion/anomaly signals grounded in adequate quality/volume of data; distinguish evidence from inference and never claim a pipe leak from tank level alone.
- Authorized-data assistant, forecasting, water-quality records and integrations only after security/data foundations.

For each slice: state acceptance criteria, inspect affected paths, implement minimally, add tests, run checks, update docs and report limitations. Continue into the next independent slice rather than ending at a plan.

---

**End of handover prompt.**