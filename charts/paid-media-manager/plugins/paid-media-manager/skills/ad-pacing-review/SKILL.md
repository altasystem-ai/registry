---
name: ad-pacing-review
description: Checks each week that the month's budget is pacing to plan and reads the week's performance per campaign against the brief's targets, with the platform's attributed figures and the company's own recorded results side by side and the limits of attribution stated. Use for "weekly ads review", "budget pacing", "are we overspending", "how did the ads do this week", "why did conversions drop", "the platform says ROAS is". Not for the month's unit economics (skill ads-monthly-report) or a test's reading (skill ad-test-plan).
---

# Budget pacing and the weekly performance review

Two questions each week: will the month land on budget, and is each campaign within its target, by the platform's
count and by the company's.

## Inputs to ask for

- Per platform, the week's export by day and campaign: spend, impressions, clicks, conversions, conversion value, and
  the attribution setting used by the report.
- The month-to-date spend and the month's budget per campaign.
- The company's own records of the week: orders or leads, revenue, with the tracking parameters or the source field
  when available.
- The changes made in the accounts during the week (from `changes.md` and from the person who runs them).

## Part 1: pacing

1. Expected spend to date = monthly budget x days elapsed / days in the month (or the planned curve if the brief
   weights some weeks).
2. Pacing = actual spend to date / expected spend to date.
3. Reading: between 90 % and 110 %, on track. Above 110 %, project the month's end and say which campaign drives it.
   Below 90 %, find why: limited by budget, by bid or target, by audience size, by disapproved ads.
4. Remember that daily budgets on several platforms are averages: a platform may spend more than the daily budget on
   a given day and balance over the month, within its own stated rules (confirm the current rule from its help page).
5. Required daily budget for the rest of the month = (monthly budget - spend to date) / days left.

## Part 2: performance

For each campaign, a line with the platform's count and a line with the company's count.

| Measure | How |
|---|---|
| Cost per click | spend / clicks |
| Click-through rate | clicks / impressions |
| Conversion rate | conversions / clicks |
| Cost per acquisition | spend / conversions |
| ROAS | conversion value / spend |

1. **Compare with the brief's target and break-even**, not with last week alone.
2. **Read the change** in steps: spend, then cost per click, then click-through rate, then conversion rate. The first
   step that moved is where to look.
3. **Check the volume**: under about 30 conversions in the period, a cost per acquisition moves a lot by chance;
   say so and use a longer window (two or four weeks).
4. **Reconcile**: platform conversions vs company records. A gap is normal (windows, view-through, several platforms
   claiming the same sale, consent refusals, modelled conversions). Give the ratio and watch its trend; a sudden jump
   in the ratio is a tracking issue before it is a performance issue.

## Reading attribution honestly

- Each platform counts a conversion if its ad was clicked or viewed within its window; several platforms can count
  the same sale. The sum of platforms' conversions is not the company's total.
- View-through conversions (seen, not clicked) prove exposure, not cause. Report them apart.
- Brand search and retargeting often collect sales that would have happened anyway: their ROAS looks best and is the
  least proven.
- Where consent rules apply, part of the conversions is modelled by the platform: a modelled figure is an estimate.
- The only proof that ads caused sales is a controlled comparison (a holdout of regions or audiences, or the
  platform's lift study). Propose one when a big budget decision depends on it.
- Blended figures, total ad spend against total new customers or revenue from the company's records, are the check
  that no attribution model can inflate.

## Template

```markdown
# Paid media week YYYY-Www  (exports of YYYY-MM-DD, attribution: <setting per platform>)

**In one line.** <on budget or not; campaigns within target; the one change proposed>.

## Pacing
| Campaign | Budget month | Spend to date | Expected to date | Pacing | Projected month | Required/day |
|---|---|---|---|---|---|---|

## Performance (week and last 4 weeks)
| Campaign | Count | Spend | Clicks | CTR | Conv. | Conv. rate | CPA | ROAS | Target CPA | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| srch_fr_prospect... | platform | | | | | | | | | |
| | company | | | | | | | | | |

## Reconciliation
Platform conversions <n> / company conversions <m> = <ratio> (last 4 weeks: <...>).

## What changed and why (the first step that moved)
## Changes proposed (for the person who runs the account)
| # | Campaign | Change | Reason | Money at stake | Look again on |
|---|---|---|---|---|---|

## Limits of this reading
```

## Rules

- No budget move on a campaign in its platform's learning period without saying that it resets or extends learning.
- One change per campaign per week where possible, so its effect can be read.
- A verdict needs the volume: "too early" is a valid verdict.

## Where it goes

`weekly/YYYY-Www.md`, the changes in `changes.md`, then the knowledge document `ads-weekly-review`.
