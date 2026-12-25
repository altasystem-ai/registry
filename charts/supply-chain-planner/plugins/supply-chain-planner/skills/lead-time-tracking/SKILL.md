---
name: lead-time-tracking
description: Keeps the receipt log by supplier and measures what each one really delivers: actual lead time (median, average, standard deviation, slowest of the last five), on time, in full and OTIF rates, quantity and date variances, and the lead time to use in the stock policy. Use for "lead time", "supplier delays", "on time in full", "OTIF", "how reliable is this supplier", "délais fournisseurs". Not for choosing, rating commercially or negotiating with a supplier (role purchasing).
---

# Supplier lead time and reliability tracking

The stock policy is only as good as the lead time it uses. A quoted lead time is a promise; the receipt log says what
happens. This skill keeps the measured figures that feed safety stock, and hands the commercial side of supplier
evaluation to the role `purchasing`.

## Inputs to ask for

- Purchase orders: number, supplier, item, quantity, order date, requested date, confirmed date.
- Receipts: order number, item, quantity received, receipt date, quantity refused at receipt and why.
- The quoted lead time of each supplier and its order days and closures (from `supply-setup` or `purchasing`).

## Definitions (write them in the log once)

- Lead time of a line = receipt date - order date, in calendar days (or working days: choose once and keep it).
- On time = received no later than the confirmed date (or requested date, say which) plus a tolerance (default 0
  days for a date, 2 days for a week window).
- In full = quantity accepted >= 95 % of the quantity ordered (or the tolerance in `supply-setup`).
- OTIF = share of lines both on time and in full.
- Delay = receipt date - confirmed date, for late lines.

## Steps

1. **Log** every receipt line in `lead-times.md`: order, item, supplier, ordered, confirmed, received, quantity
   ordered, accepted, refused, lead time, on time, in full. Split partial deliveries into one line per receipt, and
   measure the order as complete on the last one.
2. **Measure per supplier** over the last 6 to 12 months (at least 5 lines, else marked "few data"): median and
   average lead time, standard deviation, slowest of the last five, on-time rate, in-full rate, OTIF, average delay
   of late lines.
3. **Lead time for the policy**: average L and sigma_L for the safety stock formula; for critical items, also the
   slowest of the last five as a check. When the median differs from the quoted lead time by more than 20 %, flag it.
4. **Trend**: each quarter against the previous; a supplier whose lead time grows or whose OTIF falls under the
   threshold of `supply-setup` (default 90 %) is flagged with its effect on safety stock in value.
5. **Hand over**: the measures go to `purchasing` for its supplier scorecard and its talks; you do not rate the
   supplier's prices, terms or relationship.

## Template

```markdown
# Lead times and reliability, to YYYY-MM-DD (lines since YYYY-MM-DD)

Suppliers flagged: ... Effect on safety stock: ...

## Per supplier
| Supplier | Lines | Quoted LT | Median LT | Avg LT | sigma_L | Slowest of last 5 | On time | In full | OTIF | Avg delay late | Trend | Flag |

## Lead times to use in the policy
| Supplier | L days | sigma_L | Basis | Changed from |

## Late or short lines this period
| Order | Supplier | Item | Confirmed | Received | Delay | Qty ordered | Accepted | Note |

## Definitions and tolerances used
```

## Mistakes to avoid

- Measuring from the confirmed date instead of the order date: it hides the time the supplier took to confirm.
- One average for a supplier that ships from two places, or by sea and by air: split them.
- Judging a supplier on three orders: mark "few data" and keep the quoted lead time with a margin.
- Forgetting the company's own time: the time to place the order and to put away the goods belongs to the lead time
  used in the policy; note it apart.

## Where it goes

`lead-times.md` (the log and the measures), and the `L` and `sigma_L` columns used by `inventory-policy`. The
quarterly measures go to `purchasing` by a thread and into the supply review of the `sop-pack`.
