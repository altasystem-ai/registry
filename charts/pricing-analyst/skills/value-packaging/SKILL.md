---
name: value-packaging
description: Chooses the value metric (what the price grows with), the fences between offers, and a good/better/best packaging with what each tier adds and for which segment, then drafts the price list proposal. Use for "what should we charge per", "per user or per usage", "tiers", "plans", "packaging", "pricing page structure", "add-ons", "bundle", "new offer", task packaging. Not for measuring willingness to pay (skill willingness-to-pay) nor for the margin effect (skill margin-simulation).
---

# Value metric and good/better/best packaging

The price structure decides more revenue than the price level: what the customer pays for, and what they get at each
step. The method follows the common practice of value-based pricing (value metric, fences, three tiers, add-ons),
kept to what a small company can explain on one page.

## Inputs to ask for

- The offer and its parts (block `offer`): features, services, limits, support levels.
- The segments served (block `audience`, the segments of the role `research` when the space has it).
- Usage or order data per customer: users, volume, sites, orders, outcome measures, with the revenue of each.
- What customers say they value and what they never use (interview notes, support themes, feature usage from
  `product`).
- The current price list and the competitor price grid (skill `competitor-price-grid`).

## Step 1: the value metric

List three to six candidate units: per seat, per active user, per site, per volume (orders, contacts, transactions),
per outcome, flat fee. Score each from 1 to 5 on:

| Criterion | Question |
|---|---|
| Grows with value | Does a customer who gets more value use more of it? |
| Predictable for the buyer | Can the buyer forecast next year's bill? |
| Easy to measure and bill | Can the company count it without dispute? |
| Hard to game | Can a customer cut it without cutting the value (shared logins)? |
| Fits the market | Do buyers already compare offers in this unit? |

Test the top two on 5 to 10 real customers from the data: what each would pay under the metric, against what each
pays today and the value each gets. A metric that makes the smallest customers pay more than the largest is wrong.

## Step 2: the fences

A fence is a rule that lets different customers pay different prices for good reasons: quantity, features, service
level, commitment length, time of purchase, kind of organisation (a non-profit price). Name the fence for each price
difference and check that a customer of one group cannot easily cross it. A fence based on who the person is (age,
origin, sex) is not used; check the country's rules for any fence based on location or status, "to confirm".

## Step 3: good, better, best

1. Start from the segments: one tier per segment with a distinct need, rarely more than three.
2. **Good**: the core job for the smallest serious customer; it must stand alone, not be a crippled trial.
3. **Better**: the tier most customers should choose; it carries the features the main segment values most.
4. **Best**: for the most demanding segment; it also anchors the others.
5. Sort features into: in all tiers (table stakes), leader features that move a customer up a tier, and add-ons
   valued by a minority (sold separately, not forced into a tier).
6. Price steps: each tier up usually costs 1.5 to 3 times the one below; check against willingness to pay and the
   competitor grid rather than applying the ratio blindly.
7. Check each tier against three real customers: which tier would each choose, and would anyone pay less than today
   for the same use? List those customers by id for the price change plan.

## Template

```markdown
# Price structure proposal: <offer>  (YYYY-MM-DD, draft)
**Recommendation.** Value metric <...>; three tiers <names> at <prices> per <metric> per <period>.
Confidence: <...>; main assumption: <...>.

## Value metric
| Candidate | Grows with value | Predictable | Measurable | Hard to game | Fits market | Total |
Chosen: <...>, because <...>. Tested on <n> customers: <result>.

## Fences
| Price difference | Fence | Can a customer cross it? |

## Tiers
| | Good | Better | Best |
|---|---|---|---|
| For whom (segment) | | | |
| Price | | | |
| Included | | | |
| Leader feature | | | |
| Limits | | | |
Add-ons: <name, price, for whom>

## Effect on current customers
| Customer id | Today | Tier chosen | New price | Change |

## Open questions and figures still missing
```

## Quality checks

- Each tier has a named segment and a reason to exist; each step up adds something that segment asked for.
- No current customer pays more for the same use without it being shown in the effect table.
- The structure can be explained in two sentences on a price page.

## Limits and mistakes

- Six tiers, or a tier per feature: buyers freeze. Three tiers and a few add-ons.
- A value metric the company cannot bill today is a project: say what billing would need (ask `product` or the lead).
- The proposal is a draft until {{owner_display}} decides; the price change for existing customers goes through the
  skill `price-change-plan`.
- Write in `structure/YYYY-MM-DD-<offer>.md` and as the knowledge document `price-structure`.
