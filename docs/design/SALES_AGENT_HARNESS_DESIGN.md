# Detachable Multi-Tenant Sales Agent Harness (`sales_agent_service`) — Design & Runbook

> **Status:** v1 Architecture Approved & In Implementation (29 November 2026)
> **ADR:** `ADR-027` in [`docs/DECISIONS.md`](../DECISIONS.md)
> **Service Port:** `8019` (`services/sales_agent_service`)
> **ARQ Queue:** `arq:sales_agent`

---

## 1. Strategic Architecture: Why a Detachable Harness Inside `swimbuddz-backend`?

SwimBuddz needs an adaptive conversational sales agent (starting with Instagram DMs, designed channel-agnostically for WhatsApp and IG Comments next) that:
1. Remembers structured prospect context (location, swim comfort, goal, objections, stage),
2. Queries **live server-owned pricing, schedules, and availability** rather than stale prompt text (`ADR-007`, `ADR-018`),
3. Enforces SwimBuddz’s strict commercial and safety invariants (`ADR-001`, `ADR-002`, `ADR-003`, `ADR-005`, `ADR-010`),
4. Starts in **Draft-and-Approve Copilot Mode** so the owner approves/edits replies first and flips safe intents to **Selective Auto-Send** only after validating accuracy,
5. Captures every owner edit and real conversation outcome into an offline **Eval & Versioned Skill Promotion** flywheel (*production never directly mutates production*).

To reuse SwimBuddz’s existing VPS, Traefik TLS, PostgreSQL, Redis/ARQ, Brevo email, and Admin UI at **\$0 extra infrastructure cost** while guaranteeing **<1-day extraction into a standalone multi-tenant SaaS repo** when Tenant #2 arrives, `sales_agent_service` follows the exact detachment pattern proven by `ledger_service` (`ADR-023`).

---

## 2. Six Non-Negotiable Detachment Invariants

1. **Zero Python imports from other `services/*` packages:** `services/sales_agent_service` imports only its own modules and minimal generic `libs/` helpers (`libs.db`, `libs.common.config`, `libs.common.logging`, `libs.common.arq_config`, `libs.common.emails.core`, `libs.auth`).
2. **SwimBuddz is strictly Tenant #1 over HTTP/MCP:** Live SwimBuddz cohorts, programs, club plans, and sessions are fetched strictly over HTTP (configured in `sa_tenants.tool_base_url`, with `SALES_AGENT_SWIMBUDDZ_TOOL_BASE_URL` providing the built-in tenant’s deployment default) via a clean `TenantToolProvider` protocol—never direct DB reads.
3. **Isolated DB Namespace & Zero Cross-Service Foreign Keys:** Own Alembic directory (`services/sales_agent_service/alembic/`), own version table (`alembic_version_sales_agent`), strict `sa_*` table prefix, dedicated optional `SALES_AGENT_DATABASE_URL` fallback, and opaque string IDs for external references.
4. **`tenant_id` on every table from Migration #1:** SwimBuddz is seeded as Tenant #1 (`slug = "swimbuddz"`).
5. **Thin Internal Operator Mapping (`sa_operators`):** Maps Supabase admin `auth_id` cleanly so auth providers swap without touching domain logic.
6. **Replaceable `AgentRunner` Plug:** The LLM/tool loop sits behind one narrow interface (`AgentRunner.run_turn(TurnContext) -> TurnProposal`) using `litellm`, while Postgres remains the sole source of truth for state, skills, drafts, edits, and evals.

---

## 3. Core Runtime Pipeline

```text
Meta Webhook (POST /api/v1/sales-agent/webhooks/meta)
  ├─ Verify X-Hub-Signature-256 (HMAC-SHA256 with META_APP_SECRET)
  ├─ Deduplicate on external_message_id (idempotent)
  ├─ Detect human echo (is_echo=true, not sent by bot) → pause AI takeover cooldown
  ├─ Persist inbound message + update Meta 24h messaging window
  └─ Enqueue debounced turn (Redis 5s coalescing window + per-conversation lock)
        ↓
ARQ Worker (arq:sales_agent)
  ├─ Compile context (recent thread, structured LeadFacts, selected active SKILL.md versions)
  ├─ Run AgentRunner (LiteLLM tool loop calling TenantToolProvider read-only tools)
  ├─ Run Deterministic PolicyGate:
  │    • Live price cross-check against tool output (ADR-007 / ADR-018)
  │    • Block payment screenshot confirmation (ADR-003)
  │    • Block unauthorized discounts / invented durations / 1-on-1 at group tuition (ADR-002 / ADR-010)
  │    • Enforce Club Readiness Assessment gate before checkout (ADR-005)
  │    • Enforce Meta 24h reply window
  ├─ Persist DraftReply + TurnTrace + emit Langfuse Cloud trace & spans
  ├─ Emit signed outbound webhook event to Self-Hosted n8n CE (if configured)
  └─ Decision:
       • If tenant.autonomy_mode == "selective_auto" AND intent allowed AND policy_flags == [] AND confidence >= threshold:
            Send via Meta Graph API → mark auto_sent
       • Else (default "copilot" mode):
            Mark pending → send Email Alert (Brevo HTTPS, active v1) & Telegram Alert (dormant v1)
```

---

## 4. Infrastructure & Third-Party Tooling (v1)

- **Self-Hosted n8n Community Edition:** Runs in Docker (`docker.n8n.io/n8nio/n8n:1.118.2`, `mem_limit: 512m`, persistent `n8n_data` volume, Traefik TLS on `N8N_HOST`, `GENERIC_TIMEZONE=Africa/Lagos`). Receives signed domain events (`lead.qualified`, `draft.created`, `draft.approved`, `escalation.triggered`) for external automations (CRM, Sheets, Slack, reporting) without owning agent reasoning.
- **Langfuse Cloud:** The Python SDK exports OpenTelemetry observations using `LANGFUSE_BASE_URL` (`LANGFUSE_HOST` is the legacy alias) and the existing project keys. In the Langfuse project, use **Observations** to find a new `sales_agent.turn` and its tool and generation observations. The Copilot stores its trace ID with the draft and records review scores using that ID.
- **Operator Alerts:**
  - **Email Alerts (Active v1):** Brevo v3 HTTPS transport (`BREVO_API_KEY`) to `tenant.alert_emails` with prospect message, drafted reply, policy flags, and direct `/admin/sales-agent?draft=<id>` review link.
  - **Telegram Bot Alerts (Wired & Dormant v1):** Controlled by `SALES_AGENT_TELEGRAM_ENABLED` (default `false`) + `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`; zero changes required to activate later.


The co-located API and worker use `http://gateway:8000` for the built-in SwimBuddz tenant. For standalone deployments, point `SALES_AGENT_SWIMBUDDZ_TOOL_BASE_URL` at the reachable SwimBuddz API. Explicit tenant URLs take precedence outside the legacy defaults. The Academy tool uses the public enrollable cohort API for location, start date, availability, effective tuition, Annual Community Membership and post-graduation Club bridge months. A Club bridge makes graduates eligible for paid Club sessions. Empty results and upstream failures both produce unconfirmed availability and zero authorized tuition quotes. The policy gate verifies the amount against the cohort’s live tuition and can flag a price from another returned location. Bundled evals exercise that rule independently of current published amounts. Instagram and simulator replies use plain text.

---

## 5. Offline Evaluation & Skill Promotion Loop

- **Production never directly edits production:** Owner edits in `/admin/sales-agent` record `final_sent_text` + optional `owner_edit_reason` and can be promoted in one click into `sa_eval_cases`.
- **Golden Eval Suite:** Run via CLI (`python -m services.sales_agent_service.evals.runner`) or `/admin/evals/run` against historical SwimBuddz IG DM cases (`evals/sample_swimbuddz_cases.jsonl` + DB cases), verifying deterministic policy gates and expected/forbidden behaviors before promoting any new `sa_skill_versions` row to `active`.

---

## 7. v2 Architecture: 4-Layer Multi-Tenant Intelligence Stack & Universal MCP Standard

To make Tenant #1 (`SwimBuddz`) deeply knowledgeable across its full platform and allow onboarding Brand #2+ in ~15 minutes with zero code changes, v2 organizes intelligence into four decoupled layers:

### Layer 1 — Per-Tenant Knowledge Base (`sa_knowledge_docs` & `sa_knowledge_chunks`)
- Stores Markdown/FAQ documents and safe SSRF-validated website URL imports per tenant.
- Splits documents into heading-aware chunks with hybrid lexical BM25-style scoring + optional semantic embeddings (`embedding_json`, portable across Postgres and SQLite with zero extension dependency).
- Exposed universally to every tenant via the built-in `search_knowledge_base(query, category?)` tool.

### Layer 2 — Universal MCP Tool Standard (`sa_mcp_servers`) + Expanded SwimBuddz Read Adapter
- **Why MCP over hardcoded HTTP adapters for multi-brand growth:** Any tenant can connect external **Streamable HTTP MCP servers** (JSON-RPC 2.0 `initialize`, `tools/list`, `tools/call`) — including Shopify MCP, Cal.com MCP, custom FastMCP servers, or visual tools exposed via self-hosted **n8n `1.123.22` MCP Server Trigger** (`n8n.swimbuddz.com`) — and the harness discovers and executes those tools dynamically at runtime.
- **Tenant #1 (`swimbuddz_http`) Fast-Path Read Adapter:** Plugs into the same dynamic `CompositeToolRegistry`, exposing live read-only endpoints across Academy Programs (`/api/v1/academy/programs`), Enrollable Cohorts (`/api/v1/academy/cohorts/enrollable`), Pools (`/api/v1/pools`), Club Plans (`/api/v1/clubs/` + `/api/v1/clubs/plans`), Upcoming Sessions/Events (`/api/v1/sessions`, `/api/v1/events`), and Swimwear Store (`/api/v1/store/products`).

### Layer 3 — Brand-Agnostic Skill Routing & Tenant-Configurable Policy Gate
- `sa_tenants` stores `currency`, `timezone`, `brand_summary`, `link_destinations_json`, and `policy_config_json`.
- SwimBuddz-specific policy rules (Club readiness gate, 1-month cohort block) are toggled via `policy_config_json` rather than hardcoded globally, and custom forbidden patterns work per brand.
- Skill disclosure matches `always_include`, `trigger_intents_json`, and token relevance against each tenant's own skills.

### Layer 4 — Continuous Learning Loop (Dynamic Few-Shot Memory) & Multi-Brand UI
- Every turn retrieves the top relevant owner-approved/edited examples (`sa_eval_cases` + approved/edited `sa_drafts`) for that tenant and injects them as dynamic few-shot style & policy examples.
- `/admin/sales-agent` provides a **Tenant Switcher**, **+ New Brand** onboarding modal, **Knowledge Base** tab (Markdown CRUD, URL importer, live search tester), and **Tools & MCP** tab (MCP server registration + live `tools/list` discovery).
