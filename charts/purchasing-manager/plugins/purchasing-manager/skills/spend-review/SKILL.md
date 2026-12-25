---
name: spend-review
description: Reviews twelve months of spend by supplier and category (the 80/20, tail spend, maverick purchases), keeps the calendar of supplier contracts and renewals with their notice dates, lists the renewals of the next 90 days, and ranks savings ideas by value and effort. Use for "where does our money go", "spend analysis", "which contracts renew", "notice period", "save on purchases", "too many suppliers", "renouvellement". Not for checking duplicate payments or paying invoices (the role bookkeeping, or the role finance when the space has no bookkeeper), nor for the general expenses of the office and the premises contracts (the role office).
---

# Spend review and renewal calendar

When the role `office` is in the space, the general expenses of the office and the premises contracts are reviewed
there (its skills `overhead-review`, `premises-contracts`); this review covers the rest of the purchases and the
supplier contracts.

## Inputs to ask for

- The purchase or supplier invoice export of the last 12 months: date, supplier, amount excl. tax, description,
  account or category if any.
- The supplier contracts and subscriptions with start date, term, renewal type, notice period, price review clause.

## Steps

1. **Clean**: one name per supplier (merge spellings and subsidiaries), one category per line (a short list of 8 to
   15 categories agreed with the lead, for example raw materials, packaging, transport, IT and software, services,
   facilities, office). Mark lines that cannot be classified.
2. **Spend by supplier and by category**, sorted, with cumulative share. The **80/20**: the suppliers making 80 % of
   the spend (usually under 20 % of them) are the ones to manage actively.
3. **Tail spend**: the suppliers below 1 % of spend each, and how many. Many small suppliers in one category is a
   case for consolidating to one or two, or a catalogue.
4. **Purchases outside the rules**: spend with no order where orders are the rule, or above the approval limit of
   `purchasing-setup`. Report counts and amounts, not names of staff.
5. **Contract calendar** (`contracts.md`): for each contract, end date, renewal type (tacit or explicit), notice
   period, and the **notice date** = end date minus notice period. Renewals whose notice date falls in the next
   90 days go first in the review, with the decision to take and the date it must be taken by.
6. **Savings ideas**, each with an estimated annual value, an effort (low, medium, high), a confidence, and the
   first step: consolidate suppliers, renegotiate the top 5 (prepare with `negotiation-prep`), re-tender a contract
   coming to its end (`rfq-compare`), change the specification (`need-spec`), cancel an unused subscription, better
   payment terms, order less often in larger lots (check with `stock-replenishment`). Rank by value / effort.

## Template

```markdown
# Spend review, 12 months to YYYY-MM (currency, excl. tax)

Total spend: ...    Suppliers: n    80 % of spend: n suppliers    Tail (< 1 % each): n suppliers, ... in total

## Renewals in the next 90 days
| Contract | Supplier | Ends | Renewal | Notice date | Decision to take | By |

## By category
| Category | Spend | Share | Suppliers | Top supplier |

## Top suppliers (80 %)
| Supplier | Spend | Share | Cumulative | Contract end | Score |

## Outside the rules
| Kind | Count | Amount |

## Savings ideas, ranked
| Idea | Value / year | Effort | Confidence | First step |
```

## Mistakes to avoid

- Counting a saving as earned when it is only negotiated: savings are booked when invoiced.
- Missing a tacit renewal: the notice date matters, not the end date.
- Comparing years with tax included on one side and excluded on the other.

## Where it goes

`spend/YYYY-MM.md` and `contracts.md`, then a knowledge document of kind `spend-review` (the renewals of the next
90 days and the top five savings ideas). The `finance` role, when present, is told of the renewals with a cost.
