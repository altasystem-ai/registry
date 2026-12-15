---
name: saas-unit-economics
description: Computes the unit economics of a subscription business - CAC blended and paid, CAC by channel when costs allow, payback in months on gross margin, LTV with its churn and margin assumptions, LTV to CAC - with every input named, a sensitivity table and the limits of each figure written beside it. Use for "CAC", "payback period", "LTV", "LTV to CAC", "how much can we spend to acquire a customer", "is acquisition worth it", "unit economics for investors", task unit-economics. Not for margin, break-even, burn or runway of the whole company (the role finance) nor for channel budgets (the role growth or ads).
---

# CAC, payback and LTV of a subscription business

These three figures look precise and rest on assumptions. The method writes the assumptions as loudly as the result.

## Inputs to ask for

- Sales and marketing costs by month for the period, from the role `finance`: salaries and fees of the people who
  sell and market (share of time when shared), paid media, tools, events, agencies. Separate paid media.
- New paying accounts by month and their starting MRR (skill `mrr-movements`).
- Gross margin of the subscription revenue: revenue minus hosting, third-party software inside the product, payment
  fees and customer support, from finance.
- Monthly revenue churn and logo churn of the last 12 months (skill `cohort-retention`).
- The acquisition channel of each new account, if the CRM records it.

## Steps

1. **Period and lag.** Use a quarter or more, never one month. In a sales-led business with a cycle of N months,
   compare costs of the period shifted N months earlier with the accounts won; write the lag used.
2. **CAC.** Blended CAC = all sales and marketing costs / new accounts. Paid CAC = paid media and its direct costs /
   accounts from paid channels. Write which costs are in. Expansion selling costs, when known, are left out of CAC
   for new accounts and stated.
3. **Payback** (months) = CAC / (starting ARPA of new accounts x gross margin %). Under 12 months is common for
   self-serve, longer for sales-led; say the company's own trend rather than a target from elsewhere.
4. **LTV** = ARPA x gross margin % / monthly revenue churn rate. Cap it (for example at 5 years) and say so: with
   very low churn the formula runs to infinity. When NRR is above 100 % the simple formula fails; give instead the
   cumulative gross profit of a real cohort at 12, 24 and 36 months.
5. **Cohort check.** For the oldest cohorts with enough accounts, compute the actual cumulative gross profit per
   account and compare with CAC of their period: the observed payback.
6. **LTV to CAC.** Give it with the payback beside it, never alone.
7. **Sensitivity.** Churn +/- 1 point, margin +/- 5 points, CAC +/- 20 %: show LTV, payback and the ratio.

## Template

```markdown
# Unit economics YYYY-Qn (definitions vN)

**Blended CAC <x>, payback <n> months on gross margin, LTV <x> (capped at <n> years), LTV:CAC <x>.**
Confidence: <low | medium | high>, because <months of churn data, number of churned accounts, cost allocation>.

## Inputs
| Input | Value | Source | Period |
|---|---|---|---|
## CAC: blended, paid, by channel where possible
## Payback: formula and observed by cohort
## LTV: formula, cap, cohort check
## Sensitivity
| Case | Churn | Margin | CAC | LTV | Payback | LTV:CAC |
|---|---|---|---|---|---|---|
## Limits of these figures
```

## The limits to state every time

- LTV is a model, not money owed; it assumes today's churn and price stay.
- Under about 12 months of churn history or 30 churned accounts, LTV is an illustration.
- CAC depends on what costs are counted: founder time is usually missing, say whether it is.
- A blended CAC hides an expensive channel behind a cheap one (word of mouth).

## Mistakes to avoid

- Payback on revenue instead of gross margin.
- LTV on logo churn while ARPA grows by expansion, or the reverse.
- Counting free sign-ups or trials as acquired customers.

## Where it goes

`unit-economics/YYYY-Qn.md` in the workspace, then a `saas-unit-economics` document with `knowledge_write`
(figures, confidence, limits), superseding the previous one. Give it to the role `finance`, which keeps the
company's overall margin and runway.
