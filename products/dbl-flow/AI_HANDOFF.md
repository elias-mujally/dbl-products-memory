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
- **Last Verified `main` Merge**: PR #6 (`CR-06` Documentation, Licensing, Compliance, Customer Guides & CR-07 Audit Prep) merged into `DBL-Flow/main` at [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096) (`5/5` CI green on post-merge run [`49293961232`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49293961232)).
- **Approved Baseline Commit for Independent Audit (`CR-07`)**: [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096).
- **Database Migrations Current Range**: `002_dbl_flow_sales_mvp.sql` through `011_cr04_whatsapp_channel.sql`.
- **Next Scheduled Milestone**: Independent Engineering Audit **`CR-07`** by **Codex** starting from `9fdb90f1b21e4e043dfae2ece98bf48b870e0096` ([`DBL-Flow/docs/audit/cr07-codex-audit-evidence-package.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/audit/cr07-codex-audit-evidence-package.md)).

---

## Core Operational Principles Already Built Into Code

- **WhatsApp Remains Disabled by Default (`WHATSAPP_ENABLED=false`)** and live acceptance runners (`scripts/verify-whatsapp-live.mjs`, `scripts/verify-telegram-live.mjs`) fail closed with exit code `2` (`BLOCKED`) when real channel credentials are absent.
- **Restore Safety Is Fail-Closed (`RESTORE_INCOMPLETE_FAIL_CLOSED`)**: `public.dbl_flow_restore_sentinel` sits outside schema `dbl_flow_sales`, forcing `sales-app` shutdown if restore was interrupted and activating `Recovery Quarantine` (`recovery_mode = TRUE`) on every completed restore.
- **Encrypted Backups Require Keyed HMAC-SHA256**: `scripts/backup.sh` creates `.dump.enc` + `.dump.enc.hmac` + `.sha256` and rejects key files placed inside `BACKUP_DIR`; `verify-backup.sh` validates HMAC before decryption.
- **Upgrade Rollback Guard**: `scripts/upgrade.sh` requires explicit `--confirm-rollback` alongside `--auto-rollback` (or interactive confirmation) before overwriting post-upgrade writes with the pre-upgrade snapshot.
