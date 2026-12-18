# Provider Decision Records — DBL Flow

## 1. WhatsApp Business Channel (`CR-03` Study → `CR-04` Reference Implementation → `CR-07.R3` & `CR-07.R6`)

Full reference in [`DBL-Flow/docs/cr03-cr04-whatsapp-decision-record.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/cr03-cr04-whatsapp-decision-record.md).

- **Chosen First Implementation**: **Meta WhatsApp Business Cloud API Direct** behind provider-agnostic `WhatsAppProvider` interface (`app/src/services/whatsappProvider.ts`, `metaWhatsAppProvider.ts`).
- **Evaluated Weighted Scores (CR-04.0 Verified Arithmetic)**:
  - **Kapso**: `7.90 / 10` *(Provisional alternative — withheld from first implementation because Yemen billing/credit-line/contract availability remained `UNVERIFIED`)*
  - **Meta Cloud API Direct**: `7.70 / 10` *(Selected first reference implementation — zero BSP markup/lock-in, direct store ownership)*
  - **360dialog**: `7.05 / 10`
  - **Twilio WhatsApp**: `6.85 / 10`
  - **Unofficial APIs (Baileys / WPPConnect / Evolution)**: **DISQUALIFIED** (permanent ban/ToS violation risk).
- **Verified Official Meta Policy & Pricing (`2026-12-16` Review — `CR-07.R6` / `CR07-10`)**:
  - **Sources**: <https://business.whatsapp.com/products/platform-pricing> and <https://developers.facebook.com/docs/whatsapp/pricing>.
  - **AI Policy**: Restricts general-purpose AI chatbots; allows task-scoped commercial customer support & sales assistants; prohibits training third-party models on WhatsApp chat data.
  - **Billing Model (`2026-12-16`)**: Charges apply per **delivered** template message by recipient market & category (`marketing`, `utility`, `authentication`, `service`). Meta explicitly states businesses are **not charged** for `service` messages (free-form replies inside an active 24h customer service window) or for `utility` template messages replying within an open 24h window, plus **72h Free Entry Points** (Click-to-WhatsApp Ads / FB Page CTA). *(An earlier incorrect `1,000` free service message monthly quota statement was removed in `CR-07.R6`.)*
  - **Yemen (`+967`) Specific Status (`UNVERIFIED`)**: Exact Yemen USD rate cards require authenticated Meta WhatsApp Manager inspection; Yemeni card billing & Business App Coexistence remain unverified live.
- **Activation & Identity Verification Guard (`CR-07.R3`, `013`)**: `WHATSAPP_ENABLED=false` by default until live verification (`scripts/verify-whatsapp-live.mjs`) passes against an explicitly authorized target identity, unique expiring inbound webhook challenge, and matched outbox `provider_message_id` delivery evidence. Credential changes invalidate `whatsapp_live_verified`.

---

## 2. AI Providers (`Google Gemini API` & `OpenAI API`)

- **Supported Runtime Clients (`app/src/ai/providerClients.ts`)**:
  - **Google Gemini** (`gemini-3.5-flash-lite` default) via `generativelanguage.googleapis.com` REST.
  - **OpenAI** via explicit model allowlist (`api.openai.com/v1`) REST `json_schema`.
  - **Fallback**: Safe deterministic catalog/order fallback when API keys are omitted or requests fail.
- **Zero Proprietary SDK Footprint**: Implemented via built-in Node `fetch()`, avoiding proprietary AI SDK runtime dependencies (`0` AI SDK npm packages).
- **Mandatory Commercial Compliance Rule**: Only billed **Paid Services / Business API Terms** (excluding customer prompts/responses from training) are cleared for store deployments; free tiers are strictly prohibited (`DBL-Flow/docs/compliance/external-provider-compliance.md`).

---

## 3. Messaging Bridge Exclusion (`n8n`)

- `n8nio/n8n:2.49.8` (Sustainable Use License) is strictly excluded from commercial DBL Flow Sales stacks and release packages; optional `--profile n8n` exists purely for isolated Phase 01 local regression testing.
