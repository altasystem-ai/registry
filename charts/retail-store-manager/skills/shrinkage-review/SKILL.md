---
name: shrinkage-review
description: Reviews shrinkage and stock count variances in a shop: the shrinkage rate on sales, known against unknown loss, variances by department and product after a count, the products most exposed, administrative causes (receipts, price changes, units, returns), till exception patterns (voids, refunds, no-sale openings, discounts) read by hour and procedure, and one fix per cause. Use for "shrinkage", "shrink", "démarque inconnue", "stock loss", "count variance", "écarts d'inventaire", "theft", "till exceptions". The count plan and inventory accuracy belong to the role supply when the space has it; adjustments are booked by a person.
---

# Shrinkage and stock count variances

Shrinkage is the stock the books say is there and the shelf does not have. Much of it is paperwork, some is damage,
some is theft. The review finds where it happens and which procedure would stop it; it never names a culprit.

## Inputs to ask for

- The count results by item (counted quantity) and the book stock at the time of the count, with cost and price. With
  the role `supply` in the space, its count results and accuracy figures are read from there.
- The movements around the count: receipts, transfers, returns to suppliers and customer returns not yet booked.
- The known losses recorded over the period: damage, breakage, out of date, used in the shop, recorded theft.
- The till exception report of the period: voids, line cancellations, refunds (with and without receipt), no-sale
  drawer openings, manual price changes and discounts, by hour and by till (and by operator code only if the owner
  asks; a code is not a person's name in any file).
- Sales of the period at retail, and the previous review.

## Steps

1. **Reconcile the cut-off**: movements done before the count but booked after, and the reverse. Correct them before
   any figure.
2. **Total shrinkage** = book stock - counted stock, at cost and at retail. **Shrinkage rate** = shrinkage at retail /
   net sales of the period since the last count. Give it per department and compare with the previous count.
3. **Known and unknown loss**: known loss = recorded damage, out of date, shop use and recorded theft. Unknown loss =
   total shrinkage - known loss. A rising known loss is a handling issue; a rising unknown loss is a control issue.
4. **Variances by item**: gross (sum of absolute values) and net. Items beyond the tolerance of their class (from
   the role `supply` or the setup) are recounted before any conclusion. List the top 20 items by value of variance.
5. **Exposure of products**: for the top items, note what makes them targets: small and easy to hide, high value,
   easy to resell, within reach and out of sight. These guide where to place them, not whom to watch.
6. **Administrative causes**, tested one by one: receipts not booked or booked twice, a supplier delivering less than
   invoiced (receiving without counting), price changes or markdowns not entered in the till, unit confusion (pack
   and piece), customer returns put back without being booked, items sold under another code.
7. **Till exceptions as patterns**: rates per 100 tickets by hour, weekday and till, compared with the shop's own
   average: refunds without receipt, voids after total, no-sale openings, manual discounts. A pattern is described by
   time and procedure ("refunds without receipt on Sunday evenings at till 2 are three times the average"), never by
   person.
8. **One fix per cause**: a procedure (count every delivery against the delivery note before signing, two people for
   refunds above an amount, markdowns entered before price cards are put out), a layout change (exposed items near the
   till or in sight), a check (weekly count of the 20 most exposed items).
9. **Adjustments to propose**: item, book, counted, adjustment at cost, cause. A person books them after the owner
   agrees; large ones are checked with the role `bookkeeping` or the accountant.

## Template

```markdown
# Shrinkage review, count of YYYY-MM-DD (period since YYYY-MM-DD; sources: ...)
Shrinkage: ... at cost, ... at retail, ...% of sales (previous: ...%)
Known loss: ... | Unknown loss: ...

| Department | Book | Counted | Variance at cost | Rate on sales | Previous rate |
|---|---|---|---|---|---|

## Top 20 variances (after recount)
| Item | Book | Counted | Variance | Value | Exposure | Likely cause |

## Administrative causes found
## Till exception patterns (by hour, day, till)
## Fixes, one per cause: what, who, from when, how it will be measured
## Adjustments proposed (to be booked by a person)
## Matters for the lead only (no name in this file)
```

## Rules

- A suspicion about a person is never written in a file or a knowledge document; the lead is told in a thread that a
  pattern needs the owner's attention, and the owner decides what follows under the law and the team's rules.
- Cameras, searches and checks on staff are the owner's decisions under the country's rules, never a proposal of this
  review.
- No adjustment without a recount of variances beyond tolerance.

## Mistakes to avoid

- Calling every variance theft: paperwork usually explains a large part.
- Judging on the net figure: a small net can hide a large gross.
- Comparing rates between periods of different lengths without saying so.

## Where it goes

`shrink/YYYY-MM-DD.md` and the `shrinkage-review` knowledge document (rates, known and unknown loss, top causes,
fixes, adjustments pending).
