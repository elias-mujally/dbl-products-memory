# AI Handoff & Project Continuity — DBL Flow

Use this file to resume work on **DBL Flow** accurately without depending on prior chat sessions.

---

## Mandatory Operating Rules (`DBL-Flow/AGENTS.md`)

1. **Zero Secrets in Git or Memory**: Never store `.env`, passwords, API keys, `TELEGRAM_BOT_TOKEN`, `WHATSAPP_*` tokens/app secrets, or customer PII in repositories or memory docs.
2. **Pinned Container Versions Only**: Never use `:latest` (`postgres:17.12-alpine`, `caddy:2.9.1-alpine`, `node:24.19.0-alpine`).
3. **Host & Project Isolation**: Never touch containers, networks, or volumes belonging to other DBL projects; keep PostgreSQL host-unexposed (`expose` only).
4. **Synthetic Data Only**: Always use synthetic identifiers (`CUST-SYNTH-*`, `ORD-SYNTH-*`, dummy local emails) in tests.
5. **No `n8n` in Default Commercial Stack**: DBL Flow Sales is **Native by Default (`AUTOMATION_MODE=native`)**. Commercial bundles omit `n8n` entirely (`n8nIncluded: false`).
6. **Evidence-Based Claims Only**: Distinguish clearly between **PASS / VERIFIED (CI or Live)**, **SIMULATED**, **UNVERIFIED**, and **BLOCKED**. Never report mocked Telegram/WhatsApp/AI CI passes as live acceptance.
7. **Always Verify Live GitHub State Before Acting**: Check `git status`, `main` HEAD, open PRs, and CI runs in `elias-mujally/DBL-Flow` rather than relying solely on historical notes.

---

## Engineering Baseline Snapshot

- **Primary Codebase**: `https://github.com/elias-mujally/DBL-Flow`
- **Last Verified `main` Merge**: PR #5 (`CR-05` Production Deployment Qualification + Closure Hardening) merged `2026-12-14T04:07:45Z` at [`bb68f5d6dc3945015fc50eab18931b9a0c708469`](https://github.com/elias-mujally/DBL-Flow/commit/bb68f5d6dc3945015fc50eab18931b9a0c708469).
- **Database Migrations Current Range**: `002_dbl_flow_sales_mvp.sql` through `011_cr04_whatsapp_channel.sql`.
- **In-Progress CR-06 Deliverable**: Branch `feature/cr-06-documentation-licensing-memory` (DBL Flow docs, SBOM/notices, provider compliance, bilingual customer guides, CR-06.6 register, CR-07 Codex prep bundle) + this Draft PR in `dbl-products-memory`. Neither CR-06 PR may be merged without Founder approval.
- **Next Scheduled Milestone**: Founder review of CR-06 → Independent Engineering Audit **`CR-07`** by **Codex** (`DBL-Flow/docs/audit/cr07-codex-audit-evidence-package.md`).

---

## Core Operational Principles Already Built Into Code

- **WhatsApp Remains Disabled by Default (`WHATSAPP_ENABLED=false`)** and live acceptance runners (`scripts/verify-whatsapp-live.mjs`, `scripts/verify-telegram-live.mjs`) fail closed with exit code `2` (`BLOCKED`) when real channel credentials are absent.
- **Restore Safety Is Fail-Closed (`RESTORE_INCOMPLETE_FAIL_CLOSED`)**: `public.dbl_flow_restore_sentinel` sits outside schema `dbl_flow_sales`, forcing `sales-app` shutdown if restore was interrupted and activating `Recovery Quarantine` (`recovery_mode = TRUE`) on every completed restore.
- **Encrypted Backups Require Keyed HMAC-SHA256**: `scripts/backup.sh` creates `.dump.enc` + `.dump.enc.hmac` + `.sha256` and rejects key files placed inside `BACKUP_DIR`; `verify-backup.sh` validates HMAC before decryption.
- **Upgrade Rollback Guard**: `scripts/upgrade.sh` requires explicit `--confirm-rollback` alongside `--auto-rollback` (or interactive confirmation) before overwriting post-upgrade writes with the pre-upgrade snapshot.
