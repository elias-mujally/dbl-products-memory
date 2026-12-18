# AI Handoff & Project Continuity — DBL Flow

Use this file to resume work on **DBL Flow** accurately without depending on prior chat sessions.

---

## Mandatory Operating Rules (`DBL-Flow/AGENTS.md`)

1. **Zero Secrets in Git or Memory**: Never store `.env`, passwords, API keys, `TELEGRAM_BOT_TOKEN`, `WHATSAPP_*` tokens/app secrets, or customer PII in repositories or memory docs.
2. **Pinned Container Digests & Versions Only**: Never use `:latest` (`postgres:17.12-alpine`, `caddy:2.9.1-alpine`, `node:24.19.0-alpine`, pinned by immutable `@sha256:` index digests in `docker-compose.prod.yml` and `app/Dockerfile`).
3. **Host & Project Isolation**: Never touch containers, networks, or volumes belonging to other DBL projects; keep PostgreSQL host-unexposed (`expose` only).
4. **Synthetic Data Only**: Always use synthetic identifiers (`CUST-SYNTH-*`, `ORD-SYNTH-*`, dummy local emails) in tests.
5. **No `n8n` in Default Commercial Stack**: DBL Flow Sales is **Native by Default (`AUTOMATION_MODE=native`)**. Commercial bundles omit `n8n` entirely (`n8nIncluded: false`).
6. **Evidence-Based Claims & Independent Verification Boundary**:
   - Distinguish clearly between **PASS / VERIFIED (CI or Live)**, **REMEDIATED — PENDING INDEPENDENT VERIFICATION**, **SIMULATED**, **UNVERIFIED**, and **BLOCKED**.
   - Never report mocked Telegram/WhatsApp/AI CI passes as live acceptance.
   - Never mark any `CR07-01`..`CR07-10` audit finding closed prior to independent **`CR-07.V`** verification.
7. **Always Verify Live GitHub State Before Acting**: Check `git status`, `main` HEAD, open PRs, and CI runs in `elias-mujally/DBL-Flow` rather than relying solely on historical notes.

---

## Engineering Baseline Snapshot

- **Primary Codebase**: `https://github.com/elias-mujally/DBL-Flow`
- **Original Audited `CR-07` Codex Baseline (`PR #6`)**: [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096) (`5/5` CI [`49293961232`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49293961232))
- **Latest Verified `main` Merge (`PR #11` / `CR-07.R5`)**: [`2915bb49b546c4a694737af7a48f92abae6a5b5d`](https://github.com/elias-mujally/DBL-Flow/commit/2915bb49b546c4a694737af7a48f92abae6a5b5d) (`5/5` CI [`50128996923`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50128996923))
- **Active `CR-07.R6` Draft PR**: [`PR #12`](https://github.com/elias-mujally/DBL-Flow/pull/12) (`fix/cr-07-r6-release-evidence-licensing` — unmerged pending review/closure)
- **Database Migrations Current Range**: `14` active files (`002_dbl_flow_sales_mvp.sql` through `015_cr07_r5_privilege_separation.sql`; `001` does not exist in history).
- **Next Scheduled Milestone**: Complete `CR-07.R6` CI & review, then run Independent Engineering Re-Verification **`CR-07.V`** across all 10 findings (`CR07-01..CR07-10`) using [`DBL-Flow/docs/audit/cr07-v-independent-audit-handoff.md`](https://github.com/elias-mujally/DBL-Flow/blob/fix/cr-07-r6-release-evidence-licensing/docs/audit/cr07-v-independent-audit-handoff.md).

---

## Core Operational Principles Already Built Into Code

- **WhatsApp Remains Disabled by Default (`WHATSAPP_ENABLED=false`)** and live acceptance runners (`scripts/verify-whatsapp-live.mjs`, `scripts/verify-telegram-live.mjs`) enforce explicit target/challenge identity correlation (`013`) and fail closed with exit `2` (`BLOCKED`) when real channel credentials are absent.
- **Restore Safety Is Fail-Closed (`RESTORE_INCOMPLETE_FAIL_CLOSED`)**: `public.dbl_flow_restore_sentinel` sits outside schema `dbl_flow_sales`, forcing `sales-app` shutdown if restore was interrupted and activating `Recovery Quarantine` (`recovery_mode = TRUE`) on every completed restore.
- **Authenticated Backup Envelope v2 (`CR-07.R1`)**: `scripts/backup.sh` validates keys fail-closed prior to dump, stages privately (`0700`), and encrypts via `scripts/backup-envelope.mjs` using `AES-256-GCM`, `HKDF-SHA256` key separation, and canonical metadata-bound `HMAC-SHA256` authentication.
- **Runtime Database Least Privilege (`CR-07.R5`, `015`)**: Long-lived `sales-app` runs as `dbl_flow_sales_app` without `POSTGRES_USER`, `dbl_flow_migrator`, or `dbl_flow_backup` credentials; schema changes run exclusively inside short-lived `db-migrate` (`profiles: ["ops"]`).
- **Payment State Integrity (`CR-07.R4`, `014`)**: Centralized transition matrix, atomic `FOR UPDATE` locking, and audited owner-only corrections (`audit_events` append-only).
