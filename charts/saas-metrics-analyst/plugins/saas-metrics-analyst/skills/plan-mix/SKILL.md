---
name: plan-mix
description: Reviews the mix of plans and price tiers from the subscription export - accounts and MRR by plan, billing period and tier, ARPA and its spread inside each plan, discount depth, monthly against annual, the flows between plans over twelve months (upgrades, downgrades, churn by plan), accounts on legacy prices, and accounts at the limit of their tier - and states the questions it raises for pricing. Use for "plan mix", "which plan sells", "annual versus monthly", "legacy pricing", "who is on old prices", "upgrade paths", "tier distribution", task plan-mix. Not for setting prices or packaging (the role pricing).
---

# The plan and pricing-tier mix review

The mix shows where the revenue actually sits and how customers move between plans. It describes; the price
decision belongs to the role `pricing`.

## Inputs to ask for

- The subscription export at the review date: account id, plan, tier or seats, billing period, list price, price
  paid, discount and its end date, start date, currency.
- The current price list and the dates of past price changes.
- The MRR ledger of the last 12 months (skill `mrr-movements`) for flows between plans.
- Usage against plan limits (seats used, units used) when the product records it.
- The question behind the review: a price change, a new plan, a discount problem, an investor question.

## Steps

1. **Distribution.** Accounts and MRR by plan, by billing period, by tier. Share of each. ARPA per plan, median and
   the 10th and 90th percentiles.
2. **Price realisation.** For each plan: list MRR against paid MRR, the average discount, the share of accounts
   discounted, discounts with no end date.
3. **Legacy prices.** Accounts on a price older than the current list: count, MRR, gap to the current price, their
   churn rate compared with others.
4. **Annual and monthly.** Share of MRR on annual plans, their churn against monthly, the effective annual discount.
5. **Flows.** Over 12 months, the matrix of moves between plans (from plan, to plan, accounts and MRR), and churn by
   plan of origin.
6. **Fit to tier.** Accounts using more than 90 % of their limit (expansion candidates) or under 20 % (downgrade or
   churn risk), when usage data exists.
7. **Questions for pricing.** Write what the mix suggests as questions, not recommendations: "The middle plan holds
   60 % of accounts and 35 % of MRR: is the step to the top plan too high?"

## Template

```markdown
# Plan and tier mix as of YYYY-MM-DD (definitions vN)

**<Plan> carries <x %> of MRR with <x %> of accounts. Annual plans: <x %> of MRR. Discounted MRR: <x %>.**

## Distribution
| Plan | Period | Accounts | % | MRR | % | ARPA median | P10 | P90 |
|---|---|---|---|---|---|---|---|---|
## Price realisation and discounts
## Legacy prices
## Annual against monthly
## Flows between plans, last 12 months
| From \ To | Plan A | Plan B | Plan C | Churned |
|---|---|---|---|---|
## Fit to tier
## Questions for the role pricing
## Data limits
```

## Quality checks

- Total MRR of the review equals the closing MRR of the month's statement.
- Each percentage shows its base (accounts or MRR).
- Plans renamed over time are mapped to one name, the map written.

## Mistakes to avoid

- Reading a plan's popularity from accounts alone: weigh by MRR.
- Calling legacy accounts "underpriced" without their churn and their contract terms.
- Proposing new prices: that goes to the role `pricing`.

## Where it goes

`plans/YYYY-MM-DD-mix.md` in the workspace. The headline goes into the next `saas-metrics-pack`. The review goes to
the role `pricing` through the lead.
