---
name: order-receiving
description: Drafts a purchase order that states price, quantity, date and terms; checks a delivery with the three-way match of order, delivery note and invoice; and handles a late, short or non-conforming delivery with dated facts and a claim draft. Use for "draft the PO", "purchase order", "the delivery is late", "missing items", "wrong product received", "the invoice does not match", "claim to the supplier". Not for paying the invoice (the owner pays) nor for choosing the supplier (rfq-compare).
---

# Purchase orders and receiving

## Part 1: the order draft

An order states everything a dispute would turn on. Ask for the accepted quote, the delivery site and the internal
reference. Check the amount against the approval rule of `purchasing-setup` and say who must approve.

```markdown
# Purchase order <no> (draft, to be issued by the owner)

- Supplier: ...    Quote ref. and date: ...    Our reference: ...
- Delivery: site ..., date YYYY-MM-DD (latest YYYY-MM-DD), Incoterm 2020 ... <place>
| Line | Item / supplier ref. | Qty | Unit | Unit price | Total |
- Total excl. tax: ...    Currency: ...
- Payment terms: ... days from invoice / end of month    Warranty: ...
- Documents required: delivery note with order no., certificate of conformity, ...
- Acceptance: quantity and visible condition at receiving; conformity within ... days
- Order to be acknowledged by the supplier within 2 working days, with the confirmed date.
```

Rules: one order per supplier and delivery date; the price is the quoted one or the negotiated one, never a
"price to be confirmed"; a missing acknowledgement after 2 working days is flagged to the lead.

## Part 2: receiving and the three-way match

When the role `bookkeeping` is in the space, it keeps the supplier bill register and holds a bill that does not
match: this part checks the delivery against the order and hands it the result, with the order and the delivery note,
through the lead. Without a `bookkeeping` role, the whole match below is done here.

For each delivery, compare line by line:

| Check | Order | Delivery note | Invoice | Tolerance |
|---|---|---|---|---|
| Item | | | | exact |
| Quantity | | | | 0 for counted items; the order's stated tolerance for bulk (often 2 to 5 %) |
| Unit price | | | | 0 |
| Date | | | | the latest date of the order |
| Total, tax, shipping | | | | to the cent |

- Invoice quantity above the delivered quantity: the invoice is held, the gap goes to the lead.
- Invoice price above the order price: held; the order price applies unless a written change exists.
- No order at all: a two-way match against the contract or the last invoice, and a note that the order is missing.

## Part 3: late, short or non-conforming delivery

1. **Facts, dated**: order date, confirmed date, actual date, quantities, photos and measures as given, the must-have
   missed. No adjective, no guess at intent.
2. **Impact**: what stops or slows, the cost (lost sales, rush shipping, staff time), the cover left in days.
3. **What the order and terms say**: late penalty, return, replacement, credit note. Clauses are "to confirm with a
   professional" when the amount is material.
4. **Ask**: one clear request with a date (replace by ..., credit ..., deliver the rest by ...).
5. **Claim draft** for the owner to send, and a line in the supplier's history.
6. **Follow-up**: date of the next check; after two incidents in a quarter, flag it for `supplier-scorecard`.

```markdown
# Delivery issue: order <no>, YYYY-MM-DD
| Date | Fact | Source |
Impact: ...    What the terms say: ...    Request: ... by YYYY-MM-DD
Claim draft (for the owner to send): ...
```

## Where it goes

`orders/<order no>.md` (draft, match, issues). The supplier's file and the next scorecard read it.
