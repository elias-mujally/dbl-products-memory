# Vision — DBL Flow (`DBL Flow Sales`)

**DBL Flow** aims to provide retail SMEs (starting with the Yemen `+967` market and wider Arabic/English commerce) with a **self-contained, single-tenant commercial AI sales and operations node** that a merchant can run reliably on standard Linux VPS infrastructure.

## Core Pillars

1. **Reliability First (Fail-Closed Commerce)**: Never fabricate prices, never oversell inventory, never silently lose inbound messages, and never auto-replay ambiguous external channel sends after crashes or restores.
2. **Store Ownership & Isolation**: Each merchant deployment owns its own PostgreSQL 17 database, secrets, backup encryption keys, and official channel accounts (`WhatsApp Business Portfolio`, `@BotFather` token, commercial AI API key), with zero multi-tenant cross-leakage or vendor lock-in (`n8n` excluded).
3. **Bilingual Operator Empowerment**: Full Arabic (`RTL`) and English (`LTR`) UI, transparent AI human handoff, RBAC (`owner`, `manager`, `agent`), and auditable operational control without requiring technical engineering staff for day-to-day store management.
4. **Honest Commercial Gating**: Do not widen scope into generic SaaS CRM/ERP suites or publish `v1.0.0` until all engineering, live-channel, security, legal licensing, and independent audit gates pass with verified evidence.
