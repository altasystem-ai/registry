---
name: appeal-plan
description: Plans a fundraising appeal or a fundraising event for a small association (the case for support, a target built from past results and a gift range chart, the segments and the ask for each, the channels and the calendar, the cost and the cost per unit raised, the follow-up and thanks, the results review), and drafts the appeal messages. Use for "fundraising appeal", "year-end appeal", "donation campaign", "fundraising event", "gala", "charity run", "crowdfunding", "case for support", "appel aux dons", "campagne de dons", "soirée de collecte", "financement participatif". Not for grants (role grants), not for investors (role fundraising), not for the logistics of an event (role events).
---

# The plan of a fundraising appeal or event

An appeal raises money when it asks the right people, for a clear need, at the right time, and thanks them fast.
The plan answers six questions before any message is drafted: why, how much, from whom, how, when, at what cost.

## Inputs to ask for

- The need: what the money will fund, its amount, the date it is needed, whether the board decided it.
- Past appeals and events: amounts raised, donors and gifts by band, cost, response rate if known.
- The donor and member exports (skills `donor-stewardship` and `members-register`) with contact consent.
- The budget available for the appeal and the volunteers who can help.
- From the setup or the texts given: whether a public collection, a raffle, a crowdfunding platform or an event with
  ticket sales needs an authorisation or follows tax rules. Each such point reads "to confirm" until the text is in
  `inbox/`.

## Step 1: the case for support

One page, reused by every message:

```markdown
- **The need**: the problem, for whom, now, with a figure and its source.
- **The answer**: what the association will do, concretely.
- **What a gift does**: two or three amounts tied to real costs from the budget ("this amount pays one week of ...").
- **Why now**: the date, a matching offer the board confirmed, a season.
- **Proof**: last year's results from the activity report.
- **The ask**: the amount or the action, and how to give.
```

Amounts tied to costs come from the budget or a quote; an "equivalence" that cannot be traced is not used.

## Step 2: the target and the gift range chart

Start from evidence: last comparable appeal's total, the number of donors who can be reached, the past response rate
and average gift. A target is the board's decision; the plan shows the reasoning:

```markdown
| Gift band | Gifts needed | Prospects to ask (from past response) | Subtotal | Prospects identified |
|---|---|---|---|---|
| top band | | | | |
| middle | | | | |
| everyone else | | | | |
| Total | | | target | |
```

When the identified prospects do not fill the chart, the target is too high or the prospect list too short: say so
before the launch, not after.

## Step 3: segments and asks

| Segment | Count | Channel | Ask | Message angle |
|---|---|---|---|---|
| Regular donors | | letter or mail | upgrade or a one-off extra | thank first, then the need |
| Last year's donors | | mail | same as last gift or a little more | what their gift did |
| Members not donors | | members' news | a first gift | belonging |
| Lapsed donors | | one mail | come back | news, no guilt |
| Top band | | personal meeting by a board member | a specific amount | the project in detail |

Only people who agreed to be contacted for this purpose are in the list; a doubt goes to the role `privacy` or the lead.

## Step 4: calendar and messages

Work back from the end date: case approved by the board, lists frozen, first message, reminder, last chance, close,
thanks within the delay the board set, results. Each message draft: a subject line, a first sentence about a person
or a fact, the need, the ask in figures, one way to give, a deadline, a signature. At most two reminders to the same
person.

For an event, add: the fundraising moments (ask, auction or pledges as the rules allow), the target per moment, the
follow-up of pledges, and a separate line for ticket income and event costs. The venue, suppliers and run of show go
to the role `events` through the lead.

## Step 5: cost and results

```markdown
| Line | Planned | Actual | Source |
|---|---|---|---|
| Gross raised | | | ledger |
| Direct costs (print, postage, platform fees, venue) | | | ledger |
| Net raised | | | |
| Cost per unit raised (direct costs / gross) | | | |
| Donors (new, returning, upgraded) | | | gifts export |
| Response rate by segment | | | |
```

The review lists what to keep and change. Restricted gifts are reported apart for the treasurer.

## Rules

- No promise of use beyond the board's decision; any surplus rule is stated in the appeal if the board set one.
- No figure, testimonial or matching offer that is not on file.
- Thanks and receipts follow the skill `donor-stewardship`.

## Mistakes to avoid

- A target chosen as a round number with no prospect list behind it.
- One message for everyone.
- An event that raises less than it costs once volunteers' time and direct costs are counted.

## Where it goes

`appeals/<appeal>.md` in the workspace (case, chart, segments, calendar, drafts, results), the dates in `calendar.md`,
and the results summarised in the `donor-stewardship` document.
