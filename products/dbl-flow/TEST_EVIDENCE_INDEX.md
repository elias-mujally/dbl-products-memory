# Test Evidence Index — DBL Flow

## Authoritative Verification Suites (`elias-mujally/DBL-Flow`)

| Suite Category | Command / File | Verified Scope | Evidence Status |
| :--- | :--- | :--- | :---: |
| **Backend Unit & Packaging Suites** | `cd app && npm run build && npm test` (`53` tests across `core`, `security`, `automation`, `phase03_3`, `phase03_3_1`, `phase03_4`, `phase03_5c_1_packaging`, `cr01`, `cr02`, `cr04`, `cr05`, `cr06`) | Money math, scrypt, RBAC, prompt isolation, AI grounding validator, CRLF normalization packager, WhatsApp signature/window, HMAC backup logic, SBOM/docs consistency | `PASS` (local + CI) |
| **Frontend Unit Suite** | `cd app/web && node --test tests/reliability.test.ts` | Client reliability helpers (idempotency keys, validations, staff mutation guards) | `PASS` (CI) |
| **PG 17 Integration Suites** | `cd app && npm run test:integration` (`12` suites incl. `cr01`, `cr02`, `cr04`, `cr05`, `security`, `automation`, `phase03_5b*`) | Transactional orders, stock `FOR UPDATE`, Outbox, scheduler lease recovery, Recovery Quarantine, WhatsApp webhooks/window, `ops/health`, `audit_events` immutability | `PASS` (CI) |
| **Failure Injection Suite (`FI-01..FI-10`)** | `bash tests/run-failure-injection.sh` | Real PG 17 + `restore.sh` crashes (`SIGTERM`/`SIGKILL`/`PG restart`/`sentinel`/`FI-09` privilege checks) verifying `RESTORE_INCOMPLETE_FAIL_CLOSED` & `0` duplicate outbound sends | `PASS` (CI) |
| **Interactive Browser E2E (Playwright Chromium)** | `verify-ui-regression.mjs`, `verify-force-password-change.mjs`, `verify-cr02-interactive.mjs`, `verify-cr04-interactive.mjs` | AR/EN RTL/LTR, Dark/Light themes, forced first-login password rotation, live DB `audit_events` for staff RBAC/reconciliation/recovery exit, interactive WA reply | `PASS` (CI — Playwright `--no-sandbox` inside CI runner only) |
| **Windows CRLF Packaging & Linux Clean Acceptance** | `.github/workflows/ci.yml` (`windows-crlf-release-packaging` + `linux-clean-production-acceptance`) | CRLF Windows checkout -> LF release tarball (`MANIFEST.json`, `CHECKSUMS.sha256`, `n8nIncluded: false`) -> clean Ubuntu extraction, bootstrap, `/healthz`, `ops/health` | `PASS` (CI) |
| **CR-05 Production Qualification Suite** | `tests/ci/verify-cr05-qualification.sh` | Dual-tenant isolation (`cr05a`/`cr05b`), key separation, HMAC tamper reject, encrypted DR (`rtoMs=9265`), real `cron`, `ops-health` failure alerts, real `CR-02 -> CR-05 RC` upgrade, rollback gate | `PASS` (CI `49209335857`, `49210070517`) |
| **Live Channel Acceptance** | `scripts/verify-telegram-live.mjs`, `scripts/verify-whatsapp-live.mjs` | Real device / live token verification | `BLOCKED` (`exit 2` until live creds provided) |

## Key CI Run Links

- **CR-04 Post-Merge `main`**: [Run `49161947649`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49161947649) — 5/5 green (`9bac82b4bf4d8fb22979ce53bfe933be6443113d`)
- **CR-05 PR #5 Closure**: [Run `49209335857`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49209335857) — 5/5 green (`9b87e36cefb4cfd27a9d2c06a22a8fa0141cd198`)
- **CR-05 Post-Merge `main`**: [Run `49210070517`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49210070517) — 5/5 green (`bb68f5d6dc3945015fc50eab18931b9a0c708469`)
- **CR-06 PR #6 Closure**: [PR Run `49211174020`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49211174020) & [Push Run `49211167313`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49211167313) — 5/5 green (`24330a70eae672191f2de94fab083310b54549cd`)
- **CR-06 Post-Merge `main` (Approved CR-07 Audit Baseline)**: [Run `49293961232`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49293961232) — 5/5 green (`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`)
