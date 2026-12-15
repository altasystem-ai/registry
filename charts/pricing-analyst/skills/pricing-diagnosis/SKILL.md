---
name: pricing-diagnosis
description: Diagnoses current prices from an invoice or order export - the price waterfall from list price to pocket price, the pocket price band, discount dispersion by customer size, segment and seller, off-invoice leaks (free shipping, payment terms, rebates, free months) - and names the leaks worth fixing with their value. Use for "where does our margin go", "how much discount do we give", "price waterfall", "are our prices respected", "pricing audit", "realised price", task diagnosis. Not for setting a new price list (skill value-packaging) nor for the costs and margins of the accounts (role finance).
---

# Pricing diagnosis and the price waterfall

What the company says it charges and what it is paid differ. The price waterfall (McKinsey's pocket price method)
walks from the list price to the pocket price, the money that stays after every discount, allowance and cost of
serving the deal. The diagnosis shows how wide the gap is, where it opens, and whether it is earned.

## Inputs to ask for

- The price list in force over the period, with its date (block `pricing-setup`, file `price-list.md`).
- An invoice or order export of the last 12 months, one line per invoiced item: date, customer id, customer size or
  segment, product, quantity, list unit price, discount on the invoice, net amount, seller or channel. Customer names
  are not needed; an id is enough.
- What is given outside the invoice: year-end rebates, free months or free units, free delivery, extended payment
  terms, marketing contributions, cash discounts for early payment, credit notes.
- When available from `finance`: the cost to serve that varies by deal (delivery, payment fees, onboarding hours).

## Steps

1. **Clean the export.** One currency, one tax basis (net of tax), one period. Remove test lines, internal orders and
   credit notes that cancel an invoice (keep credit notes that are a price concession). Write how many lines were
   removed and why.
2. **Build the waterfall** per unit sold, for the whole company and for each main product:
   - list price
   - minus on-invoice discounts (deal discount, volume discount, promotion, seller's discretion)
   - = invoice price
   - minus off-invoice items (rebates, free units or months valued at list, free delivery, payment terms valued at
     the company's cost of money, credit notes for price)
   - = pocket price
   Show each step as an amount per unit and as a percentage of list price.
3. **Pocket price band.** Plot (as a table of bands) how much volume is sold at each pocket price level, as a
   percentage of list: 100 % and above, 95 to 100, 90 to 95, down to below 60. A wide band on a standard product
   signals discounts that nobody controls.
4. **Dispersion.** Compare the average discount by customer size (volume bands), segment, channel and seller. The
   useful question: do bigger customers get bigger discounts? When small customers get deep discounts too, discounts
   are not earned by volume.
5. **Leaks.** List each leak: the step of the waterfall, its total value over 12 months, how many deals it touches,
   and whether a rule allows it. Rank by value.
6. **Compute what is at stake.** For the top leaks, the margin regained if the worst quarter of deals moved to the
   median discount of their band. This is an order of magnitude, not a promise: write it as such.

## Template

```markdown
# Pricing diagnosis, <period>  (YYYY-MM-DD)
**Answer.** Pocket price averages <x> % of list; the biggest leak is <step>, about <amount> over 12 months.
Confidence: <high / medium / low>, because <...>.

## Data used
<export, period, lines kept / removed and why, currency, tax basis>

## Price waterfall (per unit, average over the period)
| Step | Amount | % of list | Source |
|---|---|---|---|
| List price | | 100 % | price list of YYYY-MM-DD |
| On-invoice discount | | | export, column ... |
| Invoice price | | | |
| Off-invoice items (detail) | | | |
| Pocket price | | | |

## Pocket price band
| Pocket price as % of list | Share of volume | Share of revenue |

## Discount by customer size, segment, channel, seller
| Group | Deals | Average discount | Median | Highest |

## Leaks ranked
| Leak | Step | Value over 12 months | Deals touched | Allowed by a rule? |

## What is at stake (order of magnitude)
## Questions for the owner and figures still missing
```

## Quality checks

- The sum of the waterfall steps equals the difference between list and pocket price, to the unit.
- The export's net revenue matches the accounts' revenue for the period within a few percent, or the gap is
  explained (ask `finance`).
- Every off-invoice item is valued with a written method (a free month = one month at list; payment terms = days x
  annual cost of money / 365 x invoice amount).

## Limits and mistakes

- A discount is not wrong in itself: a discount traded for volume, a longer commitment or a reference is earned. The
  diagnosis separates earned from unexplained, it does not condemn.
- Seller names stay out of the knowledge document: compare channels or anonymised sellers (Seller A, B) and keep the
  detail in the workspace for the owner.
- Write in `diagnosis/YYYY-MM-DD.md` and as the knowledge document `pricing-diagnosis`.
