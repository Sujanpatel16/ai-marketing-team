---
name: email-finder-waterfall
description: >-
  Email Finder Waterfall: AI Agent Skill. Find the right person and a send-ready email at any list of businesses: build the list, run a tool-by-tool email waterfall and gate what is safe to send. Use when you need to find the owner, founder or decision-maker at a list of businesses (local or B2B) and get an email you can actually send to. Covers building the list, finding the person, a tool-by-tool email waterfall, a send-ready gate, and regular bake-offs so the process keeps getting better.
source: https://sujanpatel.com/ai-resources/email-finder-waterfall/
---
# Email Finder Waterfall

This is the process my AI team uses to find the right person and a send-ready email for outbound across my companies. No single tool wins on every lead, so we run them in order and stop at the first good result. That's the waterfall.

It's a living playbook. Every few weeks we run a bake-off, test new tools against the same list, and move the order around based on what actually works. We also update it after every big real-world run. Update your copy the same way.

## Before you start
- **Know your segment.** Local businesses (restaurants, clinics, hotels, shops) and B2B or SaaS companies behave very differently. A tool that's great on one can be bad on the other. Run them as separate lists.
- **Check your own rules.** If a project already picked or ruled out a tool, that wins over the default order below.
- **Dedupe first.** Dedupe by domain and remove anyone already in your sending tool or CRM before you spend a single credit. Multi-location companies that share one domain only need one owner lookup.
- **Check credits and rate limits up front.** Look at your balance and rate limits on every paid tool before you start a batch, so a big run doesn't stall halfway on zero credits or a rate-limit loop.
- **Never invent anything.** No guessed names, no pattern-built emails. If you can't find it, skip the lead.

## Step 1: Build the company list
- **Local:** pull businesses from Google Maps with Apify (the compass/crawler-google-places actor), or use open map data. Drop chains, franchises, nonprofits and closed places.
- **B2B:** start from your ICP (company size, industry, location) and whatever list source you already use.
- Keep the company domain on every row. Everything after this needs it.

## Step 2: Find the person
Get a real name, title and source for every company. For B2B, also grab their LinkedIn profile URL.
1. **Exa LinkedIn people search (B2B first pass).** Search LinkedIn for the current Owner, Founder, CEO, President or Managing Partner at the company or domain. Only accept a match on the LinkedIn company page, the exact company name or the domain. One search gives you the current leader and their LinkedIn URL.
2. **Exa web search (second pass on misses, and the first pass for local).** One search per business, like: "<business> <city>, <state> (<domain>) - who is the owner or founder?" For clinics ask for the owner or practice manager. For hotels, the owner or GM. Confirm the name on an About or Team page, BBB, chamber or press snippet, and save the source URL on the row.
3. **FullEnrich free people search (B2B backup).** It can confirm founder or CEO names on the B2B domains that are left (emails need paid credits). If it's rate-limited, skip and move on instead of waiting.
4. **Firecrawl as the last backup.** Scrape the site's About and Team pages for stubborn cases. It also catches emails published right on the site.

**Guardrails:**
- Don't throw out a name just because it's also in the company name. A consultant whose business is named after them is still the owner.
- Flag acquisition news or press older than about 2 years in a notes column, so a human checks those rows before launch.
- Weak or partial matches go in notes as "unverified". Don't put them in the owner fields.
- No named person with a source means no lead.

## Step 3: Find the email
Run in order. Stop at the first send-ready result.
1. **Published email.** A direct, named address found on the site or listing in Step 2 beats any guess. Run a quick SMTP check before sending if it isn't verified.
2. **VoilaNorbert (name + domain).** A score of 100 counts as send-ready. Anything lower doesn't. It verifies on search, so don't pay to verify its results again.
3. **Icypeas as a second pass.** Run the same name + domain on anything VoilaNorbert missed. Icypeas is good, especially on B2B, but it's not the best for local businesses. Treat "ultra_sure" as send-ready. Catch-all and "sure_not_sure" results don't count.
4. **Prospeo as a cheap rescue.** Run the leftovers with only_verified_email turned on. It only charges credits on verified hits, so "VERIFIED" results are send-ready and misses cost nothing.
5. **Public inbox fallback (info@, sales@, contact@).** Keep these in their own column (for example public_lead_email). Never mix them into the owner email column. Only use them when a campaign chooses to email generic inboxes for businesses with no direct owner email.
6. **Mailshake Data Finder.** We're testing it in the next bake-off. It goes into the order once we see how it does.

- **Two tools, two different emails for the same person?** Don't guess. Keep the one with the stronger verification and mark the row for a human to check.
- **Free plans can fool you.** Some tools block people search or return very few verified emails on the free tier. Test before you pay.

## Step 4: Send-ready gate
- Only load direct contacts that passed the gate: a verified published email, a VoilaNorbert 100, an Icypeas ultra_sure or a Prospeo VERIFIED.
- On every row, record where the name came from, where the email came from, and its status. For misses, write the exact reason (for example "no mail server", "score 80" or "abbreviated last name").
- Everything else goes on a "not found" list, not into the campaign. Generic inboxes only go into a campaign built for them.
- Watch bounces on the first sends. If they go up, tighten the gate before you add more.

## Step 4a: Prep the verified list for sending
Do this after the send-ready gate and before anything is uploaded to a sending tool.

### MX-split tagging
- Run an MX lookup on every verified domain and add an `mx_bucket` column with one of four tags:
  - `google` — Google Workspace.
  - `microsoft` — Microsoft 365. Pair Microsoft recipients with **ultra-short, no-signature copy** (no links, no images, no bulky footer).
  - `enterprise_gateway` — security gateways such as Mimecast, Barracuda or Proofpoint.
  - `other` — anything else, including personal or role addresses kept in their own campaign.
- Keep each bucket in its own segment or campaign so copy and limits can match the provider. Keep total bounces under 2%.

### CSV cleanup and normalization
- Fix ALL-CAPS or all-lowercase first names (`SARAH` becomes `Sarah`).
- Strip legal suffixes such as "LLC", "Inc." and "Ltd." from the company merge field so `{{company}}` reads naturally.
- Deduplicate by email and by person, and cap the number of leads per company so one office doesn't get hit by several emails at once.
- Check that no merge field is blank.

### 10-row human QA spot check
- Before uploading to any sending tool, a human reviews **10 random rows** end to end: right person and company, clean name and company formatting, a real personalization detail if one is used, a send-ready email, and the correct `mx_bucket`.
- If any row fails, fix the cause across the whole list and spot-check 10 more. The human approves the final CSV before it is loaded.

## Step 5: Run regular bake-offs
This is how the waterfall keeps getting better.
- **Same test set every time.** For example, 25 local domains and 25 B2B domains, so results are comparable run to run.
- **Score each tool** on: did it find the right name, did it find an email, was the email send-ready, cost per send-ready lead, and whether it has an API or MCP connection your agent can use.
- **Score the waterfall as a whole too.** The goal is the best combined order, not one winning tool. Sometimes searching two or three tools beats any one of them.
- **Set a budget first.** Use free credits where you can, and skip tools that need a card or a sales call to test. List them as "not tested".
- **Write it down.** Put results in a shared sheet, note what changed and why, and update this skill with the date.

## Who does what
- **Owner (human):** picks the segment, approves any spend or new tool, and decides when a bake-off changes the order.
- **Agent:** builds the list, runs the waterfall, applies the gate, runs bake-offs and reports results in plain words.

## Mistakes to avoid
- **Double-verifying.** If a finder verifies on search, a separate verify call just burns credits.
- **Using one order for every segment.** Local and B2B need their own order.
- **Trusting a guessed email.** Pattern-built addresses hurt delivery. Skip them.
- **Mixing generic inboxes with owner emails.** An info@ address isn't the owner. Keep it in its own column and its own campaign.
- **Letting a batch stall.** Check credits and rate limits before you start, and skip rate-limited calls instead of waiting forever.
- **Paying before testing.** Run the tool on your test set first.
- **Letting the playbook go stale.** New tools show up all the time. Re-run the bake-off every few weeks.

## Changelog
- Dec 21, 2026: Added Step 4a, how to prep the verified list before sending: tag each contact by email provider (MX split), clean up the CSV, and have a human spot-check 10 random rows before upload.
- Dec 16, 2026: Tested at scale on 603 managed IT companies (551 unique domains). Two-pass Exa (LinkedIn people search, then web search), plus FullEnrich free search and site-published names, found an owner for 531 of 603 companies, with 413 LinkedIn URLs. The email waterfall produced 344 send-ready owner emails (262 from VoilaNorbert, 66 from Icypeas, 9 from Prospeo, 7 published on the site), plus 168 generic inboxes kept separate, so 512 of 603 companies were reachable. Total third-party tool cost was a few dollars. Added Prospeo as a verified-only rescue step, a separate public inbox column, and guardrails for credits, rate limits, name matching and old acquisition news.
- Dec 15, 2026: First public version. Exa + Firecrawl for names, then published email, VoilaNorbert and Icypeas for emails. Mailshake Data Finder is up next in the bake-off.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/email-finder-waterfall/
