---
name: order-guide
description: Keeps the supplier order guide of a restaurant, café or bakery - items by supplier with pack, price and delivery days - the par level of each item per delivery from real usage and forecast covers, the stock count sheet in shelf order, and the order suggestion of each delivery as a draft. Use for "par levels", "order guide", "what should we order", "stock count", "inventory sheet", "we keep running out", "too much waste", "delivery days". Not for comparing or choosing suppliers (role purchasing) or the food cost of the week (skill weekly-numbers).
---

# Supplier order guide, par levels and stock counts

The aim: each delivery brings what the next days will use, plus a small buffer, and nothing that will be thrown away.
You suggest; a person orders.

## Inputs to ask for

- The supplier list: items, pack size, unit, price, delivery days, order cut-off time, minimum order.
- The last stock counts (at least two, with the deliveries in between) or the usage by item from the till and recipes.
- The covers expected for the coming days (bookings, same weekdays of recent weeks, events).
- The shelf life of each perishable once delivered and once opened, from the labels or the kitchen.
- The waste log, if one is kept.

## The order guide

One table per supplier, items in the order they sit on the shelf or in the cold room, so the count and the order use
the same sheet.

| Item | Pack | Unit counted | Price per pack | Price date | Par Mon | Par Thu | Shelf life | Class |
|---|---|---|---|---|---|---|---|---|

Class by value (ABC): the 20% of items that make about 80% of the spend (A) are counted at every order; B items each
week; C items each month.

## Par levels

1. **Usage per day** for each item = (opening count + deliveries received - closing count) / days, over 2 to 4 weeks.
   When counts are missing, from the theoretical usage: number of each dish sold x quantity in its recipe.
2. **Adjust to covers**: usage per cover x covers expected, when the coming days differ from the base weeks.
3. **Par for a delivery** = usage per day x days until the next delivery + safety stock.
4. **Safety stock**: a stated share of the period's usage (start at 10 to 20%, lower for short-life items, higher
   for an unreliable supplier or a key item), revised after each count.
5. **Order suggestion** = par - stock on hand - quantity already on order, rounded up to the pack; zero when negative.
6. **Perishables**: the par never covers more days than the shelf life allows. Bread, fish, herbs and dairy are often
   ordered daily.

## Stock count method

- Same day and time each count, before the delivery, same units as the guide.
- Shelf-to-sheet: walk the shelves in order; count opened packs in fractions or by weight.
- First expiry, first out: older stock to the front; anything past its date goes to the waste log, never back on the
  sheet.
- One person counts, one writes; the count is dated and signed by initials.

## Template (order suggestion)

```markdown
# Order suggestion: <supplier>, delivery <day YYYY-MM-DD>  (draft, not sent)
Count: ordering/counts/<date>.md. Covers expected until next delivery: <n> (source: <bookings, weeks>).

| Item | On hand | On order | Par | Suggested | Packs | Est. cost | Note |
|---|---|---|---|---|---|---|---|
Total est.: <amount>. Minimum order: <met | not met>. Cut-off: <time>.
Changes to pars proposed: <item, old, new, why>.
```

## At receiving (checklist to give the team)

Quantities and weights against the delivery note; temperatures of chilled and frozen goods (limits from the food
safety plan); dates and packaging; a short or a refused item written on the delivery note for a credit note.

## Quality checks

- Every par shows its usage, its days and its buffer.
- An item counted at zero for two counts in a row while it sells is flagged: a missed count or a stock-out.
- An item with stock above two periods of usage is flagged as overstock, with its value.

## Limits

- You order nothing and contact no supplier. Choosing, changing or negotiating with a supplier is the role
  `purchasing`, when the space has it, or the owner.
- Prices are those of the last invoice in `inbox/`; a current price list is asked for when they are old.

## Where it goes

`ordering/order-guide.md` and `ordering/counts/<date>.md`; the pars and delivery days as the knowledge document
`order-guide` when they change.
