# SmartWater Zambia — Acceleration Readiness Audit

**Baseline inspected:** 2026-12-19. This is a repository/code audit, not a production penetration test or field validation. Status labels describe evidence present in this checkout; runtime verification was blocked initially by absent dependencies.

## Architecture inventory and trace

- **Web:** React/Vite single-page application under `WEB/`; API clients and UI in `WEB/src`. Browser tests in `WEB/tests`; build/test use Vite/Vitest.
- **Backend:** Express/Node ESM API in `BACKEND/src/server.js`, controller/service split, shared SQL adapter in `BACKEND/src/database/db.js`; PostgreSQL/Supabase and local SQLite support. SSE realtime service and database change bridge exist.
- **Database:** canonical forward migrations under `supabase/migrations/`; schema, RLS, installations/calibration, cases, telemetry metadata and faults are represented by migration history. API use of privileged Postgres credentials can bypass RLS (explicitly acknowledged in `ARCHITECTURE.md`).
- **Android:** native Kotlin/Jetpack Compose application under `APP/android/app/src/main`; Retrofit API service, authentication and reporting screens. Android CI exists at `.github/workflows/android.yml`.
- **Firmware:** ESP32 Arduino firmware and CLI simulator under `FIRMWARE/`. Setup and wiring limitations are described in `FIRMWARE/README.md`.
- **Deploy/CI:** GitHub workflows in `.github/workflows/`; Docker/Fly/Render and Cloudflare configuration in root plus `WEB/`. Deployment guidance is in `DEPLOYMENT.md` and `DEPLOY_FREE_TIER.md`.

### Telemetry path

Firmware/simulator posts to `POST /api/iot/readings` (alias `/api/readings`) with device identity and `x-api-key`. `IoTController.ingestReading` validates payload/timestamp, hashes and timing-safely compares the key against registered device hash, confirms active device-to-tank assignment and installation geometry, calculates volume, persists reading and metadata in a transaction, updates tank/device state, invokes alert processing best-effort, then broadcasts SSE updates. See `FIRMWARE/maji_smart_esp32/maji_smart_esp32.ino`, `FIRMWARE/simulator/iot_simulator.js`, `BACKEND/src/controllers/iotController.js`, `BACKEND/src/lib/tankGeometry.js`, `BACKEND/src/services/alertService.js`, `BACKEND/src/services/realtimeService.js`.

## Feature maturity matrix

| Capability | Status | Evidence / qualification |
|---|---|---|
| Telemetry authentication, assignment and geometry checks | Implemented — unverified | `iotController.js`; tests `tests/iotIngestion.test.js`; baseline tests could not import Express until dependency installation. |
| Telemetry persistence and tank volume calculation | Implemented — unverified | transaction and `telemetry_metadata` write in controller; `lib/tankGeometry.js`; tests `tankGeometry.test.js`. |
| Source timestamp validation | Partial | accepts only ±5 minutes and stores `measured_at`; no idempotency key or clear out-of-order rejection, and server receipt time is separate. |
| Device offline/fault indication | Implemented — unverified | `deviceMonitorService.js`, fault handling in `iotController.js`; monitor interval and deployment behaviour need runtime proof. |
| Offline device store-and-forward | Missing / Blocked by hardware verification | Simulator exists, firmware path needs confirmation for durable queue, acknowledgement, bounded retries and restart recovery; no field test evidence. |
| Tank installation and calibration records | Implemented — unverified | `installationController.js`, migrations `20261031000004_tank_installation.sql`, `20261031000006_calibration.sql`; API routes admin-gated. |
| Threshold alerts, acknowledgement and resolution | Implemented — unverified | `alertService.js`, `alertController.js`; lifecycle and deduplication need targeted verification. |
| Reports and status audit history | Implemented — unverified | `reportController.js`, report migrations and backend tests; public/private reporter data and tenant boundaries need review. |
| Case workflows / analytics | Partial | case controller and report intelligence exist; full operational work-order/technician lifecycle is not evidenced. |
| GIS/web dashboard | Implemented — unverified | React app and geo tests; verify current data freshness and live API path. |
| Android customer reporting | Implemented — unverified | Compose screens and Retrofit service exist; no offline queue or Android test suite found in inspected paths. |
| Authentication and roles | Partial | JWT/auth middleware, login/Google auth and admin role gates; visible role vocabulary is primarily admin/customer/technician, not a complete least-privilege utility org model. |
| Tenant/organisation isolation | Partial / high-risk | RLS migrations exist, but ARCHITECTURE documents privileged `postgres` API connection bypassing RLS; several public/optional-auth routes require object-level and organization review. |
| Automated verification | Partial | backend and web suites, Android CI; baseline backend 18 tests passed, 3 suites failed to import due to missing `express`, one integration test skipped; web build stopped (`vite` absent). |
| Production deployment/observability | Partial | health endpoint, structured deployment configs and runbooks exist; verify secrets, backups/restore, alerting, and a real deployed topology. |

## Security and reliability risks to track

1. **P0 tenant isolation:** current user/owner checks are not equivalent to organization-wide access control; API's privileged DB role bypasses RLS. Review every route for authentication and object authorization; do not assume client-supplied IDs imply membership. Concrete findings: `stationController.getSummary` previously aggregated private and public asset metrics without auth; this session changed it to use the existing profile ownership boundary (anonymous: unowned assets; authenticated: unowned plus own; admin: all). Report aggregates remain community-wide. `getAllStations`/`getAllTanks` routes use optional auth and `visibleTank` includes rows with `owner_id IS NULL` for non-admins; `alertController.getAlerts` likewise exposes unowned alerts to anonymous callers. Admin actions are separately guarded in `server.js`, but route visibility is not organization tenancy.
2. **P0 telemetry integrity:** no observed idempotency/deduplication constraint or explicit ordering policy. Five-minute timestamp limit rejects old buffered readings, conflicting with store-and-forward requirements. Make policy deliberate before enabling queued historical data.
3. **P0 device lifecycle:** shared key hash check and credential replacement routes exist; provisioning, rotation/revocation process, rate limits, replay/idempotency and audit trail require verification.
4. **P0 freshness/alerts:** establish user-visible stale states and test recovery/deduplication/escalation, including failure after reading persistence.
5. **P1 offline:** Android offline behaviour and firmware durable buffering/sync acknowledgement are not verified. Network retry must not duplicate readings.
6. **P1 auditability:** report history is represented; alert/case/work-order state-change audit, assignment and completion evidence require an end-to-end implementation check.
7. **P1 data/operations:** validate timestamps and units consistently across SQLite/Postgres; document backups/restore, secret rotation, logging/metrics, notification failure visibility and deployment health.
8. **Field validation:** no physical sensor accuracy, calibration, power, enclosure or network results are available in the repository evidence. Do not present them as validated.

## Baseline checks (before dependency install)

- `cd BACKEND && npm test`: **failed to fully execute**; 18 pass, 3 test files fail loading because `express` is not installed; 1 PostgreSQL integration test skipped without `TEST_DATABASE_URL`.
- `cd WEB && npm run build && npm test`: **stopped at build** because `vite` is not installed; web tests did not run.
- No Android Gradle or physical firmware checks run in this audit pass.

See `docs/ACCELERATION_IMPLEMENTATION_PLAN.md` for prioritized next steps and progress log.
