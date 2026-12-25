---
name: action-notes-from-meetings
description: >-
  Turn Messy Meeting Notes Into Clear Next Steps. Convert raw meeting notes or call transcripts into a clean 1-page summary of decisions made, dated action items with owners, and open questions.
source: https://sujanpatel.com/ai-resources/action-notes-from-meetings/
metadata:
  category: Sales
---
# Turn Messy Meeting Notes Into Clear Next Steps

## What this skill does

Most meeting recaps either ramble for two pages (so nobody reads them) or leave out who actually owns the next step (so nothing gets done). This skill strips out small talk and turns raw notes into a tight, scannable action brief that keeps deals and projects moving.

## Inputs

- Raw meeting notes, bullet fragments, or a call transcript
- Attendee names and roles (if not obvious from the notes)
- Today's date (so relative dates like "next Tuesday" turn into exact calendar dates)

## Steps

1. **Separate decisions from discussion.** Pull out only what was actually agreed upon—skip the back-and-forth that led there.
2. **Extract every action item with 3 required fields.** Every task must have: **Owner** (one person, never "team"), **Exact Action** (verb + concrete deliverable), and **Due Date** (exact date, or flagged `[Need date]` if none was stated).
3. **List open questions and blockers.** Capture anything the group parked, could not answer, or needs from someone who was not in the room.
4. **Flag missing owners or vague promises.** If the transcript says "we should probably send the deck soon," call it out explicitly so the human can assign an owner before sending the recap.
5. **Draft a 5-line shareable recap.** Format the output so it can be pasted straight into a follow-up email or Slack message—always stopping for human review before anything is sent.

## Output

- **Meeting snapshot:** 2-sentence summary of why we met and the main outcome
- **Decisions made:** bullet list of final calls
- **Action items table:** Owner | Action | Due Date | Status
- **Open questions / blockers:** items still needing an answer
- **Optional short follow-up email draft** (held for human approval before sending)

## Checks

- Every action item has one named owner—never "we" or "everyone."
- Every relative date ("Friday," "next week") is converted to an exact calendar date.
- Zero invented commitments—if it was not agreed on the call, it goes under Open Questions, not Decisions.
- Human reviews before sending to a client or team channel.

## Anti-patterns

- Sending a 900-word AI transcript summary that buries the two things the client actually needs to do.
- Listing tasks with no owner or due date.
- Auto-sending meeting recaps to prospects without reading them first.

## Free giveaway: The 4-Block Meeting Recap Template

```markdown
**Meeting:** [Topic] — [Date]
**Bottom line:** [1-2 sentences on the outcome]

**Decisions made:**
- [Decision 1]

**Next steps:**
- [Owner] — [Specific deliverable] — Due [Date]

**Open questions:**
- [Question + who needs to answer it]
```

## Short example

A founder pastes a 35-minute sales call transcript. Instead of a wall of text, the skill outputs 2 decisions (30-day pilot approved, security questionnaire required), 3 dated action items (Founder sends pilot order form by Dec 22; Buyer forwards security form by Dec 23; Kickoff booked for Jan 4), and 1 open question (whether billing starts Jan 4 or Feb 1).

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/action-notes-from-meetings/
