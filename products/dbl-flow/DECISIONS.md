# Architecture Decisions — DBL Flow

All major architecture and security decisions recorded cleanly across `CR-00`–`CR-06`:

## ADR-01: Single-Tenant Isolated VPS Deployment Model
- **Decision**: Deploy each merchant store as an isolated Docker Compose stack (`postgres:17.12-alpine`, `sales-app` Node.js 24, `caddy:2.9.1-alpine`) with dedicated volumes, `.env.production`, Docker network, and host ports (`TENANT_PREFIX`).
- **Rationale**: Simplifies merchant data ownership, regulatory isolation, deterministic backups/restores, and predictable `2 GB`–`4 GB` VPS sizing estimates compared to multi-tenant SaaS sharding.

## ADR-02: Native Automation (`AUTOMATION_MODE=native`) & Complete n8n Exclusion from Commercial Bundles
- **Decision**: Decouple runtime automation from `n8n` (`Phase 03.2+`). Scheduler, inbound queue, outbox dispatch, and lead follow-ups run directly inside Node.js + PostgreSQL (`FOR UPDATE SKIP LOCKED`). `package-release.sh` excludes `n8n` entirely (`n8nIncluded: false`).
- **Rationale**: Eliminates n8n `Sustainable Use License` commercial redistribution restrictions, cuts idle RAM overhead, removes an unauthenticated/multi-hop failure boundary, and allows deterministic TypeScript unit/integration/failure-injection testing.

## ADR-03: Out-of-Schema Restore Sentinel & Mandatory Recovery Quarantine
- **Decision**: Track restore state in `public.dbl_flow_restore_sentinel` (outside schema `dbl_flow_sales`) guarded by a PostgreSQL advisory lock and `dbl_flow_sales_app` read-only (`SELECT`) grant. Completed restores always enter `Recovery Mode` (`recovery_mode = TRUE`), quarantine pending queues, and require manual operator reconciliation + `owner` exit.
- **Rationale**: Prevents `DROP SCHEMA CASCADE` or interrupted restores (`SIGTERM`/`SIGKILL`) from leaving a half-restored DB bootable or triggering duplicate external messages/inventory deductions.

## ADR-04: Integer Minor-Unit Money Arithmetic & Pessimistic Order Locking
- **Decision**: Compute prices/totals exclusively in integer minor units (`BigInt` safe math in `app/src/lib/money.ts`), enforce single currency (`YER`, `USD`, `SAR`) per order, create products+inventory atomically in one transaction, and deduct stock under `SELECT ... FOR UPDATE`.
- **Rationale**: Prevents floating-point drift, currency mixing errors, orphan SKU rows, and concurrent overselling.

## ADR-05: Provider-Agnostic `WhatsAppProvider` + Meta Cloud API Reference Implementation (`CR-03` / `CR-04`)
- **Decision**: Define provider-neutral interface (`app/src/services/whatsappProvider.ts`) and implement official Meta WhatsApp Business Cloud API (`metaWhatsAppProvider.ts`) first, while prohibiting unofficial libraries (`Baileys`/`WPPConnect`) and keeping BSPs (Kapso/360dialog/Twilio) cleanly swappable later without altering `salesEngine` or `outboxService`.
- **Rationale**: Preserves Meta ToS compliance (verified AI Policy effective Jan 2026 requiring scoped retail assistants + prohibiting training on chat logs), enforces `X-Hub-Signature-256` constant-time checks, enforces backend 24h customer-service windows at both creation and dispatch time, and avoids vendor lock-in while Yemen card/BSP verification remains `UNVERIFIED`.

## ADR-06: Commercial AI Integration via Direct HTTPS REST (`fetch`) + Paid Tier Mandate
- **Decision**: Integrate OpenAI and Google Gemini (`gemini-3.5-flash-lite` default) via zero-dependency HTTPS `fetch()` (`providerClients.ts`) with strict XML untrusted-input isolation (`promptBuilder.ts`) and catalog grounding checks (`groundingValidator.ts`), mandating paid commercial API accounts only.
- **Rationale**: Zero third-party AI SDK license footprint (`0` SDK npm packages), full AbortSignal cancellation fidelity, and legal separation from free consumer tiers that permit training on customer chats.

## ADR-07: Authenticated `AES-256-GCM` Backup Envelopes & Confirmed Upgrade Rollback Gate (`CR-05` + `CR-07.R1`)
- **Decision**: Require encryption key files (`>= 256-bit` in production) strictly outside `BACKUP_DIR`; validate keys fail-closed prior to dump, stage privately (`0700`), and encrypt via `scripts/backup-envelope.mjs` using `AES-256-GCM` + `HKDF-SHA256` key separation + canonical metadata-bound `HMAC-SHA256` authentication covering format version, store identity, snapshot identity, DB identity, timestamp, product version, migrations, cipher, key ID, and ciphertext digest; require `--confirm-rollback` alongside `--auto-rollback` in `upgrade.sh`.
- **Rationale**: Plaintext dumps left behind on failed encryption (`CR07-01`) or unauthenticated metadata (`CR07-05`) undermine backup confidentiality and cross-store restore provenance; silent rollback without confirmation risks wiping transactions committed after upgrade start.

## ADR-08: Explicit Live-Verification State Separation & Automatic Invalidation (`CR-04` + `CR-07.R3`)
- **Decision**: Track `whatsapp_live_verified`, explicit target identity, expiring inbound webhook challenge, outbox `provider_message_id` delivery evidence, and `whatsapp_live_config_hash` (`011` + `013`) so any change to WhatsApp credentials/WABA/phone invalidates prior live verification; keep `WHATSAPP_ENABLED=false` by default and require genuine live evidence (`scripts/verify-whatsapp-live.mjs`, `verify-telegram-live.mjs`).
- **Rationale**: Prevents simulated CI runs, unrelated customer threads (`CR07-03`), or stale flags from impersonating live telecom readiness.

## ADR-09: Runtime Database Least Privilege Separation (`CR-07.R5` / `015`)
- **Decision**: Separate PostgreSQL identities strictly: long-lived `sales-app` runs as `dbl_flow_sales_app` with zero `POSTGRES_USER`, `dbl_flow_migrator`, or `dbl_flow_backup` credentials injected; schema migrations execute exclusively in short-lived `db-migrate` (`profiles: ["ops"]`). Protect `audit_events`, active `Recovery Quarantine` columns, `public.dbl_flow_restore_sentinel`, and `whatsapp_verification_consumed_challenges` via database triggers/grants and revoke default function `EXECUTE` for `dbl_flow_migrator` from `PUBLIC`.
- **Rationale**: Eliminates standing exposure of schema-owner/admin credentials inside the network-facing API runtime (`CR07-06`).

## ADR-10: Schema-Validated CycloneDX 1.5 SBOMs & Immutable Container Digests (`CR-07.R6`)
- **Decision**: Generate modular & unified CycloneDX 1.5 SBOMs using `@cyclonedx/cyclonedx-npm` + verified container metadata + Linux CI Alpine APK extraction, validated with `Ajv` against official CycloneDX 1.5 JSON schemas (`bom-1.5.schema.json`), and pin all container images in `docker-compose.prod.yml` and `app/Dockerfile` to immutable `@sha256:` OCI index digests.
- **Rationale**: Eliminates custom invalid SBOM schemas (`CR07-07`), mutable image tag drift, and stale qualification claims (`CR07-09`).
