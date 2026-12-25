---
name: materials-list
description: Builds the materials list of a job from its accepted quote - quantities from the take-off, the firm's own waste allowances, grouped by stage and by supplier, against the stock already held - with the date each item is needed on site and the order to prepare. Use for "materials list", "what do we need for the Martin job", "liste de matériaux", "order sheet", "what to pick up at the merchant", "stock check". Not for choosing a supplier or comparing offers (role purchasing) nor for pricing the quote (skill site-visit-quote).
---

# The materials list of a job

The right materials on site on the right day, and nothing bought twice. The list follows the quote; it does not
change what was sold.

## Inputs to ask for

- The accepted quote, its variations and its take-off (`quotes/<job>-vN.md`).
- The firm's waste and cut allowances per product family, when the firm has them (in `trade-setup` or the price
  list). When it has none, the list shows the measured quantity and the allowance stays "to set by the owner".
- The stock held (van, store), the usual suppliers, pack sizes and delivery lead times when known.
- The stages and dates of the job (skill `job-file-schedule`).

## Steps

1. **From quote lines to products.** For each quote line, the products it uses: main material, fixings, adhesives,
   consumables, accessories. One product per line, with its reference as the supplier or the price list writes it.
2. **Quantity.** Measured quantity from the take-off, plus the firm's allowance, rounded up to the pack size. Show
   both figures (`7.84 m² + 10 % = 8.62 m², 9 packs of 1 m²`). Never change the measured figure.
3. **Group by stage** (first fix, second fix, finishes) so that early stages are not held up by late items, then by
   supplier.
4. **Against stock.** Subtract what is held; what remains is to order.
5. **Date of need.** The day of the stage minus a margin; items with long lead times (made to measure, special order,
   imported) flagged first.
6. **Hire and equipment.** Skips, scaffolding, mixers, access equipment: with dates on and off hire, as their own
   list.
7. **Order sheet draft** per supplier for the owner or the role `purchasing`: product, reference, quantity, date
   and place of delivery. No price is invented: a price appears only when the quote or a supplier's document gives it.

## Template

```markdown
# Materials: <job>, from quote <ref> v<N>, YYYY-MM-DD
Long lead items: <list, with date to order by>
| Stage | Product | Ref. | Measured qty | Allowance | To buy (packs) | In stock | To order | Needed on site | Supplier |
|---|---|---|---|---|---|---|---|---|---|
## Hire and equipment (on / off dates)
## Order sheet drafts (one per supplier)
## Open points: allowance to set, reference to confirm, lead time unknown
```

## Quality checks

- Every quote line has its products; no product without a quote line, unless it is a consumable of a line.
- Allowances are the firm's, written once at the top, never hidden in the quantity.
- Lead times checked against the schedule; a late item moves the stage or is raised.

## Mistakes to avoid

- Forgetting fixings, sealants and consumables: half a day lost at the merchant.
- Ordering everything for day one: materials stolen, damaged or in the way on site.
- Mixing batches of tiles, paint or stone: note "same batch" on the order when it matters.

## Where it goes

`materials/<job>.md`; the order sheets go to the role `purchasing` when the space has it, or to the lead. The real
quantities and the prices paid come back for the job review (skill `job-profitability`).
