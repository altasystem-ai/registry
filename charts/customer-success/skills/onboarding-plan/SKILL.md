---
name: onboarding-plan
description: Writes the onboarding plan of a new customer, from the goal they stated during the sale to a first value milestone, with steps, owners on both sides, dates and 30/60/90-day checkpoints. Use for "new customer", "kickoff", "onboarding plan", "they just signed", "get them started". Not for an existing customer's yearly review (skill account-review) nor for a stalled account (skill churn-save).
---

# An onboarding plan

The first 90 days decide most renewals. The plan has one job: bring the customer to a first measurable result they
care about (the first value milestone) as fast as possible, then make that result a habit.

## Inputs to ask for

1. What was sold (plan, seats, options) and the start date.
2. The customer's goal in their own words, as said during the sale (ask the sales agent if present). If there is
   none, the first step of the plan is to get one at kickoff.
3. Contacts: the sponsor (who signed), the champion (who will use it daily), the users; on the company's side, who
   runs the onboarding.
4. Constraints: data to import, integrations, training, holidays, a date the customer must hit.

## Steps

1. Turn the goal into a **success criterion**: one figure, one date ("invoice 40 clients through the tool by 31 March",
   not "be more efficient").
2. Define the **first value milestone** (time to first value): the smallest result that proves the goal is reachable.
   Aim for 14 days for a simple product, 30 for one with setup, never more than 45.
3. List the steps backwards from the milestone: access, setup, data, training, first real use. Each step has an owner
   (a name, on one side or the other) and a date.
4. Set the **30/60/90 checkpoints**: 30 days, milestone reached and first users active; 60 days, usage spread to the
   planned users; 90 days, the success criterion measured, the account handed to steady care.
5. Write the risks: no champion, sponsor absent from kickoff, data not ready, more than 2 weeks of silence.
6. Draft the kickoff message and agenda in `drafts/`, for the owner to send.

## Template

```markdown
# Onboarding: <customer>   (start YYYY-MM-DD)

Goal (customer's words): "..."
Success criterion: <figure> by <date>
First value milestone: <result> by <date>   (day N)

| # | Step | Owner (side) | Due | Done |
|---|---|---|---|---|
| 1 | Kickoff: confirm goal, roles, dates | ... (us) + sponsor | D+3 | |
| 2 | Access and setup | ... | D+7 | |

## Checkpoints
- Day 30: <expected state>. Measured: ...
- Day 60: ...
- Day 90: success criterion measured; handover to steady care.

## Risks
- ...

## Contacts
Sponsor: ... / Champion: ... / Our side: ...
```

## Rules

- No step without an owner and a date. "Customer" is not an owner: name the person.
- Kickoff within 5 working days of signature; the sponsor attends, or the plan says it is a risk.
- More than 10 working days without progress on a step: flag it to the lead the same week.
- Milestone missed by more than 2 weeks: the account goes amber in the health score.

## Mistakes to avoid

- A feature tour instead of a path to the customer's goal.
- Training everyone before anyone has used it for real work.
- Closing onboarding at "setup done" rather than at the milestone reached.

## Where it goes

`onboarding/<customer>.md` in the workspace, a section in `accounts.md`, and a knowledge document of kind
`onboarding-plan` (`knowledge_write`, `about` the customer), superseded at each checkpoint update.
