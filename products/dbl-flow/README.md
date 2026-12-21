# DBL Flow (`DBL Flow Sales v0.2.0`) — Product Memory Overview

This workspace is the permanent institutional memory for **DBL Flow** inside Digital Blueprint Lab (`elias-mujally/dbl-products-memory`).

- **Classification (`PRODUCT_MEMORY_GOVERNANCE.md`)**: **Implemented Product** (`Release Candidate v0.2.0 Native Edition`, pre-commercial `v1.0.0` — current verdict **`NO-GO`**).
- **Source of Truth Application Repository**: [`elias-mujally/DBL-Flow`](https://github.com/elias-mujally/DBL-Flow) (`main` frozen at [`c13059d55dfb78868321f57872baaca4049e81f9`](https://github.com/elias-mujally/DBL-Flow/commit/c13059d55dfb78868321f57872baaca4049e81f9) post-`CR-07.R6` [`PR #12`](https://github.com/elias-mujally/DBL-Flow/pull/12), CI [`50805595378`](https://github.com/elias-mujally/DBL-Flow/actions/runs/50805595378) `5/5` green).
- **Independent Audit Continuity (`CR-07`)**: Initial independent Codex audit evaluated baseline [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096) (original readiness score **`68/100`**, unmodified; `CR07-01`..`CR07-10`). Remediations `CR-07.R1`..`CR-07.R6` are merged and remain classified **`REMEDIATED — PENDING INDEPENDENT VERIFICATION`** until **`CR-07.V`** completes independently.
- **Architecture & Legal Scope**: `linux/amd64` verified; `linux/arm64` OS APK & runtime acceptance **`UNVERIFIED_NOT_EXTRACTED`**; non-Linux production runtime **`UNSUPPORTED`**; **`LIC-05 — PENDING_FOUNDER_LEGAL_SIGNOFF`**.
- **Product Independence**: DBL Flow is engineered, deployed, and maintained completely independently from `dbl-employee-ai`, `dbl-legacy-intelligence`, and `DBL-Square-Manager`.

---

## Start Here (Reading Order for Fresh Agents)

1. [`AI_HANDOFF.md`](AI_HANDOFF.md) — Immediate project continuity, ground rules, and `CR-07.V` verification boundary.
2. [`CURRENT_STATUS.md`](CURRENT_STATUS.md) — Verified `CR-00` through `CR-07.R6` engineering state, commits, PRs (`#1`–`#12`), CI runs, and `CR07-01`..`CR07-10` status.
3. [`VISION.md`](VISION.md) — Commercial scope and single-tenant product positioning.
4. [`DECISIONS.md`](DECISIONS.md) — Permanent architecture and security decisions (`Native-by-Default`, `Restore Sentinel`, `WhatsAppProvider`, etc.).
5. [`COMMERCIAL_RELEASE_PLAN.md`](COMMERCIAL_RELEASE_PLAN.md) & [`ROADMAP.md`](ROADMAP.md) — Commercial closure phases (`CR-00` → `CR-07.R1..R6` → `CR-07.V` → `v1.0.0`).
6. [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md) — Mandatory pre-commercial release gates and their exact status.
7. [`PROVIDER_DECISION_RECORDS.md`](PROVIDER_DECISION_RECORDS.md) — WhatsApp (`CR-03` / `CR-04` + `CR-07.R6` Meta pricing update) & AI provider decisions.
8. [`DEPLOYMENT_QUALIFICATION_EVIDENCE.md`](DEPLOYMENT_QUALIFICATION_EVIDENCE.md) — Dual-tenant isolation, `AES-256-GCM` + `HKDF-SHA256` authenticated backups, cron, real upgrade, RPO/RTO, privilege separation, and benchmarks.
9. [`TEST_EVIDENCE_INDEX.md`](TEST_EVIDENCE_INDEX.md) — Complete CI, unit, PG 17 integration, failure injection (`FI-01..FI-10`), and Raw Chrome DevTools Protocol (CDP) Browser E2E index.
10. [`SECURITY_AND_RISK_REGISTER.md`](SECURITY_AND_RISK_REGISTER.md) & [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md) — Security controls, licensing/provider risks, and explicit product limits.
11. [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md) — Exact pending steps for `CR-07.R6` closure, `CR-07.V` independent verification, live acceptance, and Founder `v1.0.0` approval.

---

## What DBL Flow Sales Does

DBL Flow Sales enables SMEs (initially targeting Yemen `+967` and regional markets) to run an isolated, self-hosted **AI sales & customer operations node** per store:
- Ingest customer chats over **Web Channel API**, **Telegram Bot API**, and **Meta WhatsApp Cloud API** (disabled by default until live-verified).
- Run grounded bilingual (`AR`/`EN`) catalog, inventory, pricing, and order creation replies backed by deterministic server-side integer accounting and transactional `SELECT ... FOR UPDATE` stock locking.
- Seamlessly escalate conversations to human staff (`owner`, `manager`, `agent`) via a transactional PostgreSQL `Outbox` and RTL/LTR responsive web dashboard, protected by fail-closed backup/restore Recovery Quarantine and least-privilege runtime DB credentials.
