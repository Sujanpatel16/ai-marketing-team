---
name: wedge-growth-plan
description: >-
  Wedge Growth Plan: AI Skill to Find Your Opening. Builds one ranked, cited list of features, free tools and plan moves your rivals paywall and people search for, so you can win deals and traffic. Use when building a ranked list of "wedges" for a product: features or free tools that rivals paywall or charge a lot for, that real people search for, and that your product can offer free or cheaper to win deals and traffic. Covers competitor pricing and paywall capture, keyword validation, a /20 score, de-duplication against what already exists, and a ranked, cited table.
source: https://sujanpatel.com/ai-resources/wedge-growth-plan/
---
# Wedge growth plan

A wedge is a specific feature, free tool, template or plan move that does two things at once: it wins deals because rivals gate it behind expensive tiers, and it earns search traffic because people look for it. This skill produces one ranked, cited list of wedges for one company, scored the same way for every row.

## Inputs
- The company's own pricing page, plan limits and feature list (what is already built, and at which tier)
- 4-8 named competitors with live pricing pages
- Search Console and, if available, GA for the company's own site (positions and impressions)
- Access to Semrush or OpenSEO for keyword volume and difficulty
- The target customer segments or industries (for the reach score)
- Any existing blog posts, tools and pages (to avoid duplicates)
- The owner's constraints (for example, plans that must not change without approval)

## Steps
1. **Frame the question.** Write the owner's question in one line, for example "what do competitors charge for or lock up that we can offer free or cheaper, and that people search for?" Note what is out of scope and any holds.
2. **Capture the company's own facts first.** Fetch the company's pricing page today. Record each plan's price, user and location limits, and which features sit in which tier. Flag inconsistencies between pages. Mark every feature as: already built, built but gated, or missing.
3. **Capture competitor paywalls.** Fetch each competitor's live pricing page and the help-center page for each gated feature. Record, per competitor, the tier and price where the feature starts, the free-plan limits, and the fetch date. Label third-party reads (reviews, snippets) as such. A price you cannot fetch is "unverified", never estimated.
4. **Build the candidate list.** Add one row per candidate wedge from three sources:
   - features rivals gate that you could include lower or free
   - free tools, calculators and templates that rivals' top pages rank for (pull each rival's top organic pages from Semrush, and note which are tools or templates)
   - adjacent product areas rivals bundle (for example HR or compliance next to scheduling), widened only when the owner asks
   Merge duplicates. Keep each row's source URL or file.
5. **Validate every row with real keyword data.** Use Semrush or OpenSEO for volume, difficulty and CPC for the 1-3 best realistic terms per row. Never use DataForSEO. Record which tool each number came from and the date. If the two tools disagree a lot, show both and score from one chosen tool, stated up front. Terms with no volume returned are recorded as "no volume returned", not as zero demand or a guess. For rows that are a message rather than a keyword, write "no keyword" and score search at 0.
6. **Check the company's own position.** For each term, look up Search Console impressions and average position. Rows where the site already ranks on page 1-2 get a ranking bonus.
7. **Check what already exists.** Search the company's site and blog for an existing post, tool or page on each wedge. If one exists, the row becomes "upgrade or promote the existing page", not a new build.
8. **Score each row out of 20 with a fixed rubric.** State the rubric at the top of the output and apply it identically:
   - **Search (0-6):** volume points (3 = 5,000+, 2 = 1,000-4,999, 1 = 200-999, 0 = under 200) plus ranking-chance points at the site's own authority (3 = difficulty 0-10, 2 = 11-25, 1 = 26-40, 0 = 41+), plus 1 where Search Console shows position 20 or better; cap the ranking part at 3. Adjust the bands to the market and say so.
   - **Deal impact (0-8):** competitor paywall pain (0-4: 4 = rivals charge a high monthly or per-location fee, 3 = mid tier, 2 = cheap or partly free elsewhere, 1 = lead-gen only, 0 = none) plus industry reach (0-4, by how many of the target segments need it). Reach mapping is a judgment call, so label it that way.
   - **Effort (1-6, higher is easier):** 6 = already built, 5 = content or template refresh, 4 = small tool or plan move, 3 = small in-app feature, 2 = medium feature, 1 = large or third-party dependent. These are estimates unless engineering has weighed in; say which.
   Put the scoring in a script or sheet formula so the numbers are reproducible, and save the inputs next to it.
9. **Sort and label.** Rank by total, then search score, then addressable businesses. Give each row a type: free tool, content upgrade, product feature, plan or pricing move, already built. Group the top rows into waves the team can ship.
10. **Re-score when assumptions change.** If the owner changes an assumption (for example build effort), re-run the same script, show the old and new rank side by side, and keep the old file.
11. **Hand off for approval.** Put the ranked table in a readable Doc or Sheet (see Output). List the decisions needed from the owner, one per line. Do not build, publish or change a plan or price until the owner approves.

## Rules
- **Never fabricate data.** Every price, volume, difficulty, CPC, impression count and competitor claim must come from a fetched page or a tool call made for this task. If you could not get it, write "not found" and say why.
- **Every wedge needs a cited source:** the rival pricing or help URL that shows the paywall, plus the tool and date for keyword numbers. A row with no source is dropped.
- **Keyword data comes only from Semrush or OpenSEO.** Never DataForSEO.
- **Do not recommend programmatic SEO** (mass-generated template pages) as a growth play. Free tools, templates and content upgrades are built one at a time, each with a real use and an editor pass.
- **Label estimates and judgment.** Effort sizes, industry reach, and ranking chances are estimates; mark them as such.
- **Respect plan and price holds.** Wedges that change a live plan or price go in a "needs owner's OK" list.
- **Do not contact anyone or publish anything.** This is planning only.

## Output
- One ranked table (Doc or Sheet the owner can click and read): rank, wedge, type, what rivals gate it on (with prices and URLs), best search terms (volume / difficulty / CPC, tool and date), the three sub-scores and total, effort label, and existing-page note.
- A "Sources and method" section: each page fetched with its date, each keyword tool call, and any tool disagreement.
- The scoring rubric and the file or script that produced the scores.
- The top 10 with a one-line reason each, plus the first wave to ship.
- A short list of decisions needed from the owner.

## Quality bar
- Every row passes a spot check: open its cited URL and the keyword number matches.
- Every row was checked against existing pages, so no duplicates of live content.
- The same rubric is applied to every row, and the script reproduces the totals.
- The list separates "already built, promote it" from "new build".
- Claims such as "cheapest" or "largest free plan" were tested against the rivals' real numbers, and any correction is stated plainly.

## Anti-patterns
- Ranking by gut feel, or changing the rubric partway through.
- Taking one tool's volume as truth when two tools disagree sharply.
- Treating a missing volume as zero demand, or filling it in.
- Proposing a new page where a live post already ranks.
- Generating hundreds of near-identical pages from a template.
- Listing wedges no rival gates and nobody searches for.
- Promising results. Scores are priorities, not forecasts.
- Using stale competitor prices from memory instead of fetching them.

## Example (short)
For a scheduling product: a free time clock on the free plan (rivals include one on their free tiers, and "free time clock app" has measurable monthly searches) and auto-scheduling at the entry paid tier (rivals gate it on higher tiers) came out as the top two product wedges. Free calculators with easy keywords and big volume ranked next. Figures belong in the table with their sources, not in this skill.

## Related skills
- competitor-attack-plan: plays a rival to attack the company; this skill is a scored feature and search list.
- gtm-plays-brainstorm: picks outbound and signal-based motions; this skill picks product and content wedges.
- product-feature-and-spec-playbook: turns a chosen wedge into a spec after this skill ranks it.
- content-gap-hunter: finds gaps for one keyword; this skill ranks wedges across a whole product.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/wedge-growth-plan/
