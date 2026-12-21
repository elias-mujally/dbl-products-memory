# Commercial Release Plan — DBL Flow (`CR-00` → `v1.0.0`)

This plan tracks the remaining sequence from current Release Candidate (`v0.2.0`, verdict **`NO-GO`**) to general commercial availability (`v1.0.0`) without unapproved feature expansion.

## Phase Sequence

| Phase | Owner | Goal | Gate to Exit |
| :--- | :--- | :--- | :--- |
| **CR-00 .. CR-06** | Engineering (Antigravity) | Commercial gap closure, Control Center, WhatsApp abstraction + Meta Cloud API, Production & DR qualification, Docs/SBOM/Memory | **MERGED (`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`)** *(CR-07 audit baseline)* |
| **CR-07 (Independent Audit)** | Independent Auditor (Codex) | Independent security, concurrency, verification, financial, privilege & packaging audit | Identified `CR07-01..CR07-10` |
| **CR-07.R1 .. CR-07.R5** | Engineering (Antigravity) | Remediate backup security (`R1`), conversation concurrency & benchmark (`R2`), WhatsApp verification integrity (`R3`), payment integrity (`R4`), DB privilege separation (`R5`) | **MERGED (`PR #7..#11`, `main` `2915bb49b546c4a694737af7a48f92abae6a5b5d`)** *(All findings `REMEDIATED — PENDING INDEPENDENT VERIFICATION`)* |
| **CR-07.R6** | Engineering (Antigravity) | Remediate SBOM/licensing (`CR07-07`), release evidence accuracy (`CR07-09`), Meta pricing docs (`CR07-10`), `amd64` vs `arm64` scope | **MERGED (`PR #12` -> `c13059d55dfb78868321f57872baaca4049e81f9`, CI [`50805595378`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50805595378) `5/5` green)** |
| **CR-07.V** | **Independent Auditor (Codex)** | Independently verify all 10 findings (`CR07-01..CR07-10`) against frozen handoff & live CI artifacts | All P1/P2/P3 findings independently closed by Codex |
| **CR-08 / Pre-Launch Live & Legal Closure** | Founder / Operator / Legal | Execute `verify-telegram-live.mjs`, `verify-whatsapp-live.mjs`, live AI provider smoke check, Yemen (`+967`) Meta verification & rate card/billing check, offsite S3/SSH DR drill, and approve commercial EULA/DPA (`LIC-05`) | All external gates in [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md) verified `PASS` |
| **Pilot Store Sign-Off & `v1.0.0` Tag** | Founder + Pilot Merchant | Clean VPS deployment for first pilot retail store, full order/handoff verification, Founder release approval | Tagged `v1.0.0` |

See [`ROADMAP.md`](ROADMAP.md) for product evolution strictly post-`v1.0.0`.
