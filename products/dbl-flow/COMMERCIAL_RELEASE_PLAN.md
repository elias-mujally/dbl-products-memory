# Commercial Release Plan — DBL Flow (`CR-00` → `v1.0.0`)

This plan tracks the remaining sequence from current Release Candidate (`v0.2.0`) to general commercial availability (`v1.0.0`) without unapproved feature expansion.

## Phase Sequence

| Phase | Owner | Goal | Gate to Exit |
| :--- | :--- | :--- | :--- |
| **CR-00 .. CR-05** | Engineering (Antigravity) | Commercial gap closure, Control Center, WhatsApp abstraction + Meta Cloud API, Production & DR qualification | **COMPLETED & MERGED to `main` (`bb68f5d6dc3945015fc50eab18931b9a0c708469`)** |
| **CR-06** | Engineering (Antigravity) | Full docs overhaul, SBOM & licensing audit, external compliance, AR/EN customer guides, product memory, CR-07 evidence package | Draft PRs green in CI & Founder approval to merge CR-06 |
| **CR-07** | **Independent Auditor (Codex)** | Independent review of code, security boundaries, migrations, CI artifacts, packaging, and failure/recovery semantics | Codex CR-07 verdict + remediation of any P0/P1 findings |
| **CR-08 / Pre-Launch Live & Legal Closure** | Founder / Operator / Legal | Execute `verify-telegram-live.mjs`, `verify-whatsapp-live.mjs`, live AI provider check, Yemen (`+967`) Meta verification & billing validation, offsite S3/SSH DR drill, and approve commercial EULA/DPA | All 11 gates in [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md) verified `PASS` |
| **Pilot Store Sign-Off & `v1.0.0` Tag** | Founder + Pilot Merchant | Clean VPS deployment for first pilot retail store, full order/handoff verification, Founder release approval | Tagged `v1.0.0` |

See [`ROADMAP.md`](ROADMAP.md) for product evolution strictly post-`v1.0.0`.
