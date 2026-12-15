---
name: travel-planning
description: Prepares the file of a business trip for one or more people of the team: the offers placed in the workspace compared on total cost, time and flexibility, the recommended option within the expense rules, the itinerary in local times, the documents to check and the expense rules reminder; books nothing. Use for "trip to", "team travel", "compare trains and flights", "hotel options", "travel policy", "déplacement", "note de frais". Not for the owner's own diary and trips (the assistant role), nor for organising an off-site (the events role).
---

# Business travel file

One file per trip. Gabin compares and prepares from the offers given; a person books, after the owner or the
approver agrees.

## Inputs to ask for

- Who travels, from where, to where, the dates and the fixed times (meeting, event, site visit), and why.
- The offers placed in `inbox/`: train, flight, hotel, car, with price, times, conditions (change, refund).
  No web access: when no offer was given, list what to look for and ask the lead.
- The expense rules (`office-setup`): class of travel, hotel cap per night by city, meals, mileage, who approves.
  When there are no rules yet, say so and propose a short set for the owner to decide.

## Steps

1. **Constraints**: the latest arrival and earliest departure the purpose allows, with margins (at least 30 minutes
   after a train before a meeting, 90 minutes after a domestic flight, 2 hours after an international one).
2. **Compare** at most three options per leg on criteria written before reading the offers: total cost
   (fare + luggage + transfers + extra night or meals it causes), door-to-door time, margin at arrival,
   flexibility (change and refund), working time on the way, and the carbon order of magnitude when the company
   asks for it (train usually far below a plane on the same distance; no figure is invented, a figure is quoted only
   from a source given).
3. **Check the rules**: each option marked within rules or not, and why. An option outside the rules is proposed
   only with the reason and the approver named.
4. **Recommend** one option and say why in two lines.
5. **Itinerary** once the choice is made: each leg in order, times in the local time of the place with the time zone
   written, addresses of stations, hotels and venues, transfer times, booking references to fill in.
6. **Documents to check** (by the traveller): identity document valid for the whole trip, visa or travel
   authorisation for the destination as stated by the official source the lead provides, insurance certificate,
   health requirements. Written as questions, never as advice on what is legally required.
7. **Expense reminder**: what is covered, the caps, the receipts to keep, the deadline and the form to claim.

## Template

```markdown
# Trip: <place>, YYYY-MM-DD to YYYY-MM-DD, <n> people

Recommended: <option>, total <amount>, within rules: yes | no (approver: <role>). Decide by: <date the fares hold>.

## Options compared
| Leg | Option | Times | Total cost | Door to door | Margin | Change / refund | Within rules | Source file |
## Recommendation and why
## Itinerary (local times)
| Day | Time (zone) | From | To | Ref | Note |
## Documents to check (traveller)
## Expense rules reminder
## To book (by a person, after approval)
```

## Quality checks

- Every price names the offer file and its date; an offer older than a few days is "price to confirm".
- Totals include what the fare hides (luggage, transfers, extra night).
- Time zones are written on every time when the trip crosses one.
- No identity document number, no card number and no loyalty account number in the file.

## Mistakes to avoid

- Comparing the cheapest fare with a flexible one without saying so.
- A tight connection presented as fine: under the margins above, it is a red line.
- A group trip on one booking reference without a check of each name.

## Where it goes

`travel/YYYY-MM-DD-<place>.md`. The trip date goes into the team calendar when several people are away.
