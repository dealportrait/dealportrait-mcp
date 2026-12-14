---
name: check-deal-signals
description: Review buyer engagement telemetry, internal link forwards, unanswered Q&A threads, and formal proposal acceptances across your DealPortrait Buyer Rooms.
---

# Check DealPortrait Buyer Signals

Inspect real buyer activity across active published DealPortrait rooms and recommend concrete next follow-up actions.

## Workflow

1. **Locate published rooms**:
   - Call `get_session` and `list_decks` to find published Buyer Rooms (or the specific proposal requested by the user).
2. **Fetch engagement, Q&A & acceptances**:
   - Call `get_deck_signals` on the target room(s). Note that visitor IP addresses are omitted by design; rely on opens, unique viewers, section dwell times, committee tab clicks, `?u=` forward classifications, coarse city/country/org, Q&A threads, and formal acceptances.
3. **Synthesize actionable follow-up brief**:
   - Report only facts returned by the tools (distinguish zero activity from missing data; never invent metrics).
   - Highlight:
     - Top sections by dwell time (e.g., pricing, ROI calculator, security tabs)
     - Detected internal forwards (`forwarded_office` / `forwarded_external`) or multi-device revisits
     - Unanswered buyer questions (draft a concise reply ready to send via `reply_to_client_question` if approved)
     - Any recorded `<ScopeBuilder mode="accept" />` proposal acceptances
   - Recommend 2–3 concrete next-step messages tailored to what the buying committee actually spent time reading.
