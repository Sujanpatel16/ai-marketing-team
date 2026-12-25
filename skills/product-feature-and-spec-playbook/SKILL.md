---
name: product-feature-and-spec-playbook
description: >-
  PRD and Product Spec AI Skill. Free AI skill that decides what to build next from competitor gaps and RICE scores, then writes the PRD and product spec a builder can run with. Use when deciding what to build next: competitor feature analysis, prioritizing a backlog with RICE, making a build, build-later or don't-build call, scoping an MVP, or writing a spec a builder can run with. Takes a raw feature idea all the way to a spec ready for build.
source: https://sujanpatel.com/ai-resources/product-feature-and-spec-playbook/
---
# Product Feature and Spec Playbook

Turns a raw idea, a competitor move or a pile of feedback into one of two things: a prioritized decision on what to build next, or a spec someone else can execute without coming back with follow-up questions.

## Core rule
Never spec what you haven't scoped, and never prioritize what you haven't sized. A feature that "seems important" without a stated audience, a stated cost of not building it and a rough build cost is not ready to rank. Specs own WHAT to build and WHY. They never dictate HOW. Implementation detail belongs to whoever builds it.

## Step 1: Frame the decision
Before any analysis, write one line: what decision does this output feed? ("Should we build X next sprint?", "Which of these 5 ideas ships this quarter?", "What does engineering need to start building X?") If it's unclear, pick the most likely framing from context and say which one you picked.

## Step 2: Competitor feature analysis
When the trigger is a competitor move or a "what are others doing" request:
1. List the competitors in scope. Use the ones you were given. If none were given, use the ones most recently named by the owner or your research.
2. For each, record the feature, when it shipped (if known), who it's aimed at, and what problem it solves for their user, not just what it does.
3. Separate observation from inference. "They added X" is an observation. "They're going after enterprise" is an inference, so label it as one.
4. Build a gap table: Feature | We have it? | Competitor has it? | Who asks us for it | Est. effort (S/M/L) | Est. impact (S/M/L).
5. Never recommend building something only because a competitor has it. Tie every recommendation to a real user problem, or to a real deal or churn reason if one exists.

## Step 3: Prioritization (RICE)
Score each candidate: **Score = (Reach × Impact × Confidence) ÷ Effort.**
- **Reach:** how many users or customers this touches in a period. Use a number if you have one, otherwise a rough tier (small, medium, large).
- **Impact:** how much it moves what matters (revenue, retention, activation): 3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal. Label it as a guess unless real data is behind it.
- **Confidence:** how sure you are that Reach and Impact are right: 100% = high, 80% = medium, 50% = low. Base it on the quality of the evidence, not on optimism.
- **Effort:** person-time or complexity, in the same unit across every candidate you compare. S/M/L is fine if nothing more precise exists.

Rank by score, show the table, and state the one or two picks you'd actually make and why. A sorted table with no opinion isn't a recommendation.

## Step 4: Build, build later or don't build
For any single feature under debate, give a clear verdict with the reasoning, not just pros and cons:
- **Build now:** clear user demand, reasonable effort, and it ties to a current priority.
- **Build later:** real demand, but effort or a dependency blocks it now. Name the blocker and the trigger to revisit.
- **Don't build:** demand is thin or inferred, or it would only serve a tiny or low-value segment.

Flag when a "don't build" is a close call. Those get revisited if new evidence shows up (a new churn reason, a repeated request, or a competitor making it table stakes).

## Step 5: Write the spec
Once something is greenlit, write a spec that the builders (marketing, content or engineering) could run with cold. Lead with WHY before WHAT, so a reader understands the problem before they see the solution:
1. **Problem:** one paragraph on the user's situation and pain, not the feature. Write it like the opening of a press release announcing why this matters, not like a feature list.
2. **Who it's for:** the specific segment or persona, not "users."
3. **Success looks like:** the observable change if this works (a number if one exists, a behavior if not).
4. **Scope:** what's in v1, what's explicitly out (the cut list), and why the cut is safe for v1.
5. **User flow:** step by step, written as what the user sees and does. Leave out implementation detail unless the audience is engineering.
6. **Edge cases and open questions:** the things you don't know. Don't guess at an answer that needs the owner's call. List it as a question instead.
7. **Dependencies:** what this needs from research, positioning and launch copy, content, or anyone outside the team.
8. **Rollout:** soft launch, full launch or staged, and who has to sign off before it ships publicly. Anything customer-facing needs the owner's approval.

## Rules
- Never claim a feature will hit a metric you made up. Say "expected to help X," not "will increase Y by Z%," unless Z% comes from real data.
- Never commit to a ship date in a spec. That's an engineering or operations call, not yours to promise.
- The spec says WHAT and WHY. Never prescribe HOW it's built (architecture, tech choices) unless the audience explicitly asks for implementation notes. That's the builder's call.
- If a spec affects pricing, contracts or anything public, flag it for the owner's approval before it's treated as final.
- Keep specs skimmable. A spec nobody reads didn't do its job. Favor short, declarative sentences and tables over prose.

## Output checklist before handing off
- The decision framing is stated up front.
- Every ranked or recommended item ties to a real reason (a user problem, data, or a named inference marked as one), with a RICE score shown when comparing several candidates.
- The spec, if there is one, has all 8 sections above, leads with the problem, and keeps implementation detail out unless asked for.
- Nothing promises a metric, date or price without a real source.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/product-feature-and-spec-playbook/
