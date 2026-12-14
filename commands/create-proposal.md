---
name: create-proposal
description: Research a target B2B prospect, extract their Brand Kit, and draft a co-branded interactive DealPortrait Buyer Room with ROI calculator, scope sign-off, and desktop/mobile visual QA.
---

# Create Co-Branded B2B Proposal

Build a new unpublished DealPortrait Buyer Room for the prospect specified by the user (company name, website URL, and any deal context).

## Workflow

1. **Load workspace & offer truth**:
   - Call `get_session` to confirm the active workspace.
   - Call `get_seller_playbook` (matching the target buyer language) and `get_documents(scope="offer")` to ground pricing, case studies, and booking links.
2. **Research prospect & extract Brand Kit**:
   - Call `list_prospects`; if not already saved, call `upsert_prospect` with `auto_enrich: true` and `wait_for_completion: true`, then inspect `get_prospect` for logo URLs, palette tokens, typography, and discovered stakeholders.
   - Persist relevant buying-committee contacts via `add_stakeholders` when provided or discovered.
3. **Draft co-branded Buyer Room (`auto_publish: false`)**:
   - Call `create_deck` using the best-fitting template (`swiss_editorial_proposal`, `executive_monograph`, `modern_saas_room`, `diagnostic_audit_brief`, or `obsidian_telemetry`) bound to the prospect's `company_id`.
   - Include a specific Why-Now diagnosis, calibrated `<AuditScorecard />` or chart, buying-committee tabs, conservative `<RoiCalculator />`, and `<ScopeBuilder mode="accept" />` grounded strictly in Seller Playbook pricing.
   - Keep `auto_publish: false` so the user can review first.
4. **Lint & visual QA**:
   - Run `lint_deck` and fix any errors.
   - Run `preview_deck_screenshot` across `["desktop", "mobile"]` to confirm layout, contrast, and fold framing.
5. **Report back**:
   - Summarize the draft `project_id`, `preview_url`, ROI preview assumptions, lint result, and ask whether to publish via `publish_deck` (or configure an email/password gate with `configure_deck_access`).
