# DealPortrait MCP Server - Cline Installation Guide

DealPortrait (`com.dealportrait/mcp`) is a remote Streamable HTTP MCP server (`https://mcp.dealportrait.com/mcp`) for researching B2B prospects, extracting WCAG-checked Brand Kits, creating or 70/30-cloning interactive B2B sales proposals, capturing visual QA screenshots, and tracking buyer engagement signals.

## 1. Preferred Installation (Remote Streamable HTTP + OAuth 2.1)

No local build, Docker container, or npm package installation is needed. Add the remote server entry directly to Cline's `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "dealportrait": {
      "url": "https://mcp.dealportrait.com/mcp",
      "type": "streamableHttp"
    }
  }
}
```

When Cline connects for the first time, complete the browser OAuth 2.1 PKCE sign-in on `app.dealportrait.com` (free workspaces include 2 live published proposal rooms and no credit card is required at `https://app.dealportrait.com/register`), choose your workspace scope and permission role (`Publisher` recommended), and click **Authorize**.

## 2. Optional Scoped Access Key Method (Bearer Header)

If an environment cannot complete browser OAuth, generate a workspace-pinned key (`csmcp_live_...`) or personal multi-workspace key (`dpmcp_user_...`) inside DealPortrait Studio under **Settings -> MCP Access & OAuth 2.1** (`https://app.dealportrait.com/settings`), then configure:

```json
{
  "mcpServers": {
    "dealportrait": {
      "url": "https://mcp.dealportrait.com/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_DEALPORTRAIT_API_KEY"
      }
    }
  }
}
```

## 3. Verify Installation

Run `get_session` via Cline to confirm the active workspace, role, and granted scopes (`read`, `write`, `publish`).

- Documentation & Support: `https://dealportrait.com/docs/mcp-server/`
- Support Email: `hello@dealportrait.com`
