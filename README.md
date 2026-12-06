# DealPortrait MCP Server

Connect Claude, Cursor, Antigravity, ChatGPT, and MCP-compatible agents to **DealPortrait** — create co-branded B2B sales proposals, interactive ROI pitches, click-to-accept digital sales rooms, and zero-AI ABM batches directly from chat.

## Hosted Endpoints (OAuth 2.1 + PKCE)

| Endpoint | Profile | Description |
| --- | --- | --- |
| `https://mcp.dealportrait.com/mcp` | Full (24 tools) | Complete authoring, prospect Brand Kit extraction, Document Vault, zero-AI Blueprint batch rendering, surgical section/CSS/copy editing, visual screenshot QA, telemetry, Q&A, acceptances, and admin delete. |
| `https://mcp.dealportrait.com/mcp/core` | Core (23 tools · no hard-delete) | Complete creation, batch ABM, surgical editing, visual QA, telemetry, and Q&A capabilities with permanent deletion (`delete_deck`) excluded and strict confirmation annotations for external publishing and buyer messaging — tailored for Claude Connectors, ChatGPT Apps, and Grok Marketplace. |

### Quick Setup (1-Click OAuth 2.1)

Paste the hosted endpoint URL into your MCP client:

```json
{
  "mcpServers": {
    "DealPortrait": {
      "type": "http",
      "url": "https://mcp.dealportrait.com/mcp"
    }
  }
}
```

On first connection, your client automatically opens `https://app.dealportrait.com/oauth/authorize` via RFC 9728 / RFC 8414 discovery + PKCE (`S256`) with rotating refresh tokens (`offline_access`).

### Personal Multi-Workspace Keys (Headless / CI / Clay)

Generate a personal key (`dpmcp_user_...`) or workspace-pinned key (`csmcp_live_...`) in **DealPortrait Studio → Settings → Members & MCP Access**, then pass `Authorization: Bearer dpmcp_user_...`. Personal keys support switching workspaces mid-session via `switch_workspace` and calling the REST Blueprint API (`/v1/blueprints/{id}/schema` and `/v1/blueprints/{id}/render`).

## Key Capabilities

- **Prospect Research & Brand Kit Extraction** — Scrape a prospect's public website (`upsert_prospect`) to extract logos, WCAG-safe brand palette, typography, and buying committee stakeholders.
- **Interactive Digital Sales Rooms & Click-to-Accept** — Author (`create_deck`) or clone (`clone_deck`) Master Offer proposals with live `<RoiCalculator />`, `<ScopeBuilder mode="accept" />` (with timestamped Acceptance Certificate PDF + optional Stripe deposit link), charts, committee tabs, and F5 slide mode.
- **Zero-AI Batch ABM Engine** — Render 1–25 co-branded proposals from a Blueprint deck (`batch_render_blueprint`) with `?u=` tracked links, WCAG accents, and Contact-Sheet cover previews.
- **Visual QA Before Sharing** — Run static Lexicon linting (`lint_deck`) and inspect real desktop/mobile screenshots (`preview_deck_screenshot`).
- **Buyer Signals, Q&A & Acceptances** — Inspect section dwell times, link forwards, formal proposal acceptances (`get_deck_signals`), and answer buyer questions (`reply_to_client_question`).

## Links

- Website: https://dealportrait.com
- Studio: https://app.dealportrait.com
- Documentation: https://dealportrait.com/docs/mcp-server
- Official MCP Registry manifest: [`server.json`](./server.json)
