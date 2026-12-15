---
name: supplier-scorecard
description: Builds the quarterly supplier scorecard from orders, receipts, claims and invoices (on time in full, quality defects, price evolution, responsiveness), prepares the review agenda for each main supplier, and says when a supplier should be put on a plan or ended. Use for "how are our suppliers doing", "supplier review", "OTIF", "scorecard", "should we drop this supplier", "quarterly review". Not for checking a new supplier before the first order (supplier-vetting).
---

# The supplier scorecard and review

## Inputs to ask for

- Orders of the quarter with confirmed dates and quantities; receipts with actual dates and quantities.
- Claims, returns and defects; invoices with unit prices; the previous scorecard.
- For responsiveness: the dates of questions and answers, as the lead or `operations` can give them.

## The four measures

1. **On time in full (OTIF)** = order lines delivered complete on or before the confirmed date / all order lines due
   in the quarter. Target 95 %; under 90 % is a problem, under 85 % two quarters running is a plan or an exit.
2. **Quality**: defective units / units received, in percent (or in parts per million for large volumes), and the
   number of claims. Target set by the need (often under 1 %).
3. **Price evolution**: weighted price index of the items bought, against the same quarter last year and against the
   index named in the contract if any. A rise above the index without explanation is a point for the review.
4. **Responsiveness**: median days to answer a question or a claim, and claims closed within 30 days. Scored 1 to 5
   with the scale written in the file.

## Steps

1. Compute the four measures per supplier for the suppliers making 80 % of the spend, plus every critical one.
2. **Score** out of 100: OTIF 40, quality 30, price 15, responsiveness 15 (change the weights only with the lead,
   and write the change).
3. **Trend** against the last two quarters: improving, stable, worsening.
4. **Status**: green (70 and above, no measure in red), amber (55 to 69 or one measure in red), red (under 55 or a
   critical failure: safety, fraud signal, repeated non-conformity).
5. **Review agenda** for each A supplier: the figures sent ahead, what went well, the two issues, what is asked of
   them, what the company will do on its side (forecasts shared, earlier orders), the next review date.
6. **When to end a supplier**: red two quarters in a row after a written plan; a critical failure; a better total
   cost of at least 10 % from a qualified source with a switching cost paid back within 12 months. Ending is the
   owner's decision: prepare the exit plan (second source ready, stock built, notice period in `contracts.md`).

## Template

```markdown
# Supplier scorecard, YYYY-Qn

| Supplier | Spend | OTIF | Defects | Price vs last year | Response | Score | Trend | Status |

## Red and amber
| Supplier | What | Since | Proposed action |

## Review agenda: <supplier>
Figures, went well, issues, our ask, our part, next review date.
```

## Mistakes to avoid

- Measuring on time against the date the supplier confirmed late rather than the first confirmed date: say which.
- A score without the counts behind it (3 late lines out of 4 is not 3 out of 300).
- Sending a scorecard to a supplier for the first time at the moment of ending the relation.

## Where it goes

`scorecards/YYYY-Qn.md`, the score into each `suppliers/<supplier>.md`, and a knowledge document of kind
`supplier-scorecard` (the table and the red and amber lines).
