# Security & Risk Register — DBL Flow

## Implemented Security Controls (Pending Independent `CR-07.V` Verification for R1–R6)

- **Database Privilege Separation (`009` + `CR-07.R5` / `015`)**: App runtime (`dbl_flow_sales_app`) runs with least-privilege DML only, zero `POSTGRES_USER` / `dbl_flow_migrator` / `dbl_flow_backup` credentials injected into `sales-app`, cannot mutate `audit_events` (`prevent_audit_mutation()`), cannot bypass active `Recovery Quarantine` via column-restricted `runtime_recovery_state` updates, and cannot write to `public.dbl_flow_restore_sentinel` or `whatsapp_verification_consumed_challenges`. Default function `EXECUTE` for `dbl_flow_migrator` is revoked from `PUBLIC`. Schema changes execute exclusively inside short-lived `db-migrate` (`profiles: ["ops"]`).
- **Network Isolation**: `postgres` (`5432`) and `sales-app` (`3000`) use `expose` only on isolated tenant bridge networks (`dbl_flow_prod_net`); only `caddy` binds `80`/`443` with TLS + HSTS. Base images are pinned by immutable `@sha256:` OCI index digests in `docker-compose.prod.yml` and `app/Dockerfile`.
- **Session, Password & RBAC Hygiene**: `scrypt` per-user random salt, SHA-256 hashed opaque session cookies (`HttpOnly`, `SameSite=Lax`, `Secure`), CSRF protection (`x-csrf-token`), forced first-login password change (`403 PASSWORD_CHANGE_REQUIRED`), deactivated user session rejection, last-active-owner guard, and backend RBAC (`owner`/`manager`/`agent`).
- **Payment & Financial Integrity (`CR-07.R4` / `014`)**: Centralized payment transition matrix, row-locked `SELECT ... FOR UPDATE` state mutations, owner-only audited corrections with mandatory reasons, and honest separation of booked vs collected vs refunded totals.
- **Conversation Coordination & Channel Guardrails (`CR-07.R2` / `012` + `CR-07.R3` / `013`)**: Durable conversation leases/fencing tokens, monotonic inbound sequencing, draft-bound confirmation guards, `X-Hub-Signature-256` constant-time checks, backend 24h WhatsApp window re-checks, and explicit target + challenge verification (`WHATSAPP_ENABLED=false` default).
- **Backup Confidentiality & Tamper Auth (`CR-07.R1`)**: Fail-closed pre-dump key validation (>= 256-bit in prod), private `0700` staging, `AES-256-GCM` + `HKDF-SHA256` key separation + canonical metadata-bound `HMAC-SHA256` envelopes (`scripts/backup-envelope.mjs`), rejecting keys inside `BACKUP_DIR` and cleaning orphaned temporary files on `SIGTERM`/`SIGKILL` restarts.

---

## Active Commercial, Legal & Technical Risk Register

| ID | Risk | Severity | Status / Control |
| :---: | :--- | :---: | :--- |
| **RSK-01** | **Unapproved DBL EULA / Customer DPA (`LIC-05 — PENDING_FOUNDER_LEGAL_SIGNOFF`)** | High | Blocking Gate #9 prior to commercial contracts/`v1.0.0` release. Technical CycloneDX 1.5 SBOMs & notices do not substitute for legal review. |
| **RSK-02** | **Yemen (`+967`) Meta Verification & Card Billing (`UNVERIFIED`)** | High | Mitigated technically via `WhatsAppProvider` abstraction; Meta rate cards, Yemeni card billing & Coexistence `+967` require live pilot validation. |
| **RSK-03** | **Free-Tier AI Misconfiguration by Operators (`LIC-06`)** | High | Free consumer AI tiers violate Meta data-use terms; prohibited in Admin Guide, Onboarding Checklist & External Provider Compliance doc. |
| **RSK-04** | **No Built-In Continuous WAL Archiving (`RPO = Cron Interval`)** | Medium | Documented in Admin/Runbook guides; transactions after latest cron snapshot are lost on total disk failure. |
| **RSK-05** | **Unbenchmarked Capped `2 GB`/`4 GB` VPS Limits** | Medium | Compose limits remain estimates until load tested directly on constrained 2 GB / 4 GB VMs. |
| **RSK-06** | **Offsite Backup Transport Unverified on Target Infra** | High | `backup-export.mjs` selects completed bundles locally, but live remote S3/SSH transfer + off-host restore must pass during store onboarding (Gate #6). |
| **RSK-07** | **External Font CDN (`fonts.googleapis.com`)** | Low | Exposes dashboard browser IPs to Google Font CDN unless self-hosted later; graceful OS font fallback exists offline. |
| **RSK-08** | **Alpine Container OS Copyleft Packages** | Medium | Pulled third-party containers contain upstream Alpine GPL/LGPL utilities (`container-apk-baseline.json`). Pre-built binary/tar appliance redistribution would trigger source-offer obligations (`LIC-03`). |
