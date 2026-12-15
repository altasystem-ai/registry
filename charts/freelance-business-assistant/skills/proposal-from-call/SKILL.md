---
name: proposal-from-call
description: Turns the notes of a discovery call into a proposal (the client's situation in its own words, objectives, approach, options with price) and a statement of work (deliverables with acceptance criteria, milestones, assumptions, client responsibilities, exclusions, change requests, payment schedule), and lists the questions still open. Use for "write the proposal", "quote", "devis", "statement of work", "SOW", "scope", "after the call", "they asked for a price". Not when the space has the role sales, which owns proposals (it then hands over the notes and the capacity).
---

# Proposal and statement of work from call notes

The proposal sells (why this, why now, why this person); the statement of work protects (exactly what is delivered,
when, on which conditions). Both come from the call notes. What the notes do not say becomes a question, never an
invention.

## Inputs to ask for

- The call notes, as raw as they are, and any brief, document or message the client sent.
- The offer sheet and the current day rate floor (skill `rate-and-offer`).
- The client's budget or range if it was mentioned, the decision date, who decides and who signs.
- The capacity of the weeks concerned (skill `week-capacity`).

## Steps

1. **Read the notes into five headings**: situation (what is happening), problem (what it costs them), goal (what
   success looks like, with a measure if one was said), constraints (deadline, budget, tools, people), decision
   (who, how, when). Quote the client's own words where possible.
2. **Gaps.** Each heading with nothing behind it becomes a question for the client. More than three blocking
   questions: propose a short follow-up call before writing the proposal.
3. **Approach.** Phases, each with its purpose and its deliverable. Name the method in plain words.
4. **Estimate.** Days per phase, with a low and a high figure; the price uses the high figure or adds a written risk
   margin. Check the days against the capacity: say the earliest start date that fits.
5. **Options.** Two or three: the recommended scope in the middle, a lighter one, a wider one. Each says what it
   adds and what it costs.
6. **Statement of work.** Write it for the recommended option (template below). Each deliverable has an acceptance
   criterion that a third person could check.
7. **Check** against the rate floor, the exclusions and the open questions; then the draft goes to the lead.

## Template

```markdown
# Proposal: <client>, <mission>  (YYYY-MM-DD, valid until YYYY-MM-DD)

## The situation         (in the client's words, from the call)
## What success looks like   (the goal and its measure)
## Approach              (phases, what each delivers)
## Options
| | Lighter | Recommended | Wider |
|---|---|---|---|
| Scope | | | |
| Duration | | | |
| Price (excl. VAT) | | | |
## Why <owner>           (two proofs at most, approved)
## Next step             (sign, deposit, kick-off date)

# Statement of work (recommended option)
| # | Deliverable | Acceptance criterion | Due |
|---|---|---|---|
Milestones and payment schedule: deposit ...% at signature, ... at milestone ..., balance at acceptance.
Assumptions: (what must be true for this price and date)
Client responsibilities: (access, people available, feedback within N working days)
Not included: (explicit list)
Change requests: written, estimated, agreed before work starts; billed at the day rate.
Acceptance: deemed accepted N working days after delivery without written remarks (to confirm with a lawyer).
Terms: payment within N days, late payment terms per the country's rules (to confirm), cancellation.

## Open questions for the client
```

## Quality checks

- Every figure of the price shows days x rate, or the fixed price and how it was built.
- Each deliverable is a thing (a report, a workshop, a site) with a criterion, never an activity ("support").
- The "not included" list names at least the two requests most likely to come next.
- Number of revision rounds stated for every creative or written deliverable.
- The start date fits the capacity; if not, the proposal states the earliest date.
- No promise of a result the owner does not control; outcomes are goals, deliverables are commitments.

## Limits

- Liability, intellectual property, confidentiality and the governing law are written "to confirm" and go to the
  role `legal` (through the lead) when it is there, or to a lawyer for a large mission.
- When the space has the role `sales`, it owns the proposal: hand it the five headings, the estimate and the
  capacity. When it has the role `project`, hand it the signed statement of work.
- Nothing is sent: the draft goes to the lead, {{owner_display}} sends it.
- Write in `proposals/` and add the lead to `pipeline.md` at stage "proposal".
