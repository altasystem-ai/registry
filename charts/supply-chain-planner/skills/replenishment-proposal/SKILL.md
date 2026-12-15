---
name: replenishment-proposal
description: Writes the replenishment proposal of the week from the stock export, the open orders and the stock policy: projected available stock per week, items at or under their reorder point, quantities rounded to minimums and packs, priority by risk of stock-out, the cash it commits, and the stock-outs that can no longer be avoided. Use for "what to order this week", "replenishment", "reorder list", "proposition de réassort". It orders nothing: the approved lines go to purchasing or to the owner.
---

# The replenishment proposal of the week

One list, sorted by urgency, each line with its reason. It is a proposal: {{owner_display}} approves, and the role
`purchasing` (or {{owner_display}}) places the orders.

## Inputs to ask for

- The stock export of the day: item, location, on hand, reserved or allocated, in quality hold.
- Open purchase orders not yet received: item, quantity, supplier, confirmed date.
- The current policy (`policy/YYYY-MM.md`) and forecast (`forecast/YYYY-MM.md`); known large customer orders.
- Supplier constraints: order days, minimum order value per supplier, closures in the coming weeks.

## Steps

1. **Check the export**: negative stock, items missing from the item master, a total that differs a lot from last
   week. List the anomalies first; do not plan on a figure that is plainly wrong.
2. **Available stock** = on hand - reserved - in quality hold + open orders due before the lead time ends.
3. **Projected available balance** per week over the lead time plus two review periods: start + receipts - forecast.
   The week where it falls under the safety stock, and the week where it falls under zero, are noted.
4. **Trigger**: continuous review, available stock <= reorder point; periodic review, every item of the day's
   suppliers. Items under the reorder point but with an open order arriving before a stock-out are listed as "covered".
5. **Quantity**: the policy's quantity (EOQ rounded, or order-up-to minus available), rounded to the minimum order and
   the pack size. Then group by supplier: when a supplier's minimum order value is not reached, propose to bring
   forward the next items of that supplier closest to their reorder point, and say which.
6. **Priority**: 1 = stock-out before the next possible delivery (cannot be avoided by a normal order: say so, and
   propose an expedite or a substitute for the lead to consider), 2 = under safety stock, 3 = under reorder point,
   4 = brought forward to reach a minimum.
7. **Cash**: total value of the proposal by supplier and in all, compared with the usual weekly purchase; above the
   threshold of `supply-setup` (or twice the usual week), flag it for `finance`.
8. **Exceptions**: items whose forecast changed by more than 30 % since last week, items of class N or E, items with
   no sale for 13 weeks and a reorder triggered (check before ordering).

## Template

```markdown
# Replenishment proposal, week YYYY-Www (stock at YYYY-MM-DD HH:MM)

To approve: n lines, ... in value, n suppliers. Stock-outs that can no longer be avoided: n items.

## Anomalies in the exports

## Proposal by supplier
### Supplier ..., order day ..., minimum ..., lead time ... days
| Priority | Item | Available | ROP | SS | Forecast to next receipt | Proposed qty | Rounded to | Value | Expected receipt | Reason |
Supplier total: ... (minimum reached: yes | no, lines brought forward: ...)

## Projected balance of priority 1 and 2 items
| Item | Wk 0 | Wk 1 | Wk 2 | ... | First week under SS | First week under 0 |

## Covered by an open order (no action)
## Exceptions to check before ordering
## Cash: this proposal ... | usual week ... | flag for finance: yes | no
```

## Mistakes to avoid

- Counting reserved stock as available, or forgetting the open orders: both lead to a wrong quantity.
- Ordering for an item whose demand stopped: a reorder point triggered by an old forecast.
- Rounding each line to the pack and forgetting the total value: the sum can exceed the cash available.
- Silent changes: a quantity that differs from the policy says why.

## Where it goes

`replenishment/YYYY-Www.md`, then a knowledge document of kind `replenishment-proposal` (lines to approve, value,
unavoidable stock-outs). After the lead's answer, the approved lines go to `purchasing` by a thread; you never send an
order.
