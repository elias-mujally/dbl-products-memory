# Deployment Qualification Evidence — DBL Flow (`CR-05` & Closure Hardening)

Verified against merged commit [`bb68f5d6dc3945015fc50eab18931b9a0c708469`](https://github.com/elias-mujally/DBL-Flow/commit/bb68f5d6dc3945015fc50eab18931b9a0c708469) in CI runs [`49209335857`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49209335857) (PR #5 `9b87e36cefb4cfd27a9d2c06a22a8fa0141cd198`) and [`49210070517`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49210070517) (Post-merge `main`).

## Verified Operational & DR Capabilities

1. **Idempotent Clean Installation (`CR-05.1`)**:
   - Tested on Linux Compose (`scripts/bootstrap-prod.sh`): generates `0600` `.env.production`, least-privilege `dbl_flow_sales_app` role, migrations `002..011`, `0` demo rows, forced first-login password rotation (`403 PASSWORD_CHANGE_REQUIRED`), and preserves owner password hashes cleanly on repeat execution.
2. **Dual-Tenant Same-Host Isolation (`CR-05.2`)**:
   - `verify-cr05-qualification.sh` deployed two concurrent isolated stacks (`cr05a-*` and `cr05b-*`) on ephemeral ports; asserted distinct session/web/PG secrets, distinct bootstrap credentials, separate bridge networks (`getent hosts` cross-DNS failed), and zero DB row leakage (`CR05_DUAL_TENANT_ISOLATION_PASSED`).
3. **Encrypted HMAC-Authenticated Backups, Tamper Rejection & DR (`CR-05.3`)**:
   - Confirmed `backup.sh` rejects key files co-located inside `BACKUP_DIR`, creates AES-256-CBC PBKDF2 ciphertext + keyed `HMAC-SHA256` (`.dump.enc.hmac`) + `.sha256` + `.meta.json`, and enforces retention pruning.
   - Negative tamper drill (modified `.dump.enc` byte + attacker-recomputed `.sha256`) rejected fail-closed by `verify-backup.sh` before decryption (`CR05_ENCRYPTED_BACKUP_HMAC_TAMPER_REJECTED`).
   - Dropped schema `dbl_flow_sales CASCADE` recovery drill measured **`rtoMs = 9265` ms**, preserved inventory (`stockAfter=18`), armed `recoveryMode=true`, and quarantined pre-crash pending Outbox deliveries (`ambiguous|true`).
   - **Important Caveats**: `Target RPO` equals cron schedule interval (no WAL archiving); measured CI `rtoMs` on a tiny DB does **not** scale linearly on large customer DBs.
4. **Real Prior-Release Package Upgrade (`CR-02` → `CR-05 RC`) & Confirmed Rollback Gate (`CR-05.4`)**:
   - Packaged actual `CR-02` merge baseline (`ed6de2f2149d33c113603a10f4b3582bb80a9f86`, migrations `002..010`), bootstrapped Tenant C, seeded orders/stock/settings, overlaid `CR-05 RC` tarball preserving `.env.production`, ran `scripts/upgrade.sh` → `011_cr04_whatsapp_channel` applied cleanly with intact business records (`CR05_REAL_PRIOR_UPGRADE_AND_ROLLBACK_GATE_PASSED`).
   - Verified `upgrade.sh --auto-rollback` without `--confirm-rollback` refuses silent snapshot overwrite (`ROLLBACK_REFUSED`), while `--auto-rollback --confirm-rollback` restores with Recovery Quarantine active.
5. **Real OS `cron` Scheduling & Critical Failure Webhook Alerting (`CR-05.5`)**:
   - `install-backup-cron.sh` tested idempotently under real Linux `cron` daemon (`CR05_REAL_CRON_EXECUTION_VERIFIED`), cleanly removed afterward (`--remove`).
   - `ops-health.sh` tested against `recovery_mode_active`, corrupted dump (`backup_checksum_invalid`), and empty dir (`backup_missing`), firing JSON webhook alerts (`CR05_BACKUP_FAILURE_ALERT_VERIFIED`).
6. **Measured CI Performance Benchmark Baseline (`CR-05.6`, `tests/perf/benchmark-cr05.mjs`)**:
   - Hardware: GitHub-hosted `ubuntu-latest` (`AMD EPYC 9V45` 2 vCPUs, `7932 MB` RAM, PG `17.12`, Node `v24.22.3`).
   - **Stage 1 (`small_store_10x10`)**: 10 concurrent chats, 100 requests, `0` errors, `60.91 req/s`, API `p95 = 191.06 ms`, Inbound `p95 = 613.89 ms`, Outbox `p95 = 365.47 ms`, peak RSS `197 MB`.
   - **Stage 2 (`medium_store_30x10`)**: 30 concurrent chats, 300 requests, `0` errors, `81.55 req/s`, API `p95 = 390.57 ms`, Inbound `p95 = 1508.79 ms`, Outbox `p95 = 891.20 ms`, peak RSS `265 MB`.
   - Note: Resource-capped `2 GB` / `4 GB` VPS sizing (`docker-compose.prod.yml` container limits; container RSS sampled at `35 MiB` PG + `27 MiB` App + `12 MiB` Caddy idle) remains an **estimate** pending direct capped-VM load tests.
