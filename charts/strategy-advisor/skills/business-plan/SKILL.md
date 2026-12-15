---
name: business-plan
description: Writes the narrative of a business plan for a named reader (bank, partner, public body, the team, the owner alone), section by section, with a numbered list of assumptions that links every claim of the text to the financial tables prepared by the finance member, and checks that story and figures say the same thing. Use for "business plan", "plan for the bank", "three-year plan", "plan for a loan", "write up our plan", "update the business plan". Not for the financial tables themselves (role finance) nor for the investor deck (role fundraising).
---

# The business plan narrative and its assumptions

## When to use

When a reader needs the plan (a bank, a public funding body, a landlord, a partner, a new associate) or when the owner
wants the next two or three years written down. Update it once a year or when a key assumption fails.

## Inputs to ask for

- The reader, what they will decide with it, their format or template if they have one, and the deadline.
- `kernel.md`, `plan/`, the latest canvas in `model/`, and the blocks `offer`, `audience` and `positioning`.
- From `finance`: the forecast tables (income, cash, funding need) or the date they will be ready. The narrative never
  invents a number the tables do not contain.
- From `research`: the market size, segments and competitor map, with their dates.
- The team: who does what, and the hires planned.

## Steps

1. **Reader first.** Write what the reader must believe to say yes (a bank: repayment capacity and guarantees; a
   partner: the shared gain; the team: where the company goes and their part in it). Order the plan around that.
2. **Build the assumption list before the text.** Number every assumption the plan rests on (`A1`, `A2`): market,
   customers, price, volume, costs, hires, timing, funding. For each: the value, the basis (fact, comparable,
   estimate), the source, and the sensitivity (what happens to the result if it is 20 % worse). Share it with `finance`
   so the tables use the same values.
3. **Write the sections** in the order below. Each claim that carries a number cites its assumption or its source:
   "Average basket of 85 EUR (A4)". Where a figure is missing, write `[figure needed: ... from finance]`.
4. **The risks section** names the three assumptions with the largest sensitivity and what the company does if each
   fails. A plan with no risk section is not credible to a bank.
5. **Consistency check.** Read the text against the tables: every number in the text appears in the tables or the
   assumption list, with the same value and the same period. List every mismatch and fix it with `finance`.
6. **Executive summary last.** One page: what the company does, for whom, why it will work, what is asked of the
   reader, and the three numbers the reader will remember.

## Sections

| Section | What it answers |
|---|---|
| Executive summary | what, for whom, why now, what is asked, three key numbers |
| The company | history, legal form, owners, what has been achieved, with dates |
| The offer and the customer | the problem, the offer, the proof that customers pay (orders, repeat rate, quotes) |
| The market | size and segments with sources and dates, from `research` |
| Competition and position | the alternatives customers use, why they choose the company |
| Strategy | the diagnosis and guiding policy from the kernel, what the company will not do |
| Sales and marketing | channels, sales cycle, the plan to reach the volumes of the assumptions |
| Operations | how the offer is produced and delivered, suppliers, capacity |
| Team | who does what, hires and their timing |
| Financial summary | the key figures of the tables prepared by `finance`, with the funding need and its use |
| Risks and responses | the three most sensitive assumptions, what is done if each fails |
| Appendix | the assumption list, the tables, supporting documents |

## Template of the assumption list

```markdown
# Assumptions of the business plan  (YYYY-MM-DD, tables version <date> from finance)
| # | Assumption | Value | Basis | Source | If 20 % worse | Owner of the check |
|---|---|---|---|---|---|---|
| A1 | New customers per month, year 1 | 12 | estimate from last 6 months | close reports | ... | owner |
```

## Quality checks

- Every number of the text is in the tables or the assumption list, identical; the mismatch list is empty.
- Each assumption has a basis and a source; "estimate" assumptions are fewer than half, or the plan says so.
- The plan names what it does not do (from the guiding policy).
- No growth figure is presented without the means to reach it (people, channels, money).

## Limits

- Forecasts, cash plans, valuations and loan terms are the role `finance`'s and the accountant's; the narrative quotes
  their tables and never produces its own.
- The investor deck and the investor story are the role `fundraising`'s; a plan for investors is written with it.
- The plan is sent by the owner. Write it in `business-plan/YYYY-MM-DD.md`; its assumptions also go to
  `assumptions.md`.
