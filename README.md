# Aureon Business Fabric v4 — Revenue & Operations Prototype

Aureon is designed as a **business operating system** coordinating the full revenue and customer lifecycle: acquire → qualify → convert → support → retain → analyze → improve. This package extends the previous Aureon Business Fabric with a dedicated Revenue & Operations Engine.

## Open in SPCK Editor
1. Download and extract the ZIP.
2. Open the extracted project folder in SPCK.
3. Keep all files in the same project root.
4. Open `index.html` and tap **Preview**.
5. Use the new **REVENUE & OPERATIONS** navigation section in the sidebar.

## Revenue & Operations modules
- **Owner Command:** business snapshot, local question/answer command center, recommendations and activity ledger.
- **Lead Acquisition:** prospect intake, channel planning, acquisition experiments and sample lead generation.
- **Marketing Department:** campaign planner, content draft studio and campaign register.
- **AI Receptionist:** enquiry-response simulator, qualification prompts and optional CRM capture.
- **AI Sales:** pipeline overview and personalized next-step message drafts.
- **Follow-up Engine:** configurable cadence, message drafts and opt-out-aware sequence planning.
- **Business Analyst:** CRM counts, source mix, data-quality checks and local operating brief.
- **Growth Strategist:** bottleneck-based hypotheses and experiment plans.
- **Competitor Intelligence:** dated public observations with source URLs and response ideas.
- **Retention:** customer records and permission-aware reactivation drafts.
- **Reputation Manager:** feedback themes and review-response drafts with safeguards.
- **Business Brain:** saved offer, ideal customer, service area, FAQs, policies and knowledge notes.
- **Autonomous Workflows:** end-to-end customer journey templates, toggles and run simulations.
- **Approval Queue:** review/reject drafts before external action.

The previous Fabric v3 modules are also included: strategy goals, agent role templates, mission queue, knowledge vault, connector planning, scenario simulator, autonomy guardrails, PWA and offline assets.

## Data storage
- Core CRM and tasks: browser `localStorage` key `aureon_business_os_v1`.
- Fabric v3 layer: `aureon_fabric_v3`.
- Revenue & Operations layer: `aureon_revenue_engine_v4`.

The core CRM export in Settings backs up the base workspace. The other two layers are stored separately; use browser storage backup or export before clearing site data. Keep the same browser/profile when using this local prototype.

## Capability and safety boundary
This is a feature-rich **local-first interactive prototype**, not a deployed autonomous AI service. Local assistant responses use rules and saved data; no LLM API is called. Sample acquisition creates clearly labeled synthetic leads only. Competitor records are manually entered public observations; no scraping or live monitoring is connected. Campaigns, email, WhatsApp, social posting, ads, payments, calendar booking and CRM integrations are not actually sent or connected. Workflow runs create local event/approval records only.

Do not describe the prototype as having real autonomous lead acquisition or live AI execution. For production, connect a secure backend with workspace authentication/authorization, PostgreSQL, server-side model/provider calls, consent and suppression management, encrypted secrets, integration OAuth, job queues, retries/idempotency, audit logs, monitoring, and human approval policies. Never put API keys in front-end JavaScript. Financial transfers, contracts, large ad-spend changes, refunds, sensitive decisions and bulk outbound messaging should remain approval-gated.

## Static deployment
The project can be hosted on HTTPS using a static host for demonstration. PWA service-worker caching requires HTTPS or localhost; opening the file directly with `file://` may disable PWA features. The interactive app itself can still run in SPCK preview.
