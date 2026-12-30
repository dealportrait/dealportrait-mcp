# DealPortrait MCP & Open Plugin

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.dealportrait%2Fmcp%20v1.5.2-E8381B?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dealportrait/mcp)
[![Glama MCP Connector](https://img.shields.io/badge/Glama-Verified%20MCP%20Connector-111110?style=flat-square)](https://glama.ai/mcp/connectors/com.dealportrait/mcp)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP%20%2B%20OAuth%202.1-2563EB?style=flat-square)](https://dealportrait.com/docs/mcp-server/)
[![License: MIT](https://img.shields.io/badge/License-MIT-16A34A?style=flat-square)](./LICENSE)

Connect **Cursor**, **Claude**, **ChatGPT**, **Grok**, **Antigravity**, and any Open Plugins or Model Context Protocol (MCP) client to **DealPortrait**: the interactive B2B sales proposal layer for AI agents (and Digital Sales Room platform). Extract prospect Brand Kits, build or 70/30-clone co-branded proposals with live ROI calculators, keep full Visual Studio control, run desktop/mobile visual QA, and track ?u= forwards directly from your AI workspace.

> **Start free (no card required):** [Create a free DealPortrait account](https://app.dealportrait.com/register) (includes 2 live published Deal Rooms, Visual Studio, and OAuth 2.1 MCP access).

## Copy-Paste Prompts & Tool Workflows

Once connected, paste any of these into **Claude**, **ChatGPT**, **Cursor**, **Codex**, or **Antigravity**:

### 1. Save Your Offer Once, Then Draft a 1:1 Pre-Call Brief
```text
Use my DealPortrait MCP tools:
1. Call get_session and save_seller_playbook with my agency offer from ./offer-2026.md.
2. Call upsert_prospect for "TaktFleet" (https://taktfleet.io) to extract their Brand Kit.
3. Call create_deck (auto_publish: false) with template_id="diagnostic_audit_brief" to draft a
   1-page pre-call breakdown (no pricing yet) anchored on their Berlin fleet expansion.
4. Run lint_deck and preview_deck_screenshot (viewports: ["desktop", "mobile"]), then return
   the Visual Studio link so I can polish and publish.
```

### 2. Upgrade Discovery Notes Into a Closing Proposal With ROI & Scope Sign-Off
```text
Use my DealPortrait MCP tools to update our TaktFleet deal room (project_id: 412):
- Add Good/Better/Best retainer options with click-to-accept ScopeBuilder and a conservative
  CFO ROI calculator grounded in our Seller Playbook rate card.
- Add Delivery, CFO, and IT Security buying-committee tabs.
- Run lint_deck and preview_deck_screenshot (slides: [1, 3, 5]) before calling publish_deck.
```

### 3. Monitor Internal Forwards & Draft a Warm Follow-Up
```text
Call get_deck_signals for project_id 412. Show me section dwell times, any likely ?u=
internal forwards (no raw visitor IPs), and open buyer Q&A, then draft a concise 3-line
follow-up email for my approval.
```

Example MCP tool output from `get_deck_signals` (privacy-redacted by design):
```json
{
  "project_id": 412,
  "telemetry": {
    "unique_visitors": 3,
    "likely_forwards": 2,
    "top_section": "CFO / Commercials (3m 48s)"
  },
  "questions_and_notes": [],
  "acceptances": []
}
```

## Live Interactive Sample Rooms (No Signup Required)

See live output built with DealPortrait: test the scrolling web view, press **F5** for fullscreen slides, adjust the interactive ROI calculator, and inspect scope sign-off:

| Sample Buyer Room | Deal Motion & Industry | Live Link |
| :--- | :--- | :--- |
| **Formwerk Studio / TaktFleet** | Dedicated Berlin & Zurich software engineering squad retainer (`Dispatch Core`) | https://dealportrait.com/agency-retainer |
| **Northern Clinics AB** | Multi-site Nordic healthcare SaaS proposal (`Clinical Memory` across 6 clinics) | https://dealportrait.com/northern-clinics |
| **Claire Vance Advisory / Brevik Treasury** | Fractional executive & 90-day product/pricing reset proposal | https://dealportrait.com/fractional-advisory |

## What's Included in This Open Plugin

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **MCP Config** | [`.mcp.json`](./.mcp.json) | Connects Cursor, Claude Code, and compatible clients to `https://mcp.dealportrait.com/mcp` via Streamable HTTP + OAuth 2.1 PKCE. |
| **Plugin Manifests** | [`plugin.json`](./plugin.json) · [`gemini-extension.json`](./gemini-extension.json) · [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json) · [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) | Portable Open Plugins (`agent-plugins.org`), Gemini CLI Extension, Cursor Directory, and Claude Code Marketplace manifests. |
| **Agent Skills (`7` skills)** | [`skills/`](./skills) · [dealportrait/skills](https://github.com/dealportrait/skills) | Full DealPortrait MCP architect (`dealportrait`) plus 6 vertical standalone + CLI/MCP skills (`b2b-sales-proposal`, `agency-retainer-pitch`, `audit-to-offer`, `saas-roi-business-case`, `proposal-autopilot`, `abm-proposal-campaign`). Install standalone via `npx skills add dealportrait/skills -g`. |
| **Authoring Rule** | [`rules/dealportrait.mdc`](./rules/dealportrait.mdc) | Guardrails preventing ungrounded pricing, source-prospect leaks, and premature publishing. |
| **Slash Commands** | [`commands/`](./commands) | `/create-proposal`, `/clone-master-offer`, and `/check-deal-signals`. |
| **Specialized Agent** | [`agents/proposal-architect.md`](./agents/proposal-architect.md) | End-to-end B2B proposal architect persona. |
| **MCP Registry Entry** | [`server.json`](./server.json) | Official MCP Registry metadata (`com.dealportrait/mcp`). |

## Hosted Endpoints (OAuth 2.1 + PKCE)

| Endpoint | Profile | Description |
| :--- | :--- | :--- |
| `https://mcp.dealportrait.com/mcp` | Full (24 tools) | Complete authoring, prospect Brand Kit extraction, Document Vault, zero-AI Blueprint batch rendering, surgical section/CSS/copy editing, visual screenshot QA, telemetry, Q&A, acceptances, and admin delete (`delete_deck`). |
| **core** (`https://mcp.dealportrait.com/mcp/core`) | Core (23 tools) | Streamlined B2B proposal workflow omitting permanent deletion (`delete_deck`) and enforcing non-transactional authoring boundaries, tailored for ChatGPT and curated assistant directories. |

## Quick Setup

### Cursor, Claude & Antigravity (OAuth 2.1)

Install this plugin from Cursor Directory or paste the hosted Streamable HTTP server into your MCP configuration:

```json
{
  "mcpServers": {
    "dealportrait": {
      "type": "http",
      "url": "https://mcp.dealportrait.com/mcp"
    }
  }
}
```

On first use, your client opens `https://app.dealportrait.com/oauth/authorize` via RFC 9728 / RFC 8414 discovery + PKCE (`S256`) so you can authorize all workspaces or pin a single workspace without copying API keys.

### Gemini CLI Extension (Skills + OAuth 2.1 MCP)

Install all 7 DealPortrait skills and connect the hosted OAuth 2.1 MCP server in one command:

```bash
gemini extensions install https://github.com/dealportrait/dealportrait-mcp
```

Then authenticate in Gemini CLI with:

```text
/mcp auth dealportrait
```

### ChatGPT

Connect **DealPortrait** under **ChatGPT → Settings → Apps** (`https://mcp.dealportrait.com/mcp/core`) using OAuth 2.1.

### Install the Official Sales Proposal Skills (`skills.sh`)

Pair the MCP server with the open commercial playbooks (`b2b-sales-proposal`, `agency-retainer-pitch`, `audit-to-offer`, `saas-roi-business-case`, `proposal-autopilot`, and `abm-proposal-campaign`) from [dealportrait/skills](https://github.com/dealportrait/skills):

```bash
npx skills add dealportrait/skills -g
```

### Official CLI for Terminal & Local Shell Agents (`npm`)

For **OpenClaw**, **Claude Code**, **Codex CLI**, or CI without MCP config files, install the MIT-licensed CLI from [dealportrait/cli](https://github.com/dealportrait/cli) (OAuth 2.1 browser login + `--json` + `--file -` stdin piping):

```bash
npm install -g dealportrait
dealportrait login
```

### Headless Agents, CI & Clay (Bearer Keys)

Issue a workspace-scoped key (`csmcp_live_...`) or personal multi-workspace key (`dpmcp_user_...`) in **DealPortrait Studio → Settings → MCP Access & OAuth 2.1**, then pass `Authorization: Bearer <your_key>`. Personal keys support switching workspaces mid-session via `switch_workspace` and calling the REST Blueprint API (`/v1/blueprints/{id}/schema` and `/v1/blueprints/{id}/render`).

## Key Capabilities & Privacy

- **Prospect Research & Brand Kit Extraction**: Scrape a prospect's public site (`upsert_prospect`) to extract logos, WCAG-checked brand palette tokens, typography hints, and buying-committee stakeholders.
- **Interactive B2B Proposals, Digital Sales Rooms & Click-to-Accept**: Author (`create_deck`) or 70/30-clone (`clone_deck`) Master Offer proposals with live `<RoiCalculator />`, `<ScopeBuilder mode="accept" />` (timestamped Acceptance Certificate PDF with SHA-256 digest), charts, buying-committee tabs, Visual Studio editability, and fullscreen F5 slide mode.
- **Zero-AI Batch ABM Engine**: Render 1 to 25 co-branded proposals deterministically from a Blueprint (`batch_render_blueprint`) with `?u=` tracked links, WCAG accents, and `1200x630` Contact-Sheet covers.
- **Visual QA Before Sharing**: Run static linting (`lint_deck`) and inspect real desktop/mobile screenshots (`preview_deck_screenshot`), or refine any block directly in Visual Studio.
- **Buyer Signals, Q&A & Privacy by Design**: Inspect section dwell times, `?u=` link forwards, Q&A threads, and formal proposal acceptances (`get_deck_signals`). Raw visitor and signer IP addresses are omitted from all MCP responses.

## Links & Machine-Readable Discovery

- **Website:** https://dealportrait.com
- **Create Free Account:** https://app.dealportrait.com/register
- **Documentation & Support:** https://dealportrait.com/docs/mcp-server/ · https://dealportrait.com/docs/cli/ · https://dealportrait.com/docs/agent-skills/
- **Official CLI (`npm install -g dealportrait`):** https://github.com/dealportrait/cli
- **Open Agent Skills (`skills.sh`):** https://github.com/dealportrait/skills
- **Official MCP Registry (`com.dealportrait/mcp` · v1.5.2):** https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dealportrait/mcp
- **Glama MCP Connector (Verified):** https://glama.ai/mcp/connectors/com.dealportrait/mcp
- **MCP Server Card (SEP-1649):** https://mcp.dealportrait.com/.well-known/mcp/server-card.json
- **MCP Discovery Manifest:** https://mcp.dealportrait.com/.well-known/mcp.json
- **LLM Knowledge Index:** https://dealportrait.com/llms.txt · https://dealportrait.com/llms-full.txt
- **Privacy Policy:** https://dealportrait.com/privacy
- **Terms of Service:** https://dealportrait.com/terms
- **Support Email:** hello@dealportrait.com
- **Official MCP Registry manifest:** [`server.json`](./server.json)
