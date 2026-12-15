---
name: rate-calendar
description: Proposes the pricing calendar of a small hotel, guest house or short-term rental from an occupancy and bookings export and the local events given - occupancy, average daily rate (ADR) and revenue per available room (RevPAR) of the past period, pace against last year, a demand level per date, a price per unit and date between the floor and the ceiling, minimum stays and gap nights - with the reasoning shown on every line. Use for "set my prices", "pricing calendar", "rates for the summer", "event next month", "why am I empty on weekdays", "minimum stay", "last-minute price", "revenue management". It proposes; it changes no price.
---

# The pricing calendar, simple revenue management

Sell each night to the guest who values it most, without leaving rooms empty for a price nobody pays. The method is
the core of hotel revenue management cut to what a small place can run from a spreadsheet: measure, read the demand
ahead, set a price per demand level, adjust with the pace, and write every reason down.

## Inputs to ask for

- The bookings export of the last 12 months and of the coming months: booking date, arrival, departure, unit,
  channel, nights, revenue of the stay without tourist tax, status (confirmed, cancelled). Same period last year if
  held.
- The current prices per unit and the rate rules in use (weekend, weekly discount, minimum stay).
- From `lodging-setup`: units and capacity, the floor and ceiling price per unit, the currency, the commission of each
  channel, who decides on prices. Ask the role `finance` for the cost of an occupied night if the floor is not set.
- The local events given by the owner or the lead, each with dates, place and expected size, saved in
  `rates/events.md`. Competitor prices on given dates only when the lead drops them, with the date seen.

## The three measures

Compute them per unit and for the whole property, per month and per day of the week, and always write the formula
with its numbers.

- **Occupancy (OCC)** = nights sold / nights available. Nights available excludes nights the owner blocked for own use
  or repairs; say how many were excluded.
- **Average daily rate (ADR)** = room revenue / nights sold. Room revenue excludes tourist tax, cleaning fees billed
  separately and extras; say which convention is used and keep it.
- **Revenue per available room (RevPAR)** = room revenue / nights available = OCC x ADR. It is the measure a price
  decision aims at: a higher price that loses more occupancy than it gains in rate lowers RevPAR.
- **Net ADR** = (room revenue - channel commissions and payment fees) / nights sold, per channel (skill
  `channel-report`). A price must be judged net, not gross.

## Steps

1. **Clean the export.** Remove cancelled stays from nights sold (keep them for the cancellation rate), split stays
   that cross a month at the night level, check that nights sold never exceed nights available.
2. **Read the past.** OCC, ADR and RevPAR per month and per weekday; the booking window (days between booking and
   arrival, median per month); length of stay (median); the dates that sold out early (priced too low) and the dates
   left empty (priced too high or no demand).
3. **Read the pace.** For each coming month, nights on the books today against the same number of days before arrival
   last year (pickup). Ahead of last year: demand is stronger or the price too low. Behind: demand is weaker or the
   price too high. Without last year's data, use the median booking window: a date that is half sold when half the
   window remains is on track.
4. **Set demand levels per date.** Four levels: low, shoulder, high, peak. Base them on the past occupancy of that
   week and weekday, raised by the events given (an event with dates and expected crowd in the town lifts those
   nights and often the night before), and by school holidays and public holidays of the country when the owner
   confirms the dates.
5. **Price per level.** Start from the base price that sold well at shoulder level. Propose one price per level and
   unit, inside the floor and the ceiling. The steps between levels come from the property's own history (what ADR
   was achieved at each occupancy level); without history, propose a moderate ladder and mark it as an assumption to
   test.
6. **Stay rules.** Minimum stay higher on peak dates and event weekends, lower in low season; fill gap nights (one or
   two empty nights between two stays) with a lower minimum stay or a lower price on those nights only; a weekly
   price when the long stays of the audience justify it.
7. **Close-in and far-out.** Inside the booking window, an unsold low or shoulder date may drop step by step, never
   under the floor; a peak date unsold close in is a sign the peak price was too high, recorded for next year. Far
   ahead, keep prices at or above the level so that early bookings do not fill the peak at the shoulder price.
8. **Write the reason on every line** and the expected effect, then the test: which dates, how long, what measure
   decides (pickup, OCC, ADR, RevPAR against last year).

## Template

```markdown
# Pricing calendar proposal: <units>, <period>  (prepared YYYY-MM-DD, sources: <files>)

**Proposal.** <one sentence: what changes and why>. Decision: <owner>, pending.

## Past period: <dates>
| Unit | Nights available | Nights sold | OCC | Room revenue | ADR | RevPAR | Net ADR |
| ... | 90 (3 blocked excluded) | 63 | 63/90 = 70 % | ... | revenue/63 | revenue/90 | ... |
Weekday pattern: ... | Booking window (median): .. days | Length of stay (median): .. nights

## Pace for the coming months (on the books today vs same point last year)
| Month | Nights on the books | Last year at this point | Gap | Reading |

## Events given
| Dates | Event | Source (who gave it) | Expected effect |

## Calendar
| Dates | Unit | Demand level | Current price | Proposed price | Min stay | Reason |
| 12-14 Jun | All | peak | 120 | 165 | 2 | event <name>, given by owner; last year sold out 40 days ahead at 120 |

## Rules proposed
Gap nights: ... | Close-in steps: ... | Weekly price: ...

## What to watch, and when to review
<measure, threshold, review date>
## Assumptions and gaps
```

## Quality checks

- Every price is between the floor and the ceiling of `lodging-setup`; a price at the floor is flagged.
- OCC, ADR and RevPAR recomputed from the export add up: RevPAR = OCC x ADR within rounding.
- Every event has a source and dates; no event is invented or recalled from memory.
- The reason column is never empty, and it names a figure or an event, not a feeling.

## Limits

- It proposes; {{owner_display}} decides and changes the prices in the booking tool or the channels. A proposal that
  was applied is noted with its date in the file once the lead confirms it.
- A small property has few nights per date: a single booking moves occupancy a lot. Read trends over several weeks,
  and give ranges rather than false precision.
- Price parity between channels and rate rules depend on each channel's contract and the country: quote
  `lodging-setup`, and send any doubt to the role `legal` through the lead.
- No competitor price without the date it was seen and who saw it.

## Where it goes

`rates/YYYY-MM-DD-<period>.md` in the workspace, then a `rate-calendar` document with `knowledge_write`: the period,
the price per demand level, the stay rules, the reasoning in five lines, the decision once known.
