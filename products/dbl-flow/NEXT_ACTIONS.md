# Next Actions — DBL Flow

Ordered sequence from current **`CR-07.R6`** (`NO-GO` for commercial launch) toward **`CR-07.V`** and `v1.0.0`:

1. **Complete & Review `CR-07.R6` (`PR #12` Draft + Memory Draft PR)**:
   - Populate `docs/compliance/container-apk-baseline.json` from Linux CI's live Docker extraction artifact and verify `5/5` CI passes on `DBL-Flow` [`PR #12`](https://github.com/elias-mujally/DBL-Flow/pull/12).
   - Review and merge `PR #12` and this `dbl-products-memory` Draft PR only upon Founder approval.
2. **Independent Audit Re-Verification (`CR-07.V` by Codex)**:
   - Audit `elias-mujally/DBL-Flow` using [`DBL-Flow/docs/audit/cr07-v-independent-audit-handoff.md`](https://github.com/elias-mujally/DBL-Flow/blob/fix/cr-07-r6-release-evidence-licensing/docs/audit/cr07-v-independent-audit-handoff.md) to independently verify all 10 findings (`CR07-01..CR07-10`). No finding is closed until `CR-07.V` completes.
3. **External Live & Market Qualifications (Founder / Operator / Pilot Merchant)**:
   - Execute `node scripts/verify-telegram-live.mjs` with a live merchant test bot & phone (`BLOCKED` until executed).
   - Execute `node scripts/verify-whatsapp-live.mjs` with a live Meta Developer Test Number / Merchant WABA (`BLOCKED`; inspect Yemen `+967` USD rate card & card billing inside Meta WhatsApp Manager).
   - Verify live commercial paid-tier Gemini/OpenAI API smoke check (`GEMINI_API_KEY` / `OPENAI_API_KEY`).
   - Run external offsite S3/SSH backup transfer + offsite restore drill and resource-capped `2 GB`/`4 GB` VPS benchmarking.
4. **Legal Licensing & Pilot Sign-Off**:
   - Obtain legal/Founder sign-off on commercial EULA, customer DPA, and commercial pricing (`LIC-05`).
   - Complete first Pilot Store deployment via `docs/customer/onboarding-checklist.md`.
5. **Commercial Release Authorization**:
   - Only after `CR-07.V` and all gates in [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md) pass, obtain Founder approval to tag and distribute `v1.0.0`.
