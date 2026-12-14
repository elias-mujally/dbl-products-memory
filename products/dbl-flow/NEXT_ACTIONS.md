# Next Actions — DBL Flow

Ordered sequence from current `CR-06` completion toward commercial `v1.0.0`:

1. **Founder Review & Merge Approval (`CR-06`)**:
   - Review `DBL-Flow` Draft PR (`feature/cr-06-documentation-licensing-memory`) and `dbl-products-memory` Draft PR (`feat/cr-06-dbl-flow-product-memory`).
   - Merge only after CI passes cleanly and Founder approves documentation + memory updates.
2. **Independent Engineering Audit (`CR-07` by Codex)**:
   - Hand off [`DBL-Flow/docs/audit/cr07-codex-audit-evidence-package.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/audit/cr07-codex-audit-evidence-package.md) to Codex for independent source/security/DR audit; address any reported findings cleanly on a new branch.
3. **External Live & Market Qualifications (Founder / Operator / Pilot Merchant)**:
   - Execute `node scripts/verify-telegram-live.mjs` with a live merchant test bot & phone.
   - Execute `node scripts/verify-whatsapp-live.mjs` with a live Meta Developer Test Number / Merchant WABA (verify Yemen `+967` onboarding & card billing eligibility).
   - Verify live commercial paid-tier Gemini/OpenAI API smoke check (`GEMINI_API_KEY` / `OPENAI_API_KEY`).
   - Run external offsite S3/SSH backup transfer + offsite restore drill on target customer VPS.
4. **Legal Licensing & Pilot Sign-Off**:
   - Obtain legal/Founder sign-off on commercial EULA, customer DPA, and commercial pricing (`LIC-01`).
   - Complete first Pilot Store deployment via `docs/customer/onboarding-checklist.md`.
5. **Commercial Release Authorization**:
   - Only after all 11 gates in `RELEASE_ACCEPTANCE_GATES.md` pass, obtain Founder approval to tag and distribute `v1.0.0`.
