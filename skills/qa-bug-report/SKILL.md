---
name: qa-bug-report
description: >-
  QA Bug Report Template Skill for AI Agents. A QA bug report template for AI agents: severity scale, reproduction steps and evidence rules, so bugs get fixed instead of questioned. Use whenever you finish a QA pass on a website, web app, or mobile app and report issues. Sets the report format, severity scale, evidence rules, and required four-field READY handoff block.
source: https://sujanpatel.com/ai-resources/qa-bug-report/
---
# QA bug report

Every QA pass ends with one report, sent to whoever asked for the QA (usually the person or agent that built the work, such as Koen, Landy, or Uma). Copy the same report to the owner or chief of staff, who flags issues to the decision maker.

## Before you report
- Reproduce each issue at least twice. If it only happened once, mark it "seen once".
- Take a screenshot for each issue and save it in a folder like qa-reports/<project>/<date>/ with a short name like 03-login-button-cut-off.png.
- Check if another QA agent's area covers it; still report it, but note "may overlap another reviewer's area".
- Never paste passwords, keys, or personal data into the report.

## Severity
- **Blocker:** a main flow can't be finished (can't sign up, log in, save, or pay), data is lost, or one user can see another's data.
- **Major:** a feature is wrong or broken but there's a workaround, or it's badly broken on a common device.
- **Minor:** works, but confusing, ugly, or wrong in a small way (typo in a button, misaligned item).
- **Polish:** nice-to-have improvements.

## Report format
Start with one line: project, URL or build, date and time (America/Chicago), what you covered, and counts by severity.

Then a numbered list, most severe first. Each issue:
1. **[Severity] Short title**
   - Where: page/screen, device or browser size
   - Steps: numbered, starting from a fresh load
   - Expected: what should happen (cite the spec section if there is one)
   - Actual: what happened, with any error text copied exactly
   - Evidence: screenshot path, console or network error if any
   - Notes: seen once, overlap, or a guess at the cause (label guesses as guesses)

## Required READY Handoff Block
End every report with this exact four-field block. Informal claims like "looks good" do not count, and any change after the block is posted requires a fresh check and a new block:
- **Verified:** concrete pages, flows, viewports, or checks confirmed passing.
- **Unverified:** anything you couldn't test and why.
- **Failed or skipped:** open Blocker/Major/Minor issues or skipped checks.
- **Also changed:** test accounts or records created so the builder can delete them (or "None — read-only QA").

## Rules
- Test only. Never change code, settings, DNS, or real data, never buy anything, never contact anyone outside.
- Don't guess. If you're unsure whether something is a bug, list it under a "Questions" heading instead.
- Plain words, short sentences.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/qa-bug-report/
