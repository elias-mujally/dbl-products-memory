# Deployment Qualification Evidence — DBL Flow (`CR-05` & `CR-07.R1..R6`)

Latest verified `main` merge: [`c13059d55dfb78868321f57872baaca4049e81f9`](https://github.com/elias-mujally/DBL-Flow/commit/c13059d55dfb78868321f57872baaca4049e81f9) ([`50805595378`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50805595378) `5/5` green), pending independent `CR-07.V` verification.

## Verified Operational & DR Capabilities

1. **Idempotent Clean Installation (`CR-05.1` + `CR-07.R5` Privilege Separation)**:
   - Tested on Linux Compose (`scripts/bootstrap-prod.sh`): generates `0600` `.env.production`, provisions isolated PostgreSQL roles (`dbl_flow_sales_app` runtime-only without `POSTGRES_USER` or migration credentials, short-lived `dbl_flow_migrator` in `db-migrate` `ops` profile, read-only `dbl_flow_backup`), applies all `14` migrations (`002..015`), seeds `0` demo rows, enforces first-login password rotation (`403 PASSWORD_CHANGE_REQUIRED`), and protects runtime recovery & audit integrity at SQL trigger/grant level.
2. **Dual-Tenant Same-Host Isolation (`CR-05.2`)**:
   - `verify-cr05-qualification.sh` deployed concurrent isolated stacks (`cr05a-*` and `cr05b-*`) on ephemeral ports with distinct secrets, bootstrap credentials, separate bridge networks, and zero cross-tenant leakage.
3. **Fail-Closed Authenticated Backup Envelopes (`CR-07.R1`, `PR #7`)**:
   - Upgraded from CR-05 CBC to `AES-256-GCM` + `HKDF-SHA256` key separation + canonical metadata-bound `HMAC-SHA256` envelopes (`scripts/backup-envelope.mjs`), mandatory >= 256-bit key validation before extraction, private `0700` temporary staging, real `SIGKILL` & bounded-volume disk-exhaustion orphan cleanup (`verify-cr07-r1-adversarial.sh`), metadata/store/snapshot/key/stale tamper rejection, and completed-only offsite export selection (`scripts/backup-export.mjs`). *(Real remote S3/SSH transfer remains `UNVERIFIED`.)*
   - **Important Caveats**: `Target RPO` equals cron schedule interval (no continuous WAL archiving); measured CI `rtoMs` on a small synthetic DB (`~9.3 s` in initial CR-05 drill) does **not** scale linearly on large production DBs.
4. **Real Prior-Release Package Upgrade (`CR-02` → Head) & Confirmed Rollback Gate (`CR-05.4` + `R5` Guard)**:
   - Verified `scripts/upgrade.sh` cleanly applies migrations over prior releases (`012..015` verified across R2–R5 runs), rejects unsafe rollback without `--confirm-rollback` (`ROLLBACK_REFUSED`), and fails closed against legacy single-privilege Compose configurations.
5. **Stage-Isolated Concurrency Benchmark (`CR-07.R2`, `PR #8`)**:
   - `tests/perf/benchmark-cr05.mjs` isolates queue wait, AI latency, and end-to-end fulfillment timing across concurrent conversations (`012` conversation leases & fencing tokens) without weakening production rate limiters. Dedicated `2 GB` / `4 GB` capped VPS tests remain `UNVERIFIED`.
6. **Verified Container Traceability & Package Completeness (`CR-07.R6`, `PR #12` Merged `c13059d5`)**:
   - `docker-compose.prod.yml` & `app/Dockerfile` pin immutable OCI `@sha256:` index digests for `postgres:17.12-alpine`, `caddy:2.9.1-alpine`, and `node:24.19.0-alpine`; `linux/amd64` OS APK extraction (`102` packages) and Compose acceptance verified (`linux/arm64` `UNVERIFIED_NOT_EXTRACTED`); `v0.2.0-rc1` tarball (`149` files, LF-only) reproduced bit-for-bit (`98a40b89f3ccfab1e0eef9821793b6a17f7ba9348d478ba3cad22351e4be56bb`).
