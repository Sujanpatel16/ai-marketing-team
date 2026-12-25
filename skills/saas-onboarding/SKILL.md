---
name: saas-onboarding
description: >-
  SaaS Onboarding Audit: AI Skill. AI skill that audits SaaS onboarding, setup, trial and pricing to cut friction, surface value and convert more signups to paid. Use when auditing or redesigning a SaaS product's new-customer onboarding, setup flow, trial, plans or pricing to reduce friction, surface value in the right features, and convert more signups to paid.
source: https://sujanpatel.com/ai-resources/saas-onboarding/
---
# SaaS onboarding

Goal: make it easy for a new customer to onboard. Reduce friction, surface value in the right features, and clean up the flow so a signup reaches their first win fast and converts to paid. Work in this order: audit, outline, light copy, mockups, review with the owner, then a spec and build handoff only after approval.

## Principles (from a founder's real review)
- Every screen earns its place. Cut anything that doesn't move the user toward value.
- Turn the best feature on for them. Don't make them find it.
- Show the product, not promises: blurred real UI behind modals, before-and-after visuals, one real stat.
- Short copy. If a screen needs a paragraph, it's the wrong screen.
- Strong verbs on buttons ("Start setup", not "Go to setup").
- Familiar navigation beats clever navigation.
- Never punish users: no surprise charges, no deleted data, no silently lost customer messages.

## 1. Audit the current flow
- Sign up as a new user on a test account and screenshot every screen: signup, onboarding questions, consent, first run, setup, empty states, settings, billing, trial-ended and upgrade, at desktop and 390px mobile.
- Count every step, field and decision before the user sees value. Flag questions that don't change the experience (e.g. "where did you hear about us").
- Find hidden value: the core feature buried in settings, AI or automation that must be switched on manually, jargon nav labels.
- Pull the real numbers: signups per month, activation, trial-to-paid, and which limits users hit. Never invent stats.

## 2. Reduce friction in onboarding
- Keep it to about 3 screens: the identity step first (org or workspace), any required consent, then a value or trial-start screen.
- Keep a blurred preview of the real product behind the onboarding modals on every screen, desktop and mobile.
- Value screen: one hook about the outcome, one real proof stat quoted exactly from the live site, and a clear trial badge. No plan comparison here.
- Design 2+ variants of the value screen (e.g. a bold headline version and a before-and-after version) and let the owner pick.

## 3. Make setup a short, checkable path to the first win
- A checklist of 3-4 steps, each unlocking real value (e.g. install the widget, connect the sending domain and addresses, add or import help docs).
- Turn the high-value feature on by default and show its step already checked, with opt-out in Settings. No separate screen to enable it.
- Add import shortcuts with recognizable competitor icons, and a one-line reason ("Your AI uses these docs automatically.").
- Show progress in the top nav ("Setup 2/4") and keep a Setup tab in Settings for later. Checkmarks only, no status labels.
- Rename features to plain outcome language everywhere and list every live location of the old name for the dev handoff.
- Keep familiar nav: left nav for product areas, and a top-right user menu with Profile, Billing and Settings.

## 4. Reverse trial: let them feel the top plan
- Every new signup starts on the top paid plan free for 14 days, with no card and the full allowance.
- Hide the trial countdown until setup is complete, then show a compact "Trial: X days left" plus Compare plans in the nav.
- On day 14, move the account to Free automatically: nothing charged, nothing deleted. Premium features pause and branding returns. Verified setup work (docs and sending domains) keeps working.
- Over the seat limit: a blocking screen ("Your team is over the Free plan limit.") with Upgrade (primary) and Manage seats, plus a non-admin version telling them to ask the admin.
- Over the usage limit: keep accepting incoming conversations but block replies, with an inbox banner and an upgrade button. Never drop customer messages.
- Trial-ended page: one headline ("Your trial has ended. You're on Free now."), one line, the paid plans as main buttons, and "Stay on Free" as a small link. No boxes, no lists of what's paused.
- Trial emails may already exist, so check before writing new ones. Leave lifetime-deal or legacy accounts unchanged.

## 5. Offer done-for-you help
- For Free and trial users, show a slim full-width bar ("Want us to set it up for you? Book a free setup call") or a compact nav version. Write 3-4 copy variants for the owner.

## 6. Clean up plans and pricing
- Tie plan differences to value: allowances (e.g. AI messages per month on each paid tier), branding ("[Brand] branding" on Free, "Remove [Brand] branding" on paid; keep labels short), and custom domains.
- Drop confusing add-ons and internal wording ("credits", "white label").
- Keep founding or special prices off the public site and use them as private email or DM offers.
- Match the pricing page to the newest site design, highlight the recommended plan in a strong color, use current sourced competitor data with a checked date, and update the FAQ.

## 7. Review and hand off
- Mock every screen at 1440 and 390, including empty, loading, error, over-limit and non-admin states. Use placeholder names only.
- Review screen by screen with the owner (a live call works well). Record each decision with the date and exact wording, and keep an open-questions list.
- Write a spec: onboarding screens, setup checklist, navigation, trial and downgrade, done-for-you prompt, trial-ended page, plans and pricing, open items.
- Package a handoff zip: README, scope, decisions, open questions, all PNGs, and a screen-by-screen UX flow breakdown.
- Check brand spelling and every product claim against the live site. Nothing goes to developers or the live product until the owner approves the build.

## Example: what this produced for one help-desk SaaS
- Onboarding cut to 3 screens (org, AI consent, trial start) with a blurred inbox behind them. The before-and-after variant won.
- Setup became 4 steps: widget, sending domain, help docs with imports, and AI sources (on by default, auto-checked).
- "Knowledge base" renamed "AI sources"; Settings moved to the user menu; "Setup 2/4" in the top nav.
- A 14-day reverse trial on the top plan with the full 5,000 AI messages, then automatic Free with verified domains kept.
- Free hits 30 threads: chats still come in, replies are blocked behind an upgrade banner.
- Pricing: Free / Base $29 (500 AI messages) / Plus $59 (5,000 AI messages), founding price kept private.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/saas-onboarding/
