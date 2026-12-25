---
name: open-to-buy
description: Builds and updates the open-to-buy budget of a shop, by month and department: planned sales, planned markdowns, the stock wanted at the start and end of each month, the purchases that follow, the orders already placed, and what remains open to buy at retail and at cost, with the reserve kept for new lines. Use for "open to buy", "OTB", "buying budget", "how much can we buy", "budget d'achats", "plan d'achats". It is a budget: it places no order (role purchasing) and does not forecast item by item (role supply).
---

# The open-to-buy budget

Open-to-buy is the money still free to spend on stock in a month without ending the month with too much or too
little. It protects the cash and keeps the shop fresh. It is planned at retail value, then turned into cost.

## Inputs to ask for

- Sales by month and department for the last 12 months, at retail excluding tax, and the sales plan for the coming
  months (from `goals` or the owner). No plan: propose last year plus or minus a stated trend, marked as an estimate.
- Stock on hand by department at retail and at cost, today.
- Markdowns of the same months last year (value of price cuts and discounts) and the markdown plan if one exists.
- Orders already placed and not yet received, by month of delivery and department, at cost and at retail.
- The target stock: weeks of cover or stock-to-sales ratio wanted at the start of each month, by department (ask;
  default proposal from last year's actual ratio).
- The initial markup: (retail price excl. tax - cost) / retail price excl. tax, by department.

## The worksheet, one block per department

For each month, at retail:

1. **Planned sales** (S).
2. **Planned markdowns** (M): cuts and discounts expected in value (from the markdown plan, else last year's rate
   applied to S).
3. **Beginning-of-month stock** (BOM) = last month's end-of-month stock. The first month uses today's stock.
4. **End-of-month stock wanted** (EOM) = next month's BOM wanted, from the stock-to-sales ratio or the weeks of cover
   of next month's sales.
5. **Planned purchases** = S + M + EOM - BOM.
6. **On order** (O): what is already ordered for delivery in the month.
7. **Open-to-buy at retail** = planned purchases - O. **At cost** = open-to-buy at retail x (1 - initial markup).
8. **Reserve**: a share left open for new lines, reorders of best sellers and opportunities, set by the owner (ask;
   it is never assumed). Open-to-buy to commit = open-to-buy at cost - reserve.

A negative open-to-buy is overbought: say how much, and the options (cancel or delay orders through `purchasing`,
earlier markdown, transfer, return to supplier when the terms allow).

## Monthly update

At each month end: replace plan by actual for sales, markdowns, receipts and stock; carry the difference into the
next months; say which departments are over or under and why. A department selling 15 % above plan gets more room
only from the reserve or another department, never by raising the total budget without the owner.

## Template

```markdown
# Open-to-buy, YYYY-MM to YYYY-MM (sources: ..., currency, excl. tax)
Assumptions: sales plan ..., markdown rate ..., stock ratio ..., initial markup ..., reserve ...

## <Department>
| Month | Sales | Markdowns | BOM | EOM wanted | Planned purchases | On order | OTB retail | OTB cost | Reserve | OTB to commit |
|---|---|---|---|---|---|---|---|---|---|---|

## Total of the shop
## Over or under, and why
## Decisions asked of the owner
```

## Rules

- Retail and cost are never mixed in one column; tax is excluded throughout.
- The sum of the departments equals the shop total.
- Every assumption is written at the top; a change of assumption is a new version.
- The open-to-buy is a ceiling, not an order: `purchasing` buys within it after the owner agrees.

## Mistakes to avoid

- Forgetting markdowns: the stock they remove must be replaced, or the plan runs short.
- Counting orders on the month they were placed instead of the month they arrive.
- Planning stock on last year's ratio when last year ended overstocked: say so and propose a lower target.

## Where it goes

`otb/YYYY-MM.md` and the `open-to-buy` knowledge document (the total and each department's open-to-buy to commit for
the next three months, overbought departments, decisions asked).
