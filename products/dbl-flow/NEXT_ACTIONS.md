# Next Actions — DBL Flow

Ordered sequence from current `CR-06` completion toward commercial `v1.0.0`:

1. **CR-06 Completed & Merged (`2026-12-14`)**:
   - `DBL-Flow` [PR #6](https://github.com/elias-mujally/DBL-Flow/pull/6) merged into `main` at [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096) (`5/5` CI green on post-merge run [`49293961232`](https://github.com/elias-mujally/DBL-Flow/actions/runs/49293961232)).
   - `dbl-products-memory` [PR #43](https://github.com/elias-mujally/dbl-products-memory/pull/43) updated and merged into `main`.
2. **Independent Engineering Audit (`CR-07` by Codex)**:
   - Audit `elias-mujally/DBL-Flow` at approved baseline commit [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096) starting from [`DBL-Flow/docs/audit/cr07-codex-audit-evidence-package.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/audit/cr07-codex-audit-evidence-package.md); address any reported findings cleanly on a new branch.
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
