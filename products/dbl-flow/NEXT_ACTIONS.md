# Next Actions — DBL Flow

Ordered sequence from current **`CR-07.R6`** (`NO-GO` for commercial launch) toward **`CR-07.V`** and `v1.0.0`:

1. **CR-07 Remediation Merged & Frozen (`2026-12-21`)**:
   - `DBL-Flow` [`PR #12`](https://github.com/elias-mujally/DBL-Flow/pull/12) merged into `main` at **`c13059d55dfb78868321f57872baaca4049e81f9`** (`5/5` post-merge CI [`50805595378`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50805595378)).
   - Candidate `v0.2.0-rc1` tarball SHA-256: `98a40b89f3ccfab1e0eef9821793b6a17f7ba9348d478ba3cad22351e4be56bb`; built `linux/amd64` app image ID: `sha256:6e9e9778f615c47942215c7ec4ff4f9ce366dd401b8a23ab8d2c69d101dcf234`.
2. **Independent Audit Re-Verification (`CR-07.V` by Codex)**:
   - Audit `elias-mujally/DBL-Flow` at frozen commit **`c13059d55dfb78868321f57872baaca4049e81f9`** using [`DBL-Flow/docs/audit/cr07-v-independent-audit-handoff.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/audit/cr07-v-independent-audit-handoff.md) to independently verify all 10 findings (`CR07-01..CR07-10`). Original baseline readiness score remains **`68/100`** unchanged until `CR-07.V` concludes.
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
