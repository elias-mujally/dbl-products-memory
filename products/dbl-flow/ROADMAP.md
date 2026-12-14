# Roadmap — DBL Flow

Immediate pre-launch milestones are governed by [`COMMERCIAL_RELEASE_PLAN.md`](COMMERCIAL_RELEASE_PLAN.md) and [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md).

## Near-Term (Required Before `v1.0.0`)
1. **COMPLETED (`CR-06`)**: Documentation, SBOM, compliance, customer guides, and product memory merged at [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096).
2. Complete independent **CR-07** Codex audit (`DBL-Flow/docs/audit/cr07-codex-audit-evidence-package.md`) targeting approved baseline `9fdb90f1b21e4e043dfae2ece98bf48b870e0096`.
3. Qualify live external channels (`Telegram`, `Meta WhatsApp Cloud API`), real paid AI tier (`Gemini` / `OpenAI`), Yemen `+967` onboarding & billing, offsite encrypted backup replication, and commercial licensing/EULA.
4. Complete first Pilot Store deployment & sign-off.

## Deferred Post-`v1.0.0` Candidates (Strictly Out of Current Scope)
- Additional WhatsApp BSP adapters behind `WhatsAppProvider` (e.g., Kapso / 360dialog / Twilio) only if Yemen merchant billing/Coexistence evidence warrants a BSP alongside Meta Direct.
- Self-hosted WOFF2 typography inside `app/web` for strictly air-gapped environments.
- Optional PostgreSQL continuous WAL archiving (for sub-hour RPO tiers) and resource-capped (`2 GB`/`4 GB`) dedicated VPS load benchmarks.
- No generic multi-tenant SaaS pivot or broad CRM/ERP scope expansion without separate Founder product charter.
