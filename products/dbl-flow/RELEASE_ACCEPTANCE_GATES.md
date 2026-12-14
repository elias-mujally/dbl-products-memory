# Release Acceptance Gates — DBL Flow (`v1.0.0` Pre-Launch Checklist)

Mirrors [`DBL-Flow/docs/release/commercial-release-readiness-register.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/release/commercial-release-readiness-register.md) at CR-06 evaluation (`2026-12-14`).

| # | Gate | Status | Evidence / Missing Requirement |
| :---: | :--- | :---: | :--- |
| 1 | Live Telegram Acceptance | `BLOCKED` | `scripts/verify-telegram-live.mjs` exits `2` (`BLOCKED`) in CI; real `@BotFather` token + phone run pending. |
| 2 | Live WhatsApp Acceptance | `BLOCKED` | `scripts/verify-whatsapp-live.mjs` exits `2` (`BLOCKED`) in CI; `WHATSAPP_ENABLED=false` until real Meta Test/Business Number verified. |
| 3 | Real AI Provider Acceptance | `BLOCKED` | Live paid `GEMINI_API_KEY` / `OPENAI_API_KEY` API smoke check pending; client hardening tested via HTTP mocks. |
| 4 | Yemen WhatsApp Onboarding (`+967`) | `UNVERIFIED` | Yemeni Arabic Commercial Register Business Verification & Business App Coexistence approval unverified in live market. |
| 5 | Billing Eligibility | `UNVERIFIED` | Yemeni card acceptance on Meta Cloud API USD billing & Google Cloud/OpenAI billing unverified; product pricing unapproved. |
| 6 | Offsite Backup Qualification | `UNVERIFIED` | Local AES-256 + keyed HMAC + real cron + DR verified; external S3/SSH offsite replication + offsite restore drill pending. |
| 7 | Independent Engineering Audit (`CR-07`) | `NOT STARTED` | Codex CR-07 audit has not yet run (prep package submitted in CR-06). |
| 8 | Pilot Store Acceptance | `NOT STARTED` | First live merchant pilot onboarding & sign-off pending. |
| 9 | Licensing Approval | `NOT STARTED` | Third-party CycloneDX SBOM & risk inventory complete (zero copyleft/restricted app runtime deps; n8n excluded); Founder/legal EULA & DPA approval pending. |
| 10 | Customer Documentation | `PASS` | Bilingual Store Owner & Admin guides (`AR`/`EN`) + Onboarding Checklist merged into `DBL-Flow/main` at [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096). |
| 11 | Founder Release Approval | `NOT STARTED` | Requires closure of gates 1–10 and Founder approval to tag `v1.0.0`. |
