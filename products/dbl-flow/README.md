# DBL Flow (`DBL Flow Sales v0.2.0`) — Product Memory Overview

This workspace is the permanent institutional memory for **DBL Flow** inside Digital Blueprint Lab (`elias-mujally/dbl-products-memory`).

- **Classification (`PRODUCT_MEMORY_GOVERNANCE.md`)**: **Implemented Product** (`Release Candidate v0.2.0 Native Edition`, pre-commercial `v1.0.0`).
- **Source of Truth Application Repository**: [`elias-mujally/DBL-Flow`](https://github.com/elias-mujally/DBL-Flow) (`main` verified at [`9fdb90f1b21e4e043dfae2ece98bf48b870e0096`](https://github.com/elias-mujally/DBL-Flow/commit/9fdb90f1b21e4e043dfae2ece98bf48b870e0096), approved baseline for `CR-07`).
- **Product Independence**: DBL Flow is engineered, deployed, and maintained completely independently from `dbl-employee-ai`, `dbl-legacy-intelligence`, and `DBL-Square-Manager`.

---

## Start Here (Reading Order for Fresh Agents)

1. [`AI_HANDOFF.md`](AI_HANDOFF.md) — Immediate project continuity, ground rules, and resume protocol.
2. [`CURRENT_STATUS.md`](CURRENT_STATUS.md) — Verified `CR-00` through `CR-06` engineering state, commits, PRs, and CI runs.
3. [`VISION.md`](VISION.md) — Commercial scope and single-tenant product positioning.
4. [`DECISIONS.md`](DECISIONS.md) — Permanent architecture and security decisions (`Native-by-Default`, `Restore Sentinel`, `WhatsAppProvider`, etc.).
5. [`COMMERCIAL_RELEASE_PLAN.md`](COMMERCIAL_RELEASE_PLAN.md) & [`ROADMAP.md`](ROADMAP.md) — Commercial closure phases (`CR-00` → `CR-07` → `v1.0.0`).
6. [`RELEASE_ACCEPTANCE_GATES.md`](RELEASE_ACCEPTANCE_GATES.md) — The 11 mandatory pre-commercial release gates and their exact status.
7. [`PROVIDER_DECISION_RECORDS.md`](PROVIDER_DECISION_RECORDS.md) — WhatsApp (CR-03 / CR-04) & AI provider technical/compliance decisions.
8. [`DEPLOYMENT_QUALIFICATION_EVIDENCE.md`](DEPLOYMENT_QUALIFICATION_EVIDENCE.md) — Dual-tenant isolation, HMAC backups, cron, real upgrade, RPO/RTO, and benchmarks.
9. [`TEST_EVIDENCE_INDEX.md`](TEST_EVIDENCE_INDEX.md) — Complete CI, unit, PG 17 integration, failure injection (`FI-01..FI-10`), and Playwright E2E index.
10. [`SECURITY_AND_RISK_REGISTER.md`](SECURITY_AND_RISK_REGISTER.md) & [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md) — Security controls, licensing/provider risks, and explicit product limits.
11. [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md) — Exact pending steps for CR-06 closure, Codex CR-07 audit, live acceptance, and Founder v1.0.0 approval.

---

## What DBL Flow Sales Does

DBL Flow Sales enables SMEs (initially targeting Yemen `+967` and regional markets) to run an isolated, self-hosted **AI sales & customer operations node** per store:
- Ingest customer chats over **Web Channel API**, **Telegram Bot API**, and **Meta WhatsApp Cloud API** (disabled by default until live-verified).
- Run grounded bilingual (`AR`/`EN`) catalog, inventory, pricing, and order creation replies backed by deterministic server-side integer accounting and transactional `SELECT ... FOR UPDATE` stock locking.
- Seamlessly escalate conversations to human staff (`owner`, `manager`, `agent`) via a transactional PostgreSQL `Outbox` and RTL/LTR responsive web dashboard, protected by fail-closed backup/restore Recovery Quarantine.
