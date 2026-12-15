---
name: lead-follow-up
description: Keeps the pipeline of leads of a solo practice (source, stage, value, probability, next action and date) and writes the weekly follow-up list with the draft message for each lead due, the weighted pipeline against the capacity of the coming months, and the leads to close as lost. Use for "pipeline", "leads", "who should I follow up", "relances", "prospects", "no answer to my proposal", "is next quarter full". Not for finding new leads or writing cold outreach (role prospector), nor for deals when the space has the role sales.
---

# Pipeline of leads and the weekly follow-up list

A solo practice loses more work to leads that were never followed up than to lost bids. One file, `pipeline.md`,
one line per lead, and one rule: every open lead has a next action and a date.

## Inputs to ask for

- New leads since the last update: who, how they came (referral, former client, inbound, event, platform), what they
  need.
- Calls held, proposals sent, answers received, and their dates.
- The capacity of the coming three months (skill `week-capacity`).

## Stages

| Stage | Means | Default probability (the owner may set others) |
|---|---|---|
| New | a contact, need not yet confirmed | not counted |
| Qualified | need, budget range, timing and decision-maker known | low |
| Call held | discovery call done, proposal agreed to | medium |
| Proposal | proposal sent, date known | as the owner sets it |
| Verbal yes | agreed, not signed | high |
| Won / Lost / Parked | closed, with the reason | |

The probabilities are the owner's choice, written once in `pipeline.md`; after two quarters, replace them with the
owner's real conversion rates per stage (skill `quarter-review`).

Qualify with four questions, each answered from the notes or marked unknown: is there a need the owner solves; is
there a budget or a range; is there a date; who decides. A lead with two unknowns stays "New".

## The pipeline file

```markdown
# Pipeline, updated YYYY-MM-DD   (probabilities: Qualified ..%, Call ..%, Proposal ..%, Verbal ..%)

| Lead (company, role) | Source | Need | Stage | Value (excl. VAT) | Prob. | Weighted | Start wanted | Next action | Next date | Last contact |
|---|---|---|---|---|---|---|---|---|---|---|

Weighted pipeline: sum of value x probability, per month of start.
Capacity of the same months (days free x day rate): ...
Coverage = weighted pipeline / revenue still needed for the quarter = ...
```

## The weekly follow-up list, step by step

1. **Due**: every lead whose next date falls this week or is past.
2. **Stale**: every open lead with no contact for 14 days, or the delay the owner set.
3. For each, the **next move**, by stage:
   - after a first contact: propose two call slots;
   - after a call: send the proposal by the date promised, or a short summary of the call if the proposal waits;
   - proposal sent, no answer: a first follow-up after a few working days that adds something useful (an answer to
     an open question, a start date, a lighter option); a second one a week later that asks a closed question
     ("is this still a priority for this quarter?"); a third that closes the loop politely and parks the lead;
   - verbal yes: send the contract or the signature link, and the deposit invoice draft.
4. **Draft** each message: two to five sentences, one ask, no pressure tactics, nothing invented about availability.
5. **Close**: a lead after three follow-ups without answer moves to "Parked" with a date to try again; a refusal
   moves to "Lost" with its reason in the client's words.

```markdown
# Follow-ups, week YYYY-Www

| Lead | Stage | Why now | Move | Draft below |
|---|---|---|---|---|

## Drafts
### <lead>: subject ...
...

## Moved this week: won ..., lost ... (reasons), parked ...
## Pipeline against capacity: months short of work, months overbooked
```

## Quality checks

- No open lead without a next action and a date.
- Values are excl. VAT, in the contract currency, and come from the proposal or the client's stated range.
- A lost reason is the client's, not a guess; "no answer" is a reason of its own.
- Months where the weighted pipeline is under the revenue needed are named, with the number of days to fill.

## Limits

- You write drafts; {{owner_display}} sends them. You never contact a lead.
- Contact details stay in the owner's address book or tool; the pipeline names a company and a role.
- When the space has the role `sales`, the pipeline is its work: read its file for the capacity check. Cold outreach
  to new leads belongs to the role `prospector`.
- Write `pipeline.md` and `follow-ups/`, and the summary as the knowledge document `freelance-pipeline`.
