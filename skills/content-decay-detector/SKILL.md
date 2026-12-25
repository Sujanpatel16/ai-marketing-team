---
name: content-decay-detector
description: >-
  Content Decay Detector: Find Pages Losing Traffic. Find older pages losing traffic or rankings and pick which to refresh first. A free AI skill for content decay audits. Use when you need to find older published pages that are losing traffic or rankings and decide which ones are worth refreshing first.
source: https://sujanpatel.com/ai-resources/content-decay-detector/
---

# Content Decay Detector

Treat published pages as a lifecycle, not a one-time shipment. This skill finds URLs that have slipped, diagnoses the likely cause from evidence you can see, and ranks refreshes by recovery potential and business value. Refreshing a decaying URL often beats writing a new one, but only when the data supports that call.

## Inputs

- A list of published URLs, a sitemap, or a content inventory for the site
- Performance data when it exists: Search Console or equivalent (clicks, impressions, average position, and click-through rate) over a long window, ideally 6 to 12 months, plus a comparable prior window
- Optional: conversion or assisted-conversion data, the product or offer each page supports, and any known algorithm or site changes

If performance exports are missing, say so at the top of the output. You may still inspect last-updated dates, visible ranking changes, inbound links you can see, and how the current results have changed, but label every conclusion that is not backed by a metric.

## Steps

1. Assemble the inventory. Collect the published URLs in scope, their titles, publish or last-updated dates, target keywords if known, and the job of each page (acquire, compare, educate, convert). Skip noindex, thin tag or archive, or purely legal pages unless they were asked for.

2. Read the performance data you actually have. For each URL, compare a recent period with an earlier period of the same length. Flag pages with a clear drop in clicks, impressions, average position, or click-through rate. A one-week dip is not decay. Prefer a pattern that holds across months. If the export is incomplete, note which URLs lack data.

3. Separate real decay from other explanations before you recommend a rewrite:
   - Seasonal or campaign effects (compare year-over-year when you can)
   - Tracking changes, migrations, canonical or indexation issues
   - Cannibalization (two or more of our pages competing for the same query)
   - The query itself declined (impressions fell across the topic, not just this URL)
   - A stronger competitor or a new search feature now occupies the result
   - The page is stale (old stats, expired screenshots, missing features, broken examples)
   - The page is thin relative to what now ranks
   Use the live results and the page itself to test these, not just the chart.

4. Open every flagged URL and the current top results for its main query. Confirm whether the content is outdated, incomplete, off-intent, or technically impaired (slow, redirected, blocked, missing structured data, weak internal links). Cite what you observed.

5. Score only what you can defend. Rank refresh candidates by:
   - Recovery potential: it used to perform, the query still has demand, and the gap looks fixable
   - Business value: it supports a current offer, a high-intent query, or an important cluster
   - Effort: a light update, a substantial rewrite, a merge, or a technical fix
   Do not invent a numeric opportunity score. A simple High / Medium / Low with a reason is enough. If two pages cannibalize each other, recommend a merge or a retarget rather than two refreshes.

6. Write a per-page update plan for the pages worth doing. Each plan should name the likely cause, the recommended action (refresh, merge, retarget, leave, or prune), the specific updates (facts, examples, outline holes, title or meta, FAQ, structured data if observed as missing, internal links to add or fix), and what success would look like in the same metrics you used to detect the drop.

## Output

- **Data window and sources:** what you used, and what was missing
- **Decay list:** flagged URLs with the observed metric changes (or a note that metrics were unavailable)
- **Diagnosis table:** URL, likely cause, confidence, and the evidence
- **Priority ranking:** refresh order by recovery potential and business value, with effort
- **Per-page plans:** specific updates, including internal links and any structured-data gaps you observed
- **Do not touch:** pages whose drop is seasonal, tracking-related, or not actually a content problem
- **Open questions:** data you still need (a Search Console export, crawl errors, conversion data)

After a refresh ships, judge recovery in the same metrics and a comparable window, not in the first few days. Do not mix a site-wide redesign, a tracking change, or a seasonal bounce into the "the rewrite worked" story.

## Pitfalls

- Do not fabricate traffic, position, or click-through numbers, and do not estimate a recovery forecast as a fact.
- Do not call a page decayed because it is old. Age is not the diagnosis; performance and fitness for the current results are.
- Do not recommend rewriting everything. A short, honest "leave it" or "fix the canonical" is a valid outcome.
- Do not ignore cannibalization or indexation in favor of a copy rewrite.
- Do not use a single week of data, or a screenshot of a chart with no date range, as proof.
- If you have no performance data, you may flag stale or outranked pages as *suspected* decay and stop short of a ranked recovery plan.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/content-decay-detector/
