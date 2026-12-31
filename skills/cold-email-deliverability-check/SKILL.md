---
name: cold-email-deliverability-check
description: >-
  Set Up Cold Email So It Lands in the Inbox, Not Spam. Step-by-step cold email deliverability check covering warm-up rules, low daily limits, MX-split lists, <2% bounce verification, and inbox rotation. Use before launching or troubleshooting a cold email campaign to make sure emails land in the primary inbox instead of spam. Enforces Sujan Patel's deliverability playbook: secondary sending domains, SPF/DKIM/DMARC checks, 3-4 week warm-up (no cold sending during warm-up), low sending limits in weeks 5-10, Mailshake-bought mailbox 3-10/day rules, rotating mailboxes with a unified inbox, MX-split lists (Google, Microsoft, enterprise gateways, personal/info@), ultra-short no-signature copy...
source: https://sujanpatel.com/ai-resources/cold-email-deliverability-check/
---

# Cold Email Deliverability Check

This skill audits your cold email domains, mailboxes, warm-up schedule, list hygiene, and copy before you hit send—so your emails land in the primary inbox instead of burning your domain.

## Inputs
- Sending domain(s) and mailbox count (and whether mailboxes are fresh Google/Microsoft accounts or pre-configured Mailshake-bought mailboxes)
- Current age of each mailbox and daily sending volume
- DNS status (SPF, DKIM, DMARC, custom tracking domain if any)
- Lead list sample or summary (total contacts, bounce history, whether MX lookup and two-step verification have been run)
- Sample email copy (including links, images, and signature)

## Steps
1. **Check domain and DNS fundamentals.** Confirm cold email never runs from your main corporate domain—use secondary domains with valid SPF, DKIM, and DMARC records. Flag open tracking pixels or excessive links (turn off open tracking and strip unnecessary links to protect inbox placement).
2. **Audit warm-up and sending limits (Sujan's standing rules).**
   - **Standard fresh mailboxes:** Warm up for **3 to 4 full weeks** before sending a single cold email. **Never cold send while warm-up is still ramping.**
   - **Weeks 5 to 10:** Keep daily cold sending limits **low** while scaling gradually—low sending limits matter more than warm-up alone.
   - **Mailshake-bought mailboxes:** Usually do not need separate warm-up; they perform better at **3 to 10 emails per day** per mailbox.
   - **Architecture:** Rotate low volume across multiple mailboxes feeding into a **unified inbox**, and A/B test warm-up on/off rather than assuming one setting fits every inbox forever.
3. **Check inbox health and warm reserve.** Flag any mailbox showing sudden reply-rate drops, spam placement, or bounce spikes. **Replace weak or burned inboxes from a warm reserve instead of trying to revive them.**
4. **Verify list hygiene and MX splitting.**
   - Require **two-step email verification including catch-alls** before any list is loaded.
   - Enforce a strict **<2% bounce ceiling** (pause immediately if bounces approach 2%).
   - **Split every new campaign list by MX provider:** Google Workspace, Microsoft 365, enterprise gateways (Mimecast, Barracuda, Proofpoint), and personal/role addresses (`info@`, `sales@`).
5. **Run the copy & Microsoft-safe check.** Keep emails plain text, short, and conversational with zero heavy HTML or attachments. For the **Microsoft 365 MX segment**, enforce **ultra-short, no-signature copy** (no links, no images, no bulky footer) to pass Microsoft's stricter filters.
6. **Output a clear Go / Fix-First scorecard.** Give a plain-English pass/fail checklist with the exact fixes to complete before launching. Never change DNS records, mailbox settings, or live campaigns without human approval.

## Output
- **Deliverability Readiness Score:** Go / Hold (Fix First)
- **Domain & DNS checklist:** SPF, DKIM, DMARC, tracking-pixel check
- **Warm-up & volume schedule:** exact daily limits by mailbox type and age (weeks 1–4 warm-up, weeks 5–10 low volume, or 3–10/day for Mailshake-bought mailboxes)
- **List hygiene & MX-split plan:** verification status, <2% bounce guardrail, 4 MX buckets
- **Copy risk flags:** specific spam triggers, links, and Microsoft ultra-short no-signature check

## Checks
- Zero cold sending allowed during the 3–4 week warm-up ramp.
- Bounce ceiling strictly <2% with two-step catch-all verification required.
- MX-split explicitly covers Google, Microsoft (ultra-short, no signature), enterprise gateways (Mimecast/Barracuda), and personal/role addresses.
- Burned inboxes are retired and swapped from a warm reserve—never "rehabbed" on live campaigns.

## Anti-patterns
- Sending 100+ cold emails a day from a brand-new inbox or your primary company domain.
- Cold sending while warm-up is still ramping in weeks 1 to 4.
- Blasting one unverified list across Google, Microsoft, and Mimecast with the same HTML-heavy signature.
- Trying to nurse a burned inbox back to health while losing real prospects to spam.

## Free giveaway: The 7-Point Pre-Send Deliverability Checklist

- [ ] Secondary sending domain with passing SPF, DKIM, and DMARC
- [ ] Open tracking OFF; plain-text email with zero attachments
- [ ] Fresh mailboxes warmed 3–4 weeks (zero cold sends during ramp); low limits in weeks 5–10
- [ ] Mailshake-bought mailboxes capped at 3–10 emails/day
- [ ] Multiple rotating mailboxes connected to one unified inbox + warm reserve on standby
- [ ] Two-step email verification (including catch-alls) — bounces strictly **<2%**
- [ ] List split by MX (Google / Microsoft / Mimecast-Barracuda / personal-role) with ultra-short, no-signature copy for Microsoft

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/cold-email-deliverability-check/

Brought to you by Mailshake (https://mailshake.com)
