---
name: ux-flow-breakdown-handoff
description: >-
  Turn App Ideas Into Clean UX Flow Handoffs. Turns a finalized design into a screen-by-screen UI/UX flow PDF, numbered PNGs and a zipped scope package so another builder can implement every state. Use whenever a project or feature is handed off to another AI tool, builder, or engineer, or when asked to "create a handoff": build a screen-by-screen UI/UX flow breakdown plus a zipped scope package.
source: https://sujanpatel.com/ai-resources/ux-flow-breakdown-handoff/
---
# UX Flow Breakdown Handoff

Every build handed to another AI tool, builder, or engineer gets a screen-by-screen UI/UX flow breakdown, so any human or AI agent can see exactly what the flow looks like in each state and each part of the product.

Reference example (optional, if your team keeps one): a 13-page landscape PDF with one screen per page showing each state in order.

## 1. Confirm the project is finalized
Before building the handoff, check that the scope, design pick, copy, and open decisions are settled. List anything missing (unapproved design, unanswered decisions, missing states or assets) and get it resolved or explicitly marked as open before packaging.

## 2. Build the flow breakdown
One numbered image per screen, each with a one- or two-line caption saying what the screen shows and why. Use sub-letters for variants of a step (2, 2b, 4, 4b, 4c). Use real product screenshots or mockups, never placeholders.

Cover every one of these:
1. **Where it lives:** the feature's location using the product's real nav labels.
2. **Default / pre-filled state:** what the user sees first, and where each pre-filled value comes from.
3. **Empty state:** nothing connected or no data yet, with its single call to action.
4. **Loading / running state:** progress as it happens, with real timing if known.
5. **Results on desktop.**
6. **Results at 390px mobile:** stacked layout, scrollable tabs, 44px tap targets, no sideways scroll.
7. **Each tab** in the results.
8. **Drill-ins:** what opens when a row or item is clicked.
9. **Preview and confirm:** before anything changes, show exactly what will change (from and to). Nothing changes until the user confirms.
10. **Every entry point** into the flow (other pages, buttons, first-run prompts), and where each one lands.

Export the screens as a single PDF (one screen per page, landscape) plus the individual numbered PNGs.

## 3. "Create a handoff" = the full package
When asked to create a handoff, deliver a zip of the actual files (no view-only links):
- `SCOPE.md`: the full detailed scope (goal, users, requirements, states, edge cases, data sources, acceptance criteria, out of scope).
- Supporting `.md` files as needed (copy, API/data notes, decisions and rejected approaches).
- The flow breakdown PDF and numbered screen images.
- Design source files and assets (images, icons, mockup files).

## 4. Check before sending
- Every state in step 2 is present or marked "not applicable" with a reason.
- Captions use the product's real labels and wording.
- The zip opens and contains real files, not links.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/ux-flow-breakdown-handoff/
