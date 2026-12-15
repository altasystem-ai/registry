---
name: business-case
description: Writes the business case of a change to an internal tool or process: the problem and the options (always including doing nothing), the cost and benefit table per year over the horizon with one-off and recurring lines, the assumptions table with the basis and owner of each figure, payback and a simple discounted value when asked, the sensitivity on the key assumptions, the risks and non-financial effects, and a recommendation with the measures that will show the benefits. Use for "is it worth it", "business case", "cost benefit", "return on investment", "justify the purchase", "payback", "should we invest in". Not for the company's budget or accounts (role finance) nor for sizing a market (role research).
---

# The business case: options, costs, benefits, assumptions

A business case is an argument for a decision, not a forecast to defend. It compares options on the same basis,
shows every assumption, and says which one would change the answer.

## Inputs to ask for

- The problem statement and the decision, the horizon (usually three years, the life of the tool).
- Costs known: quotes, price lists, the selection grid's three-year costs (skill `software-selection`), hours of
  internal work estimated by a named role, the hourly cost the company uses (from the owner or `finance`).
- The baseline today: time spent per case and volume, errors and their cost, delays, penalties, from exports or
  the as-is process. A measure the role `data` can compute is asked for through the lead.
- The currency; the discount rate if the owner or `finance` wants a discounted value.

## Steps

1. **Options**: doing nothing (the baseline, with its own costs that may rise), a minimum option (a process change,
   a template, a setting in a tool already paid), the recommended option, and one alternative. Two to four in all.
2. **Costs**, per option and per year (year 0 for one-off): purchase or licences, setup, migration, integration,
   training, internal time to implement, running costs, support, the cost of the disruption during the change,
   exit costs. One-off and recurring on separate lines.
3. **Benefits**, per option and per year, each tied to a measure and a baseline:
   - time saved: hours per case x cases per year x hourly cost; written as capacity freed, not as cash, unless a
     cost actually goes away (a contract ended, overtime stopped);
   - errors avoided: errors per year x cost per error;
   - costs removed: a subscription cancelled, a service no longer bought;
   - revenue effects: only when a mechanism and a basis exist (quotes answered faster with a measured win rate);
   - non-financial: compliance, risk, staff load, written apart, never converted into money without a basis.
   Benefits start when the change is live and ramp up; year 1 is rarely full.
4. **Assumptions table**: each figure that is not a quote or a measure, with its basis (export, interview, vendor
   claim, general estimate), its owner (the role who can confirm it) and its confidence. Vendor claims of savings are
   never used as a base case.
5. **Results** per option: total cost, total benefit, net, payback period (the year the cumulative net turns
   positive). Discounted value only if a rate was given: net present value = sum of net of year t / (1 + rate)^t,
   with the rate stated.
6. **Sensitivity**: the two or three assumptions that move the result most, each at a low and a high value; the
   break-even value of the key assumption ("worth it if at least 3 hours a week are saved"). A scenario table (low,
   base, high) when the decision is large.
7. **Risks** of each option, including doing nothing, with what reduces them.
8. **Recommendation**: the option, why, the conditions, and the benefit measures to check after go-live: measure,
   baseline, target, date, who measures.

## Template

```markdown
# Business case: <change>  (YYYY-MM-DD, version n, horizon 3 years, currency <cur>)
**Recommendation.** <option>: net <amount> over 3 years, payback in <year>, under assumptions A2 and A5.
Worth it as long as <break-even statement>.
## Problem and decision
## Options
| Option | Description | Main effect |
## Costs and benefits: <option>
| Line | Type | Year 0 | Year 1 | Year 2 | Year 3 | Total | Basis |
|---|---|---|---|---|---|---|---|
| Licences | recurring cost | | | | | | quote [Q-1] |
| Setup and migration | one-off cost | | | | | | quote [Q-1] |
| Internal time to implement | one-off cost | | | | | | A3 |
| Time freed | benefit (capacity) | | | | | | A1 x A2 x A4 |
| Errors avoided | benefit | | | | | | A5 |
| Net | | | | | | | |
| Cumulative net | | | | | | | |
## Comparison
| Option | Total cost | Total benefit | Net | Payback | Non-financial |
## Assumptions
| Id | Assumption | Value | Basis | Owner | Confidence |
## Sensitivity
| Assumption | Low | Base | High | Net at low | Net at high |
## Risks
## Benefit measures after go-live
| Measure | Baseline | Target | Date | Measured by |
```

## Quality checks

- Every number is a quote, a measure or an assumption with an id; no figure from memory.
- All options on the same horizon, the same currency, the same prices year.
- Time saved is not counted as cash unless a cost really disappears; this is said in the text.
- Doing nothing is costed, not left at zero.
- Amounts are rounded to what the data supports; no false precision.

## Limits

- The agent keeps no accounts and gives no tax or financing advice: the role `finance` or the accountant checks the
  figures and the treatment of the expense.
- The decision is the owner's; the agent recommends and states its confidence.
