# Security & Risk Register — DBL Flow

## Implemented Security Controls (Verified in Source & CI)

- **Database Privilege Separation (`009_phase03_5b_1_privilege_hardening.sql`)**: App runtime (`dbl_flow_sales_app`) has DML only on allowed schemas, zero DDL rights, zero write access to `public.dbl_flow_restore_sentinel`, and cannot mutate `audit_events` (`prevent_audit_mutation()` trigger verified in `FI-09` & integration tests).
- **Network Isolation**: `postgres` (`5432`) and `sales-app` (`3000`) use `expose` only on isolated tenant bridge networks (`dbl_flow_prod_net`); only `caddy` binds `80`/`443` with TLS + HSTS. Behind `cloudflared`, `TRUST_PROXY` hop limits validate `X-Forwarded-For`.
- **Session, Password & RBAC Hygiene**: `scrypt` per-user random salt, SHA-256 hashed opaque session cookies (`HttpOnly`, `SameSite=Lax`, `Secure`), CSRF protection (`x-csrf-token`), forced first-login password change (`403 PASSWORD_CHANGE_REQUIRED`), deactivated user session rejection, last-active-owner guard, and backend RBAC (`owner`/`manager`/`agent`).
- **Channel & AI Guardrails**: Constant-time `X-Hub-Signature-256` verification over raw request bytes (`WhatsApp`), `x-telegram-bot-api-secret-token`, XML-escaped untrusted input prompts, deterministic catalog grounding check, and backend 24h WhatsApp customer-service window re-check at Outbox dispatch time.
- **Backup Confidentiality & Tamper Auth**: AES-256-CBC PBKDF2 (`-iter 100000`) + keyed `HMAC-SHA256` verified before decryption (`verify-backup.sh`), rejecting keys stored inside `BACKUP_DIR`.

---

## Active Commercial, Legal & Technical Risk Register

| ID | Risk | Severity | Status / Control |
| :---: | :--- | :---: | :--- |
| **RSK-01** | **Unapproved DBL EULA / Customer DPA (`LIC-01`)** | High | Blocking gate #9 prior to commercial contracts/v1.0.0 release. |
| **RSK-02** | **Yemen (`+967`) Meta Verification & Card Billing (`UNVERIFIED`)** | High | Mitigated technically via `WhatsAppProvider` abstraction so a regional BSP (e.g. Kapso) can be added without core rewrite if needed; requires live market validation before GA. |
| **RSK-03** | **Free-Tier AI Misconfiguration by Operators (`LIC-05`)** | High | Consumer Gemini/AI tiers violate Meta's training-prohibition terms; strictly banned in Admin Guide, Onboarding Checklist & Provider Compliance doc. |
| **RSK-04** | **No Built-In Continuous WAL Archiving (`RPO = Cron Interval`)** | Medium | Explicitly documented in Admin/Runbook guides; transactions after latest cron backup are unrecoverable on total disk loss unless externally reconciled. |
| **RSK-05** | **Unbenchmarked Capped `2 GB`/`4 GB` VPS Limits** | Medium | Current hardware sizing is an estimate derived from Compose `mem_limit` defaults; CI benchmarks ran on `~7.9 GB` RAM GitHub runners. |
| **RSK-06** | **Offsite Backup Transport Unverified on Target Infra** | High | Documented `rclone`/`rsync` pattern + separated key vault; must be executed and restore-tested during store onboarding (Gate #6). |
| **RSK-07** | **External Font CDN (`fonts.googleapis.com`)** | Low | Exposes dashboard browser IPs to Google Font CDN unless self-hosted later; graceful OS font fallback exists offline. |
