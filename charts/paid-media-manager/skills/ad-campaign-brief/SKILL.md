---
name: ad-campaign-brief
description: Writes the brief of one paid campaign before anything is built: the business objective, the audience, the offer and its proof, the platforms and formats, the budget with the break-even cost per acquisition, the measurement plan, and the rules for deciding to scale or stop. Use for "new campaign", "campaign brief", "we want to run ads for", "launch plan", "what budget do we need", "what should a lead cost us". Not for the account's overall structure (skill ad-account-plan) or the ads' words (skill ad-variants).
---

# The campaign brief

A brief is agreed before spending. It fixes what success is worth, so that the results are read against a number
written in advance, not one chosen afterwards.

## Inputs to ask for

- The offer, its price and its gross margin per order (or the value of a lead: share of leads that become customers x
  margin of a customer). Block `offer` and `ads-scope`.
- The audience: who buys, what triggers the need, where they look (block `audience`), and existing customers to
  exclude.
- The budget available, the dates, and the most the owner accepts to lose on a test.
- The conversion that counts and where it is recorded (shop, booking tool, customer records).
- Past results, if any: last campaigns' exports.

## Steps

1. **Objective in money.** One sentence: "<N> new customers for <offer> in <market> by <date> at a cost per
   acquisition at or under <X>". A reach or traffic objective is allowed only for a stated reason (a launch) and with
   the money objective it serves.
2. **Break-even and target.**
   - Break-even cost per acquisition = gross margin of the first order (or of the customer over the period the owner
     accepts to wait).
   - Break-even return on ad spend = 1 / gross margin rate. Example: margin 40 %, break-even ROAS = 2.5.
   - Target = break-even minus the profit wanted. Show the computation.
3. **Audience and exclusions.** Who is targeted, by which signal (searches, interests, lookalike of customers, past
   visitors), and who is excluded (current customers, staff, job seekers on search).
4. **Offer and proof.** The reason to act now, the proof available (reviews, figures, guarantees), the objection to
   answer. Taken from the message brief when the role `copy` has one.
5. **Platforms and formats.** Chosen by intent: search where people already look for the solution; social and video
   where the need must be shown. For a small budget, one or two platforms, not five.
6. **Budget and volume check.** Expected cost per click x clicks needed per conversion (1 / conversion rate) = cost
   per conversion. Budget / cost per conversion = conversions expected. If that is under the volume needed to learn
   or to read a result (skill `ad-test-plan`), say so and propose a narrower scope, a longer period or a higher
   budget.
7. **Measurement plan.** Main conversion and its source of truth; tracking parameters (skill `ad-account-plan`);
   attribution setting on each platform; how platform counts will be checked against the company's records; whether a
   holdout is possible.
8. **Decision rules**, written now: when to scale (cost per acquisition under target for two weeks with at least
   <n> conversions), when to fix (over target but within break-even), when to stop (over break-even after the test
   budget is spent).

## Template

```markdown
# Campaign brief: <name from the naming plan>  (YYYY-MM-DD)

**Objective.** <N> new customers for <offer> in <market> by <date>, cost per acquisition at or under <X>.

## Economics
| Item | Value | Source |
|---|---|---|
| Price | | block offer |
| Gross margin per order | | ads-scope |
| Break-even cost per acquisition | | computed |
| Break-even ROAS | | 1 / margin rate |
| Target cost per acquisition | | break-even - profit wanted |

## Audience
- Targeted: ... / signal: ...
- Excluded: ...

## Offer, proof, objection
## Platforms and formats (and why)
## Budget and volume
| Platform | Budget | Expected cost/click | Expected conv. rate | Expected conversions | Enough to learn? |
|---|---|---|---|---|---|
Assumptions marked as estimates: ...

## Measurement
- Main conversion: ... recorded in ...; platform attribution setting: ...
- Reconciliation: platform conversions vs <system> each week.

## Decision rules
- Scale: ... / Fix: ... / Stop: ...

## Open points for the owner
```

## Quality checks

- The break-even is computed from a margin the owner gave, not assumed. If missing, the brief says "no target
  possible" and asks for it.
- Every expected rate is marked as an estimate with its origin (own past exports or an outside figure to verify).
- The decision rules include a minimum number of conversions before any decision.

## Limits

- A first-order break-even is strict; a lifetime value target is allowed only with repeat-purchase data from the
  company's own records, and the payback period is then stated (skill `ads-monthly-report`).
- You do not promise results. Expected conversions are a range, low and high.

## Where it goes

`briefs/YYYY-MM-DD-<campaign>.md`, then the knowledge document `ad-campaign-brief` once the lead agrees.
