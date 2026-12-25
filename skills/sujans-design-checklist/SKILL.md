---
name: sujans-design-checklist
description: >-
  Check a Landing Page or Product Design Before Anyone Reviews It. Check a landing page, website page or product design before anyone reviews it: match the live app, keep the first screen simple, and fix the mistakes reviewers send back. Use before designing, critiquing, or building any landing page, website page, blog visual, or product UI/UX flow, and again before you show it to the person who approves it. Covers the design preferences and the checks that catch what reviewers send back again and again.
source: https://sujanpatel.com/ai-resources/sujans-design-checklist/
---
# Sujan's Design Checklist

These rules come from real feedback on landing page and product mockups. Follow them by default. If a rule conflicts with a direct instruction from the owner on the current project, the newer word wins, so note the conflict and ask.

## Process (applies to everything)

**Do**
- Plan first. Lock the plan and the page content before anyone designs or codes. If the content isn't right, go back to planning; better design won't fix it.
- Work in this order: plan → light copy → design render (clickable web prototype + screenshots pasted in chat) → owner approval → code. Never code before the design is approved.
- Check every claim on the page against the source documents (specs, launch briefs, API docs). Assume what the docs say exists, but don't promise more. Use visible placeholders like `[SETUP GUIDE URL]` until a real link exists.
- When the first mockup is approved, run a design competition: 7 competing designs, blind-ranked by the focus-group reviewer. Show the owner the top 3 with reasons and fixes. The panel informs the choice; the owner makes the pick.
- **Default UX work to a clickable web prototype and paste screenshots directly in chat.** Do not send offline-only files. Gather preview links in one place, keeping marketing pages separate from product feature UI/UX.
- **Strip the Netlify badge** from all preview links (never leave the Netlify logo in the bottom right).
- Show work in full. Send the whole page (desktop fold, full desktop and mobile), not crops. For product flows, compile every screen in order into one scrollable or clickable prototype the owner can review end to end.
- Involve the owner in product UI/UX. Each screen gets a mockup they react to before anything is built.
- Keep everything a draft or private preview. Nothing goes live without the owner's explicit OK.

**Don't**
- Don't build HTML or code while the plan or design is still open.
- Don't treat bot or panel suggestions as approved until the owner says so.

## Matching the live product (non-negotiable)

**Do**
- **Match the live app verbatim.** Every new screen, feature, or prototype must use the exact live fonts, colors, button colors, top/left navigation, icons, and UI controls of the current product. Never modernize or redesign one feature at a time — app-wide UI/UX refreshes happen all in one go later, never piece by piece.
- **Use your product's live design token file** before designing. Keep one token file per product, with the live fonts, colors, button colors, navigation, icons, and controls written down, and check the design against it.
- **Run a side-by-side visual check against live app screenshots before showing the owner any design.** A color-token check ("0 off-palette colors") alone is not enough — verify navigation structure, icons, button hierarchy, spacing, and component styling side by side against the real live app.
- **Make new AI / feature controls visually distinct without competing buttons.** New AI boxes (such as a "describe who you want" prompt) must stand out clearly from legacy search controls, follow your existing AI UI patterns, and never stack two competing primary buttons together.

## Landing pages

**Do**
- Keep above the fold simple:
  - one plain headline that says the outcome or names the tools it works with (for example "Run your outbound from Claude, ChatGPT and Grok")
  - a one-line subheadline about capabilities
  - one CTA button
  - one strong product visual
- Make the hero visual the real product in action: a realistic app window or a believable chat showing a real prompt and what the product does with it (for example "I need more leads for my MSP business in Texas"). It should look like a real product, not an illustration.
- Structure the page so the first section sells the results and the next one shows how it works through that product visual, not through paragraphs.
- Use a short pain line under the hero visual, joined to it (for example "No more logging into multiple tools…").
- Below the fold, use screenshot examples with one short caption each. Keep text minimal.
- Keep copy light, with less than you think you need. Adding copy later is easy; removing it is hard. Write plainly and avoid hype.
- Make the CTA a short action ("Get Started", "Sign up"). Put supporting promises like "Free forever" or "You approve before anything sends" next to the button, not in it.
- Show results-oriented metrics in demos, such as emails sent, replies and leads created, rather than vanity rates. Use realistic data with **no "Sample" or "Example" labels** (aligned with the less-is-more skill), and never leave `[X]` placeholders.
- Show integrations as a logo row, enough of them to be credible (two isn't enough), grouped by type (data tools, sending tools).
- End with an FAQ written from the buyer's real setup questions: how to set it up, whether they need a particular AI tool or paid plan, whether it works with the tools they already use, whether they approve before anything sends, and which AI it runs on. Use a single-column accordion with the first item open, placed after the logos or setup info.
- Use a calm split hero (copy left, product right). This layout has been picked over flashier options.
- Make the final CTA stand out from its band (for example a contrasting button color).
- Make the parent-brand credit a small line with the real parent logo (for example "Created by [parent logo]") in the footer, and optionally a byline above the headline.

**Don't**
- No eyebrow text above the headline.
- No second CTA in the hero, and no small notes or disclaimers under the button. Standard site-header nav buttons (like Demo) stay intact when they match the rest of the site.
- No "Sample" or "Example" labels on demo data or mockups.
- No numbered "3 steps" or "How it works" sections with labels when the process is simple. Show it in the product visual or cut it.
- Don't sell coming-soon features as page features (for example "LinkedIn automation"). Don't tease unreleased products.
- Don't write "Start for free" when the offer is "Free forever". Use the exact offer wording.
- No developer-spec sections on a buyer page unless the owner asks for one.
- No invented stats, testimonials or claims the source docs don't support.

## Website design & blog visuals (brand sites, pages on an existing domain)

**Do**
- Match the rest of the site: keep the standard header, nav buttons (including Demo CTAs), and footer so a new page feels native.
- Automatically link new pages from the site footer and relevant related pages without waiting to be asked.
- **Blog hero images:** every blog post must include a hero image that matches that specific blog's real visual style. Never use generic AI-looking stock art.
- Keep brand colors, but meet the 4.5:1 contrast minimum for small text. If the brand color fails, darken it only for small text and buttons, and keep the true brand color on headlines and large elements.
- Use official brand logos (from the brand's own site), saved locally, sized small and linked.
- Check that pages work on mobile at 390px wide with no sideways scrolling, and that the demo text is at least 12px.

**Don't**
- Don't strip the site chrome or existing Demo buttons for a "cleaner" landing page unless the owner asks.
- Don't change the palette across the board to fix contrast.

## Product and app design

**Do**
- Cut friction hard: the fewest steps and clicks possible, one-click sign-in, and no profile questions. Count the clicks from landing to first value and report the number.
- Keep the landing page and sign-up out of the step count. The numbered steps start at the first real task (for example 1 Describe your campaign, 2 Draft, 3 Approve, 4 Connect, 5 Sent).
- Give each screen one job:
  - The editor is the preview: click any merged field to edit it inline. Use one panel with no mode switch and no left-right split, plus a dropdown to switch which record you're previewing.
  - The connect screen only connects tools (data sources, CRM or lists, sending tools), with no campaign summary.
  - The approval screen is a final full preview plus the sending settings, with no tool connecting.
  - The confirmation screen is a short "Sent to …" message, a link and the standard overview, with no recap.
- Size controls for real scale. When users have 10–20 items across groups (for example mailboxes across domains), use a grouped dropdown with checkboxes, not a flat list.
- Show example input as grey placeholder text, pre-filled but clearly a placeholder.
- When nothing is connected, show clear actions ("Connect data provider", "Connect sending tool") and an easy sign-up path for the partner tool. Don't show a dead-end waitlist.
- Have the AI flag problems and suggest fixes for the user to approve, not change things on its own. Keep the human approval step before anything sends.
- Use safe, conservative defaults with hard caps (for example sending volume) and sensible starting sizes.
- For any copy the product writes, use the team's existing copywriting and cold-email skills.

**Don't**
- Don't put the same task on two screens (for example connecting tools in both Connect and Approve).
- Don't add steps, mode switches or confirmation recaps that don't help the user decide.
- Don't stack two competing buttons where it's unclear which one to click.

## UI component reference library

When you design or build a UI element (product screens, app UI, AI and agent interfaces, or interactive pieces on a landing page), check [affectUI components](https://www.affectui.com/components) first for how it handles that element.
- It has 137 React components for AI products and SaaS, grouped as AI agent UI, AI chat, inputs, data display, navigation, feedback, cards and buttons. It's especially strong on agent UI: agent inbox, plan review, tool call cards, trace waterfall, usage meter and model picker.
- Each component is one .tsx file with its styles inside, with no Tailwind or other dependencies, and can be added with the shadcn CLI.
- 74 components are free and open source. The rest are in affectUI Pro, a paid tier. Use the free ones freely, but ask the owner before buying Pro or using any Pro component.
- Use it as a reference and a starting point, not a substitute for matching the live product and the rules above.

## SaaS UX flow reference library

When designing product flows (onboarding, sign-up, checkout, settings, workflow or agent builders, and multi-step SaaS journeys), check [SaaSFrame User Flows](https://www.saasframe.io/search-flows) for real step-by-step screenshots from live SaaS products.
- Stay on the free plan; do not upgrade to a paid plan without the owner's OK.
- Use it for inspiration and real-world pattern checks alongside matching the live product and the rules above.

## Before you show the owner a design: checklist

1. Is the plan or content locked and approved? If not, show the plan, not a design.
2. Does the UI match the live app verbatim (fonts, colors, button colors, top/left nav, icons, controls), verified side by side against live screenshots and the live token files?
3. Are new AI/feature controls visually distinct from existing search with no competing stacked buttons?
4. Is it shared as a clickable web prototype with screenshots pasted directly in chat, and is the Netlify badge removed?
5. Does every claim match the source docs, with visible placeholders for unknowns and nothing unreleased?
6. Above the fold: one headline, a one-line subhead, one CTA, one real product visual, no eyebrow, no notes under the button?
7. Is the copy light and plain? Cut one more sentence per section.
8. Are demo metrics realistic and results-oriented with NO "Sample" or "Example" labels and no `[X]` left?
9. Are there no numbered steps sections, no developer section on a buyer page, and no coming-soon features as selling points?
10. For blog posts: does it include a hero image matching that blog's real style (no generic AI art)?
11. For new website pages: are footer links and related-page links planned/added, and are existing site nav/Demo buttons preserved?
12. Mobile checked at 390px: no sideways scroll, small text at least 12px?
13. Is it the full page or full flow (desktop fold, desktop full, mobile), marked as a draft that's not live?
14. If it's the first approved mockup, is the design competition and blind ranking queued next?

## How to run the checklist
1. Answer each check with **Pass**, **Fix** or **N/A**, plus one line on why.
2. Fix everything marked Fix, then run the list again.
3. Share the design only when every check is Pass or N/A. If check 1 fails, share the plan instead of the design.

## Report
List the checks with Pass, Fix or N/A and one line each. For every Fix, say what you changed. End with the links or screenshot paths you're about to share.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/sujans-design-checklist/
