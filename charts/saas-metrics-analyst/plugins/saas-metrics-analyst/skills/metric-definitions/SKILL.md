---
name: metric-definitions
description: Writes and keeps the definitions of the subscription metrics (MRR, ARR, the five MRR movements, logo and revenue churn, GRR, NRR, ARPA, CAC, payback, LTV, trial conversion, quick ratio) with formula, source, inclusions, exclusions and a version line, so that every month is computed the same way and a change of definition is visible. Use for "how do we define churn", "what counts as MRR", "our numbers do not match", "definitions for the investors", "metrics glossary", or before any metric not yet defined. Not for the company's general metric dictionary (the role data) nor for recognised revenue (the role finance).
---

# The written definitions of the subscription metrics

A figure without its definition cannot be compared with last month's or with another company's. This skill writes
`definitions.md` once, then changes it only with a dated version line.

## Inputs to ask for

- The block `subscription-setup`: billing tool, currency, plans, billing periods, trial, free plan, sales motion.
- Any definition already used: past investor updates, a board deck, a spreadsheet the owner keeps.
- How the billing tool treats discounts, coupons, taxes, credits, pauses, failed payments and seats.

## The decisions to write down first

Each one is a choice of the company. Write the choice, the reason, and the date it applies from.

1. **What is in MRR**: recurring subscription fees, normalised to a month (annual divided by 12, quarterly by 3),
   after recurring discounts, before tax. Out: one-off fees (setup, training, services), usage overage unless it is
   committed, taxes, free plans, trials.
2. **Usage-based or metered revenue**: either out of MRR and reported apart, or in at a trailing three-month
   average. Pick one.
3. **Temporary discounts**: a coupon for the first three months lowers MRR during those months, and its end is
   expansion; or MRR is booked at list price and the coupon is shown apart. Pick one; the first matches what is
   billed.
4. **Currency**: other currencies converted at one fixed rate per year (keeps movements free of exchange effects),
   or at the month's rate with an exchange line in the bridge. Pick one.
5. **When a customer churns**: on the date the subscription ends (not the date notice is given). A cancelled annual
   plan stays in MRR until its term ends.
6. **Failed payments**: the subscription stays in MRR during the dunning period (state its length, for example 30
   days), then churns. A recovered payment after churn is a reactivation.
7. **Reactivation versus new**: a former customer who comes back within N months (for example 12) is a
   reactivation; after that, new. Write N.
8. **The customer unit**: the paying account (the billing entity), not the user or the seat. Several subscriptions
   of one account are summed.
9. **Pauses**: a paused subscription is out of MRR while paused, its pause is contraction or churn (pick), its
   return expansion or reactivation.

## The definitions sheet

```markdown
# Subscription metric definitions (version N, YYYY-MM-DD)

Currency: <code>, conversion: <fixed yearly rate | month-end rate>. Customer unit: <billing account>.

| Metric | Formula | Source | Includes | Excludes | Since |
|---|---|---|---|---|---|
| MRR | sum of active recurring fees normalised to one month, after recurring discounts, before tax | subscriptions export | ... | ... | v1 |
| ARR | MRR x 12 (a run rate, not a forecast and not revenue) | MRR | | | v1 |
| New MRR | MRR of accounts with no MRR in any of the previous N months | ledger | | | v1 |
| Expansion MRR | increase of MRR of an account present in both months (upgrade, seats, price rise, end of coupon) | ledger | | | v1 |
| Contraction MRR | decrease of MRR of an account still present (downgrade, fewer seats, new discount) | ledger | | | v1 |
| Churned MRR | MRR of accounts present last month and at zero this month | ledger | | | v1 |
| Reactivation MRR | MRR of accounts at zero last month that paid within the previous N months | ledger | | | v1 |
| Logo churn rate | accounts churned in the month / accounts at the start of the month | ledger | | | v1 |
| Gross MRR churn rate | (churned + contraction) / MRR at the start of the month | statement | | | v1 |
| GRR | MRR today of a starting group, capped at each account's starting MRR, / starting MRR of the group | ledger | | | v1 |
| NRR | MRR today of a starting group, expansion included, / starting MRR of the group | ledger | | | v1 |
| ARPA | MRR / paying accounts | statement | | | v1 |
| Quick ratio | (new + expansion + reactivation) / (churned + contraction) | statement | | | v1 |
| CAC | sales and marketing costs of the period / new paying accounts of the period | finance, ledger | | | v1 |
| CAC payback (months) | CAC / (new ARPA x gross margin) | unit economics | | | v1 |
| LTV | ARPA x gross margin / monthly revenue churn rate, capped at <N> years | unit economics | | | v1 |
| Trial-to-paid | trials started in the cohort that became paying within <N> days / trials started | trials export | | | v1 |

## Change log
| Version | Date | Metric | Old rule | New rule | Effect on last month's figure | Restated back to |
|---|---|---|---|---|---|---|
```

Write the window and the basis of each rate: monthly or annual, start-of-period denominator, logo or revenue. An
annual churn rate is 1 - (1 - monthly rate)^12, never the monthly rate x 12.

## Changing a definition

1. Write the new rule beside the old one, with the reason.
2. Compute last month's figure both ways; write the difference.
3. Decide with the lead whether past months are restated. If they are, say from when; if not, the pack shows a break
   in the series.
4. Raise the version, update the knowledge document `saas-metric-definitions`.

## Quality checks

- Every metric used in a pack, a statement or a table is in the sheet.
- The same word never has two meanings: "churn" alone is not used, it is "logo churn" or "gross MRR churn".
- GRR can never exceed 100 %. NRR can.
- The sheet says what is not counted, as much as what is.

## Mistakes to avoid

- ARR computed from bookings or from contract value including services.
- Mixing a start-of-period and an average denominator from one month to the next.
- Calling the definitions "standard": there is common practice, not one standard; the sheet is the company's own.

## Where it goes

`definitions.md` in the workspace, then a `saas-metric-definitions` document with `knowledge_write`. Give it to the
role `data` for its dictionary and to the role `fundraising` for the definitions page of the investor update.
