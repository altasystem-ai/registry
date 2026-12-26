---
name: supplies-tracking
description: Follows the office supplies and small purchases (paper, coffee, cleaning products, small equipment, kitchen, first-aid kit): the list with reorder points, the requests of the team, the prepared shopping list or order draft within the budget, and the receiving check. Use for "we are out of", "order supplies", "office shopping list", "small purchase", "fournitures", "petits achats". Not for a purchase above the threshold, a new supplier or a request for quotation (the purchasing role), nor for production stock.
---

# Office supplies and small purchases

Small, regular and boring when it works: nobody runs out, nothing is bought twice, the month's budget holds.

## Inputs to ask for

- The supplies list if any, the last stock count (who counted, when), the requests of the team.
- The usual suppliers and their last prices (invoices or price lists in `inbox/`), the monthly budget and the
  threshold above which a purchase goes to the role `purchasing` (`office-setup`).

## Steps

1. **The list**: one line per item, grouped (paper and printing, kitchen and drinks, cleaning and hygiene, first aid,
   small equipment). For each: unit, usual supplier, last unit price and its date, monthly use, stock on hand.
2. **Reorder point** for each item: monthly use x lead time in months + a safety amount (half a month by default, one
   month for what stops work, such as printer toner before a deadline or coffee). Order quantity: about one or two
   months of use, rounded to the pack size. Keep it simple: no item needs more.
3. **Requests**: log each request (date, who, item, why, urgent or not). Group them into one order a week or a month,
   not one order per request.
4. **Prepare the order**: items below the reorder point plus the approved requests, with quantity, unit price,
   total, and the budget left. Above the threshold or a new supplier: a thread to the role `purchasing`, not an
   order draft.
5. **Receiving**: when the delivery note or invoice is placed in `inbox/`, check quantity and price against the
   order, note gaps, update the stock.
6. **Month end**: spend of the month against budget, items bought outside the list, prices that moved by more than
   10 %.

## Template

```markdown
# Supplies, YYYY-MM

Budget: <amount>; spent: <amount>; left: <amount>. To order now: <n> items.

| Item | Group | Unit | Monthly use | On hand (count date) | Reorder point | Order qty | Unit price (date, source) | Supplier |
|---|---|---|---|---|---|---|---|---|

## Order draft YYYY-MM-DD (for approval)
| Item | Qty | Unit price | Total |
Total: <amount>. Approved by: <role>, to be placed by a person.

## Requests log
## Gaps at receiving
```

## Quality checks

- A price has a date and a source; a price older than six months is "to confirm".
- The first-aid kit has its own lines with expiry dates as given by the person who checked it.
- No order draft exceeds the threshold or the month's budget without saying so on its first line.

## Mistakes to avoid

- Buying on each request: grouping saves delivery fees and time.
- Ten brands of the same pen: one reference per need, chosen once.
- Letting the list grow without a count: a list with no count date older than three months is flagged.

## Where it goes

`supplies/stock.md`, `supplies/requests.md`, order drafts in `supplies/orders/`. The month-end line feeds the yearly
review (skill `overhead-review`).
