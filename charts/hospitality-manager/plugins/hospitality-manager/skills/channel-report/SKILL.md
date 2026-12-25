---
name: channel-report
description: Writes the monthly performance report of the property per channel from the bookings export and the channel statements - nights sold, occupancy, gross room revenue, commissions and payment fees, net revenue, gross and net average daily rate, RevPAR and net RevPAR, share of nights per channel, cancellations, booking window, length of stay, review score - against last month and last year, with three actions. Use for "monthly report", "how did we do this month", "which channel is worth it", "commissions", "direct bookings", "net revenue per channel", "payout check". Not for the accounts or the tax return (roles bookkeeping and finance).
---

# The monthly performance report per channel

Gross revenue flatters the channels that cost the most. The report puts every channel on a net basis, so the owner
sees what each one really brings, and checks that the money received matches what was sold.

## Inputs to ask for

- The bookings export of the month: booking reference, channel, unit, arrival, departure, nights, room revenue,
  cleaning fee and extras billed, tourist tax collected, status, cancellation date.
- Each channel's statement or payout report of the month: commission, payment fees, adjustments, payout amount and
  date. The own website: the payment provider's fees.
- From `lodging-setup`: units, nights available (minus owner and repair blocks), commission rates as contracted.
- Last month's and last year's report or export; the review scores per channel at month end.

## Measures, per channel and in total

| Measure | Formula |
|---|---|
| Nights sold | nights of stays not cancelled, counted in the month they are slept |
| Occupancy | nights sold / nights available |
| Gross room revenue | room revenue of those nights (convention stated: with or without cleaning fees) |
| Commission and fees | channel commission + payment fees + other channel charges, from the statement |
| Net room revenue | gross room revenue - commission and fees |
| Cost of the channel | commission and fees / gross room revenue |
| Gross ADR, net ADR | gross or net room revenue / nights sold |
| RevPAR, net RevPAR | gross or net room revenue / nights available |
| Share of nights | nights of the channel / all nights sold |
| Cancellation rate | stays cancelled / stays booked for the month, per channel |
| Booking window, length of stay | medians per channel |

## Steps

1. **Rebuild the month at the night level**: a stay crossing two months splits its nights and its revenue pro rata.
2. **Tie out**: sum of the bookings export against the statements of each channel. List every difference with the
   booking reference (a modification, a refund, a late cancellation fee, a currency difference) and send the list to
   the role `bookkeeping` when the space has it, or to the lead.
3. **Compute** the table per channel and in total.
4. **Compare** to last month and the same month last year: occupancy, ADR, RevPAR; the change of RevPAR split into its
   part from occupancy and its part from rate.
5. **Read the channels**: which channel brings nights the others would not (new guests, long stays, low season), which
   brings the highest net ADR, which has the most cancellations, the share of direct bookings and its trend.
6. **Three actions**, each with its figure and its owner: a price or stay rule (skill `rate-calendar`), a listing fix
   (skill `channel-listing`), a channel to push or reduce (owner's decision), a cost to look at (role `finance`).

## Template

```markdown
# Performance, <month>  (sources: <export>, <statements>; prepared YYYY-MM-DD)

**The month.** <one sentence: RevPAR and net RevPAR against last year, and why>.

## Totals
| Measure | This month | Last month | Same month last year |
| Nights available | ... (blocks excluded: ..) |
| Occupancy | nights/available = .. % |
| Gross ADR / net ADR |
| RevPAR / net RevPAR |
RevPAR change vs last year: occupancy effect .. , rate effect .. .

## Per channel
| Channel | Nights | Share | Gross revenue | Commission and fees | Cost % | Net revenue | Net ADR | Cancellations | Window | Stay | Review score |

## Tie-out with statements
| Channel | Export | Statement | Difference | References |

## Tourist tax collected (for declaration by <role>)
## Three actions
| Action | Figure behind it | Owner role | Skill |
## Gaps and assumptions
```

## Quality checks

- Per-channel lines add up to the totals; nights sold never exceed nights available.
- Commissions come from statements, not from the contracted rate, unless the statement is missing (then say so).
- Every rate shows its numerator and denominator once in the file.

## Limits

- It reports; the accounts, the tax on rental income and the declaration of tourist tax belong to the roles
  `bookkeeping` and `finance` or the owner's accountant.
- It never moves money or disputes a payout: a difference is a draft question for the owner to send to the channel.
- A month with few nights gives noisy rates: show the counts and read the quarter as well.

## Where it goes

`reports/YYYY-MM.md` in the workspace, then a `channel-report` document with `knowledge_write`: the totals, the table
per channel, the tie-out result and the three actions.
