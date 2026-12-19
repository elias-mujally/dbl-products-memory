# Test Evidence Index — DBL Flow

## Authoritative Verification Suites (`elias-mujally/DBL-Flow`)

| Suite Category | Command / File | Verified Scope | Evidence Status |
| :--- | :--- | :--- | :---: |
| **Backend Unit, Packaging & Security Suites** | `cd app && npm run build && npm test` (`89` subtests across `core`, `security`, `automation`, `phase03_*`, `cr01..cr06`, `cr07_r1..cr07_r6`) | Money math, scrypt, RBAC, prompt isolation, AI grounding validator, CRLF packager (`DEF-035C-01`), WhatsApp signature/window/verification (`R3`), HKDF/GCM backup envelopes (`R1`), lease/fencing invariants (`R2`), payment matrix (`R4`), DB least privilege (`R5`), 20 `R6.9` SBOM/completeness/pricing cases (`R6`) | `PASS` (local `89/89` on `R6`; CI running on Draft `PR #12` & `5/5` on `main` `2915bb49`) |
| **Frontend Unit Suite** | `cd app/web && npm test` (`tests/reliability.test.ts` — `8` tests) | Client reliability helpers (idempotency keys, validations, staff mutation guards, WA readiness, payment transitions) | `PASS` (local + CI) |
| **CycloneDX 1.5 SBOM & Completeness Gate** | `node scripts/validate-sbom.mjs && node scripts/verify-release-completeness.mjs` | Ajv schema validation vs `bom-1.5.schema.json` (`300` master components incl. `102` live Alpine APKs), container `@sha256:` digest match, `14` migrations (`002..015`), internal link resolution across `22` Markdown docs, secret/CRLF checks | `PASS` (local; wired into CI) |
| **PG 17 Integration Suites** | `cd app && npm run test:integration` (`16` suites incl. `cr01..cr05`, `cr07_r2..cr07_r5`, `security`, `automation`, `phase03_*`) | Transactional orders, stock `FOR UPDATE`, Outbox, scheduler lease recovery, Recovery Quarantine, WhatsApp verification (`R3`), payment atomic guards (`R4`), DB privilege separation (`R5`) | `PASS` on `main` `2915bb49` ([`50128996923`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50128996923)) |
| **Failure Injection Suite (`FI-01..FI-10`)** | `bash tests/run-failure-injection.sh` | Real PG 17 + `restore.sh` crashes (`SIGTERM`/`SIGKILL`/`PG restart`/`sentinel`/`FI-09` privilege checks) | `PASS` on `main` `2915bb49` |
| **Interactive Browser E2E (Raw CDP — not Playwright)** | `tests/browser/*.mjs` (`verify-force-password-change.mjs`, `verify-ui-regression.mjs`, `verify-cr02-interactive.mjs`, `verify-cr04-interactive.mjs`, `verify-cr07-r4-interactive.mjs`) | Raw Chrome DevTools Protocol (`--remote-debugging-port` + WebSocket `Runtime.evaluate`) AR/EN RTL/LTR, Dark/Light, forced password rotation, live DB audit events (`R2`/`R4` interactive flows) | `PASS` on `main` `2915bb49` (`--no-sandbox` inside CI Linux runner only) |
| **Windows CRLF Packaging & Linux Clean Acceptance** | `.github/workflows/ci.yml` | Windows CRLF checkout -> LF release tarball -> clean Ubuntu extraction, `bootstrap-prod.sh`, migrations `002..015`, `/healthz`, `ops/health`, live Alpine APK extraction | `PASS` on `main` `2915bb49`; extended with APK/completeness in `PR #12` |
| **CR-05 & CR-07.R1 Qualification Suites** | `verify-cr05-qualification.sh`, `verify-cr07-r1-adversarial.sh` | Dual-tenant isolation, real `cron`, prior upgrade from `ed6de2f2`, real `SIGKILL` backup cleanup, disk exhaustion, envelope tamper/wrong-store/stale rejection, offsite export selection | `PASS` on `main` `2915bb49` |
| **Live Channel Acceptance** | `scripts/verify-telegram-live.mjs`, `scripts/verify-whatsapp-live.mjs` | Real device / live token verification | `BLOCKED` (`exit 2` until live creds provided) |

## Verified CI Run Links (`main` & Remediations)

- **CR-06 Post-Merge `main` (Codex Baseline)**: [`49293961232`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49293961232) (`5/5` green — `9fdb90f1b21e4e043dfae2ece98bf48b870e0096`)
- **CR-07.R1 Post-Merge `main` (`PR #7`)**: [`49345505394`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49345505394) (`5/5` green — `c997b0bac6622de7355ba13a4e060929edeb981e`)
- **CR-07.R2 Post-Merge `main` (`PR #8`)**: [`49590699654`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49590699654) (`5/5` green — `098c7ccdc7a115c0d15931bed08946eee3e876c5`)
- **CR-07.R3 Post-Merge `main` (`PR #9`)**: [`49617561770`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49617561770) (`5/5` green — `3103bf652b46015a2a79c0f405a5a4526806230d`)
- **CR-07.R4 Post-Merge `main` (`PR #10`)**: [`49648709230`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49648709230) (`5/5` green — `34b6d21bec31f029f82eef5be13126108744a1f1`)
- **CR-07.R5 Post-Merge `main` (`PR #11`)**: [`50128996923`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50128996923) (`5/5` green — `2915bb49b546c4a694737af7a48f92abae6a5b5d`)
