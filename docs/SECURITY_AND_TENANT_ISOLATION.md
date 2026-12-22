# Security and Tenant-Isolation Assessment

**Status:** interim assessment, updated 2026-12-19. This is not a penetration test or a claim of production security. Current access scopes use per-profile `owner_id`; an organization membership model is not present in the inspected schema.

## Current identity and trust boundaries

- User API sessions are JWTs checked in `BACKEND/src/middleware/auth.js`; the middleware reloads the current profile and role from `profiles`. `requireAdmin` gates administrative endpoints.
- Device ingestion uses `x-api-key` (or bearer token), hashes the submitted key, timing-safely compares it with `monitoring_devices.api_key_hash`, verifies active status and device-to-tank assignment, then requires a registered installation (`BACKEND/src/controllers/iotController.js`). Device credential replacement/provisioning is admin-routed.
- PostgreSQL/Supabase migrations enable RLS, but the API's configured PostgreSQL connection uses a privileged role that bypasses RLS, as noted in `ARCHITECTURE.md`. In this deployment mode, server controller checks—not RLS—are the effective authorization boundary.
- The API supports SQLite locally and PostgreSQL in deployment. Every access-control SQL change must be exercised against both dialects; live PostgreSQL integration was not available during this pass.

## Interim asset visibility policy implemented

Existing `tank_installations.owner_id` is a nullable profile reference. Until organizations and explicit publication grants exist, existing product semantics are retained:

- Anonymous/community requests can see unowned assets (`owner_id IS NULL`).
- Authenticated non-admin requests can see unowned assets and assets owned by their own profile.
- Admin requests can see all assets.

The dashboard summary now uses that scope for station/tank/device/active-alert totals. The dashboard endpoint uses optional authentication so current public community views continue to function. Community-report counts in the summary remain global; report privacy must continue to be reviewed independently. This interim rule does **not** implement utility organizations, delegated access, cross-user utility teams, or explicit public consent.

The station/tank list and detail handlers already apply the corresponding asset predicate in `BACKEND/src/controllers/stationController.js`. A regression test in `BACKEND/tests/usersReports.test.js` temporarily assigns an unowned fixture asset to a profile and verifies anonymous list/summary exclusion while admin totals include it; the test restores the original owner in `finally`.

## Routes requiring ongoing review

- Public/optional-auth: `/api/dashboard/summary`, `/api/stations`, `/api/stations/:id`, `/api/tanks`, `/api/tanks/:id`, `/api/alerts`, report listing/detail/submission, telemetry history.
- Authenticated/admin-gated: user management, installation and calibration management, analytics, report status/case actions, alert acknowledgement/resolution, tank updates.
- Telemetry writes: `/api/iot/readings` and `/api/readings`; simulator route delegates to the same device credential checks.
- Realtime: `/api/realtime/stream` checks configured origin but does not authenticate or tenant-filter SSE events. Current broadcasts are primarily invalidation events; data is reloaded through scoped APIs. Treat this as a residual exposure/availability risk and review before broadcasting payloads or adding customer-specific events.

Route inventory above is a triage map, not proof every object read/write has correct authorization. Controller-specific checks and query joins must be verified, especially for report reporter data, alert state transitions, station nested data and detail endpoints.

## Priority remediation plan

1. **P0 — Organization model and access mapping:** choose organization membership/roles and asset ownership representation; migrate forward-only; define public access/grants instead of overloading `NULL owner_id` as public. Maintain existing records conservatively and test cross-organization reads/writes.
2. **P0 — Effective least-privilege DB access:** replace privileged runtime database role where feasible, or explicitly document and constrain the service boundary; verify RLS policies with real authenticated DB roles and test bypass paths. Never use the Supabase service-role key in browser/mobile code.
3. **P0 — Object authorization matrix:** enumerate all routes, methods, actions and related object access. Add 401/403/404 tests for anonymous, customer, admin and different-owner users. Include nested readings, alerts, reports and station details.
4. **P0 — Telemetry integrity:** define idempotency/event ID and source/receipt-time rules before adding store-and-forward. Current ingestion rejects supplied measurements more than five minutes away from server time; no durable device queue is evidenced. Do not replay data with fabricated timestamps.
5. **P1 — Realtime and abuse controls:** decide if SSE remains public invalidation-only; add safe tenant-aware channels or authenticated event delivery if payloads expand. Rate-limit login, report submission and device credential attempts; monitor failures.
6. **P1 — Audit/security operations:** record credential rotations, access changes and alert/report lifecycle actors; review secret rotation, backup/restore, dependency advisories and production log redaction.

## Verification currently available

- Local SQLite backend suite with test-only `JWT_SECRET` and `IOT_API_KEY`: **67 passed, 1 skipped**; skipped test needs `TEST_DATABASE_URL`.
- Cross-profile authorization coverage is incomplete. Existing test only demonstrates the public-vs-profile ownership boundary for the dashboard summary and public tank list, not a complete cross-tenant guarantee.
- Physical hardware, production credentials, production database role behavior, Supabase RLS behavior, backup restore, and live deployment have not been validated in this pass.
