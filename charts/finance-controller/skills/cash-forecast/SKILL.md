---
name: cash-forecast
description: Builds or rolls the 13-week cash forecast of the company from the bank export and the open invoices, by week, against the minimum cash floor, with a base and a downside scenario and the actions when a week falls under the floor. Use for "cash forecast", "will we have enough cash", "13 weeks", "can we afford", "when do we run out", "roll the forecast". Not for the budget of the year (skill budget-variance) nor for runway over months (skill unit-economics).
---

# The 13-week cash forecast

A direct forecast: real receipts and real payments, week by week, Monday to Sunday. Cash only, never profit.

## Inputs to ask for

- The bank export up to the last day available (all accounts), for the opening balance.
- Open customer invoices with due dates; open supplier invoices with due dates.
- Payroll dates and amounts (total only), rent, loans, taxes and social charges with their due dates.
- Known one-offs: an investment, a grant, a deposit, a large order.
- The cash floor from `finance-setup`. When it is missing, propose one month of fixed payments and ask.

## Steps

1. **Opening cash**: the bank balance on the Sunday before week 1, all accounts, in the company's currency. Write the
   date and the source file.
2. **Receipts**: each open customer invoice goes into the week it will likely be paid, not the week it is due. Use the
   customer's habit from the last six months (average days late); with no history, due date plus 15 days. Then new
   sales not yet invoiced, from the run rate of the last 8 weeks, marked as estimates.
3. **Payments**: fixed and dated first (payroll, rent, loan, taxes), then supplier invoices on their due date, then
   recurring card payments from the bank history.
4. **Closing cash** of each week = opening + receipts - payments. It becomes next week's opening. Check that the
   table ties.
5. **Scenarios**: base, and downside (receipts from the three largest customers two weeks later, new sales -20 %,
   payments unchanged). Add an upside only when asked.
6. **Floor check**: flag every week whose closing cash is under the floor, in either scenario.
7. **Roll**: each week, drop the past week, add week 13, and compare last week's forecast with the actual. A gap over
   10 % on a line gets one line of explanation.

## Template

```markdown
# Cash forecast, week of YYYY-MM-DD (currency)

Opening cash: 0 on YYYY-MM-DD (source: <file>)
Floor: 0. Lowest week: Wnn, 0 (base), 0 (downside).

| Week | Opening | Receipts | Payments | Closing | Downside closing | Under floor |
|---|---|---|---|---|---|---|
| W1 (dd/mm) | | | | | | |
...
| W13 | | | | | | |

## Largest lines
Receipts: the five largest, with the customer and the assumed date.
Payments: the five largest, with the due date.

## Last week: forecast against actual
Receipts: forecast 0, actual 0 (gap and reason). Payments: same.

## When a week falls under the floor
The options, cheapest first, each with its amount and its week.

## Assumptions
One line each; estimates marked.
```

## When a week falls under the floor

Propose, in this order, with the amount each one brings and in which week:
1. Collect: chase the overdue invoices first (skill `receivables`), ask a deposit on new orders.
2. Time payments: pay suppliers on the due date, not before; ask a supplier for 30 more days.
3. Cut or pause: subscriptions and spending that can stop (skill `payables-review`).
4. Finance: an overdraft or a credit line, a factoring offer. That is a decision for {{owner_display}} with the bank
   and the accountant: name it, never arrange it.

## Mistakes to avoid

- Putting receipts on the due date: most small companies are paid late.
- Forgetting the quarterly lines: tax installments, insurance, annual licences.
- Mixing VAT or sales tax in and out: receipts include it, and so does the payment to the tax office later.
- Counting the same invoice in the bank export and in the open list.

## Where it goes

`cash/YYYY-Www-forecast.md` in the workspace, then a `cash-forecast` document with `knowledge_write` (the summary lines
and the floor check, not the whole table), superseding the previous one.
