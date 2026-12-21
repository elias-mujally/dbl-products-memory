# Release Acceptance Gates — DBL Flow (`v1.0.0` Pre-Launch Checklist)

Mirrors [`DBL-Flow/docs/release/commercial-release-readiness-register.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/release/commercial-release-readiness-register.md) at `CR-07.R6` (`2026-12-18`). Overall Commercial Verdict: **`NO-GO`**.

| # | Gate | Status | Evidence / Missing Requirement |
| :---: | :--- | :---: | :--- |
| 1 | Live Telegram Acceptance | `BLOCKED` | `scripts/verify-telegram-live.mjs` exits `2` (`BLOCKED`) in CI; real `@BotFather` token + phone run pending. |
| 2 | Live WhatsApp Acceptance | `BLOCKED` | `CR-07.R3` (`PR #9`) hardened explicit verification target & webhook correlation; `WHATSAPP_ENABLED=false` default; `scripts/verify-whatsapp-live.mjs` exits `2` (`BLOCKED`) until live Meta Test/Business Number run. |
| 3 | Real AI Provider Acceptance | `BLOCKED` | Live paid `GEMINI_API_KEY` / `OPENAI_API_KEY` API smoke check pending; client hardening tested via HTTP mocks. |
| 4 | Yemen WhatsApp Onboarding (`+967`) | `UNVERIFIED` | Yemeni Arabic Commercial Register Business Verification & Business App Coexistence approval unverified in live market. |
| 5 | Meta Rate Card & Billing Eligibility | `UNVERIFIED` | Meta `2026-12-16` docs confirm uncharged `service` / in-window `utility` replies + `72h` Click-to-WhatsApp free entry; exact Yemen (`+967`) USD rate cards & Yemeni card billing remain `UNVERIFIED`. |
| 6 | Offsite Backup Qualification | `UNVERIFIED` | `CR-07.R1` (`PR #7`) upgraded local backups to `AES-256-GCM + HKDF-SHA256 + metadata HMAC` with `SIGKILL` & offsite-selection tests; external S3/SSH offsite replication + offsite restore drill pending on target infra. |
| 7 | Independent Audit Re-Verification (`CR-07.V`) | `PENDING` | Original Codex audit identified `CR07-01..CR07-10`. Remediations `CR-07.R1..R6` (`PR #7..#12`) await independent `CR-07.V` verification before audit closure. |
| 8 | Pilot Store Acceptance | `NOT STARTED` | First live merchant pilot onboarding & sign-off pending. |
| 9 | Licensing Approval (`LIC-05 — PENDING_FOUNDER_LEGAL_SIGNOFF`) | `BLOCKED` | Official CycloneDX 1.5 SBOMs (`300` components incl. `102` `linux/amd64` Alpine APKs; `linux/arm64` `UNVERIFIED_NOT_EXTRACTED`), `60` copyleft OS entries & `1` virtual `.postgresql-rundeps` unresolved, license texts & notices merged (`PR #12`); Founder/legal EULA & DPA sign-off pending. |
| 10 | Customer & Package Documentation | `REMEDIATED — PENDING CR-07.V` | Bilingual Store Owner & Admin guides (`AR`/`EN`), Onboarding Checklist, SBOMs, notices & Meta pricing corrections included inside release tarballs with verified internal links (`PR #12` merged `c13059d5`). |
| 11 | Founder Release Approval | `NOT STARTED` | Requires closure of gates 1–10 and Founder approval to tag `v1.0.0`. |
