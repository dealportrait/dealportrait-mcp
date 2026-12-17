---
name: clone-master-offer
description: Clone an approved DealPortrait Master Offer (70/30 split) for a new prospect, remap their Brand Kit cleanly, tailor the 30% proof sections, and verify with lint + screenshots.
---

# Clone Master Offer (70/30 Split)

Duplicate a proven Master Offer deck in DealPortrait for a new target prospect while keeping ~70% of commercial mechanics and layout locked.

## Workflow

1. **Pre-transfer consent & source deck selection**:
   - Confirm explicit user approval before writing prospect records or cloned decks to DealPortrait (`auto_publish: false` disables public link access, not external workspace storage), and exclude sensitive internal notes or unnecessary PII.
   - Call `list_decks` to identify the approved Master Offer deck and `list_prospects` to find or create (`upsert_prospect` with public company name/URL and `auto_enrich: true`) the target prospect company.
   - Read `get_prospect` for the target company's Brand Kit and public context.
2. **Clone cleanly (`auto_publish: false`)**:
   - Call `clone_deck` with `source_project_id`, target `company_id`, `palette_source: "auto"`, `preserve_source_custom_css: true`, `remap_source_accent_hex: true`, and `auto_publish: false`.
3. **Tailor only the ~30% account-specific blocks**:
   - Inspect section outline via `get_deck(project_id=..., include_outline=true)`.
   - Use surgical `edit_deck` calls to adapt the opening diagnosis, scorecard/metrics, ROI default assumptions, and stakeholder labels to the new prospect without disturbing locked commercial structure.
4. **Source-prospect leak check & visual QA**:
   - Run `lint_deck` (checking `source_prospect_guard` to guarantee zero leftover names, domains, emails, or colors from the source prospect).
   - Run `preview_deck_screenshot` across `["desktop", "mobile"]` and verify clean alignment and contrast.
5. **Report back**:
   - Share the cloned `project_id`, `preview_url`, summary of tailored sections, and lint/screenshot results, and ask if the user wants to publish.
