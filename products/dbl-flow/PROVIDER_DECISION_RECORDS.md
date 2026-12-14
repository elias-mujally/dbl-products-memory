# Provider Decision Records — DBL Flow

## 1. WhatsApp Business Channel (`CR-03` Study → `CR-04` Reference Implementation)

Full reference in [`DBL-Flow/docs/cr03-cr04-whatsapp-decision-record.md`](https://github.com/elias-mujally/DBL-Flow/blob/main/docs/cr03-cr04-whatsapp-decision-record.md).

- **Chosen First Implementation**: **Meta WhatsApp Business Cloud API Direct** behind provider-agnostic `WhatsAppProvider` interface (`app/src/services/whatsappProvider.ts`, `metaWhatsAppProvider.ts`).
- **Evaluated Weighted Scores (CR-04.0 Verified Arithmetic)**:
  - **Kapso**: `7.90 / 10` *(Provisional alternative — withheld from first implementation because Yemen billing/credit-line/contract availability remained `UNVERIFIED`)*
  - **Meta Cloud API Direct**: `7.70 / 10` *(Selected first reference implementation — zero BSP markup/lock-in, direct store ownership)*
  - **360dialog**: `7.05 / 10`
  - **Twilio WhatsApp**: `6.85 / 10`
  - **Unofficial APIs (Baileys / WPPConnect / Evolution)**: **DISQUALIFIED** (permanent ban/ToS violation risk).
- **2026 Policy & Pricing Corrections Documented**:
  - **Jan 15, 2026 Meta AI Policy**: Bans general-purpose AI chatbots; allows task-scoped commercial customer support & sales assistants; prohibits training third-party models on WhatsApp chat data.
  - **Oct 1, 2026 Meta Pricing**: `1,000` free service messages/phone/month inside active 24h windows; excess service messages and utility templates billed at market rate cards (`UNVERIFIED` on live Yemeni `+967` cards).
- **Activation Guard**: `WHATSAPP_ENABLED=false` by default until live verification (`scripts/verify-whatsapp-live.mjs`) passes; credential changes invalidate `whatsapp_live_verified`.

---

## 2. AI Providers (`Google Gemini API` & `OpenAI API`)

- **Supported Runtime Clients (`app/src/ai/providerClients.ts`)**:
  - **Google Gemini** (`gemini-3.5-flash-lite` default) via `generativelanguage.googleapis.com` REST.
  - **OpenAI** via explicit model allowlist (`api.openai.com/v1`) REST `json_schema`.
  - **Fallback**: Safe deterministic catalog/order fallback when API keys are omitted or requests fail.
- **Zero Proprietary SDK Footprint**: Implemented via built-in Node `fetch()`, avoiding proprietary AI SDK runtime dependencies (`0` SDK npm packages in `sbom.json`).
- **Mandatory Commercial Compliance Rule**: Only billed **Paid Services / Business API Terms** (excluding customer prompts/responses from training) are cleared for store deployments; free tiers are strictly prohibited (`DBL-Flow/docs/compliance/external-provider-compliance.md`).

---

## 3. Messaging Bridge Exclusion (`n8n`)

- `n8nio/n8n:2.49.8` (Sustainable Use License) is strictly excluded from commercial DBL Flow Sales stacks and release packages; optional `--profile n8n` exists purely for isolated Phase 01 local regression testing.
