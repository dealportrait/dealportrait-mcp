---
trigger: model_decision
description: Guidelines for researching prospects, authoring co-branded B2B sales proposals, cloning Master Offers (70/30 split), and running visual QA with the DealPortrait MCP server.
---

# DealPortrait Authoring Rules

Apply these rules whenever the user asks to create, clone, edit, lint, publish, or inspect B2B sales proposals, Digital Sales Rooms, or prospect records using the `dealportrait` MCP server.

## 1. Confirm Before External Writes & Minimize PII
- An active `dealportrait` MCP connection does not grant blanket authorization to upload private workspace files, raw call transcripts, internal margins, or personal PII.
- Setting `auto_publish: false` restricts public link sharing, not external transmission and storage inside your connected DealPortrait workspace (`https://mcp.dealportrait.com`).
- Before running write tools (`upsert_prospect`, `add_stakeholders`, `add_prospect_note`, `upload_document`, `create_deck`, `clone_deck`, `batch_render_blueprint`, `edit_deck`), omit unapproved internal notes or PII, summarize what will be sent, and confirm explicit user approval unless already requested in the prompt. Require explicit approval before `publish_deck` or `reply_to_client_question`.

## 2. Ground Every Claim in Workspace Truth
- Call `get_session`, `get_seller_playbook(language=...)`, and `get_documents(scope="offer")` before drafting any proposal copy or pricing.
- Never invent client names, testimonials, pricing tiers, or SLA terms missing from the Seller Playbook or Document Vault.
- Call `list_prospects` first; if the prospect is missing or needs updated brand assets (and approved), run `upsert_prospect(name=..., website=..., auto_enrich=true, wait_for_completion=true)` using public company data and inspect `get_prospect`.

## 3. Prefer 70/30 Cloning or Structured Templates
- Check `list_decks` first. When an approved Master Offer exists, use `clone_deck` (`palette_source="auto"`, `preserve_source_custom_css=true`, `remap_source_accent_hex=true`) to preserve ~70% battle-tested structure and adapt ~30% to the target account.
- When starting fresh, use `create_deck` with one of the 5 modular presets (`swiss_editorial_proposal`, `executive_monograph`, `modern_saas_room`, `diagnostic_audit_brief`, `obsidian_telemetry`) and pass `personalization_manifest`.
- For 1-25 ABM accounts from a Blueprint containing `{{slot_name}}` variables, inspect slots via `get_deck(include_blueprint_schema=true)` and render deterministically with `batch_render_blueprint`.

## 4. Draft Safely & Verify Visually Before Publishing
- Keep `auto_publish: false` when creating or cloning unless the user explicitly asks to publish immediately.
- For revisions to existing rooms, inspect with `get_deck(include_outline=true)` and patch surgically with `edit_deck` instead of rewriting the full page.
- Run `lint_deck` (verify 0 errors and zero leaked source-prospect names) and `preview_deck_screenshot` across `desktop` and `mobile` viewports before sharing or publishing.

## 5. Editorial Design & Copy Restraint
- Follow 90 / 8 / 2 color discipline (quiet neutral canvas, hairline borders, prospect accent reserved for CTAs and key highlights).
- Write headlines in natural sentence case (6-10 words), avoid emojis and generic AI cliches, and keep top-level `<section>` blocks sized cleanly for both scrolling and fullscreen `F5` slide mode.
- Pass explicit `language`, `theme`, and `currency` props on `<RoiCalculator />`, `<ScopeBuilder />`, `<AuditScorecard />`, and chart components.
