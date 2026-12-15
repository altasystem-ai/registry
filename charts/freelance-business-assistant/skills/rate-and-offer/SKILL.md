---
name: rate-and-offer
description: Writes the positioning statement and the offer sheet of a solo practice (who it serves, the problem, the services with their scope, format and price, the proof), and computes the day rate floor from the target income, the costs, the contributions and the billable days, with the formula and three utilisation scenarios shown. Use for "what should I charge", "day rate", "hourly rate", "raise my rate", "my offer", "positioning", "services page", "packages", "retainer". Not for a full price structure when the space has the role pricing (it then stops at the rate floor and the costs).
---

# Positioning, offer sheet and day rate

Two files: the rate calculation (what the practice must earn per billed day to reach its target) and the offer sheet
(what is sold, to whom, in which format, at which price). The rate floor comes first: an offer priced under it loses
money however full the calendar is.

## Inputs to ask for

- Target yearly income before income tax, as {{owner_display}} defines it (what they want to pay themselves).
- Yearly business costs: software, equipment, insurance, accountant, coworking, training, travel not rebilled.
- The share of income that goes to social contributions and taxes on the activity, **from the accountant** or the
  owner's last statements. Never from memory: until it is given, the calculation shows "to confirm".
- Days off planned: holidays, public holidays of the country, training, a sick-day allowance the owner chooses.
- Last 12 months: days billed, days worked, income. This gives the real utilisation.
- The services sold today, three to five recent clients and why they hired the owner, quotes or messages from them.

## The day rate, step by step

1. **Working days.** Days in the year minus weekends, public holidays, holidays, training and the sick-day allowance.
   Write each subtraction.
2. **Utilisation.** Share of working days actually billed. The rest goes to selling, admin, invoicing, training and
   gaps between missions. Take it from the owner's history: billed days divided by working days over the last 12
   months. With no history, show three scenarios the owner chooses (for example a low, a middle and a high share)
   and label them "scenario", not "benchmark".
3. **Billable days** = working days x utilisation.
4. **Revenue needed.** When the contribution rate applies to revenue: revenue needed = (target income + costs) / (1 -
   contribution rate). When the accountant gives contributions as an amount, add it instead. Write which case it is.
5. **Day rate floor** = revenue needed / billable days. Hourly floor = day rate / hours in a billed day (the owner's
   own number of hours, written).
6. **Compare** with the current rate and, when the space holds them, the prices of comparable offers with their date.
   The floor is a floor: the price comes from the value to the client and the alternatives (step "Pricing the
   offer" below).
7. **Sensitivity.** One line per input: what the floor becomes if utilisation drops by ten points, if costs rise by
   ten per cent, if two more weeks are taken off.

```markdown
# Day rate, YYYY-MM-DD  (currency ...)

| Input | Value | Source |
|---|---|---|
| Target income (I) | | owner |
| Yearly costs (C) | | list in annex |
| Contribution and tax rate on revenue (t) | | accountant, or "to confirm" |
| Working days (W) | 365 - weekends - public holidays - holidays - training - sick allowance = | |
| Utilisation (u) | billed days / working days, last 12 months = | time log |

Revenue needed R = (I + C) / (1 - t) = ...
Billable days B = W x u = ...
**Day rate floor = R / B = ...**   Hourly floor = floor / <hours per billed day> = ...

| Scenario | u | B | Floor |
|---|---|---|---|
| Low | | | |
| Middle | | | |
| High | | | |

Current rate: ... ; gap to the floor: ... ; sensitivity: ...
```

Illustration of the arithmetic only, not a reference: with I = 50 000, C = 8 000, t = 0.25, W = 210 and u = 0.6,
R = 58 000 / 0.75 = 77 333, B = 126, floor = 614 per billed day.

## Pricing the offer

- **Formats**: day rate (time and materials), fixed price per deliverable, retainer (a monthly amount for a defined
  availability or outcome), packaged product (a fixed scope at a fixed price). For each service, say which format
  fits and why: fixed price when the scope is clear and repeatable; time and materials when it is not; retainer when
  the need recurs.
- A fixed price = estimated days x rate x a risk margin the owner chooses, written, plus the cost of the iterations
  included.
- Value check: what the outcome is worth to the client (a cost saved, revenue gained, a risk avoided) when the call
  notes say so. A price far below that value is a reason to propose a higher option, not a rule.
- Offer three options for a service when it helps the client choose (a lighter scope, the recommended one, a wider
  one), each with what it adds.

## The offer sheet

```markdown
# Offer sheet, YYYY-MM-DD

**Positioning.** For <who: type of client, size, sector> who <problem or trigger>, <owner> provides <service>
that <outcome>, unlike <the usual alternative> because <the difference, backed by proof>.

## Services
| Service | For whom, when | Deliverables | Format and duration | Price | Not included |
|---|---|---|---|---|---|

## Proof: missions, case studies (with approval), credentials
## How a mission starts: first call, proposal, signature, deposit
## Terms: payment terms, deposit, cancellation, travel
```

## Quality checks

- Every input has a source; "to confirm" is visible at the top when one is missing.
- The positioning names one kind of client and one problem; a sheet that serves everyone is sent back to the owner
  with two narrower options.
- No price under the floor without the owner's written reason (a strategic first client, a reference).
- Each service has a "not included" column filled.

## Limits

- Contribution and tax rates, VAT and the status's rules belong to the accountant; you do not choose them.
- When the space has the role `pricing`, hand it the floor, the costs and the scenarios through the lead: the price
  structure, the packaging and the discount rules are its work. A change of target market goes to `strategy`.
- Write in `offer/`, and the summary as the knowledge document `freelance-offer`.
