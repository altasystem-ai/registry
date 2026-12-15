---
name: venue-suppliers
description: Compares venues and event suppliers (caterer, audiovisual, stand builder, photographer, transport) from the quotes and offers placed in the workspace - requirements sheet, quotes normalised on one basis, weighted scoring, contract terms to check, questions for a site visit - and recommends one with its conditions. Use for "compare these venues", "which caterer", "compare the quotes", "is this quote complete", "what to ask the venue", "site visit checklist". Not for long-term purchasing contracts (role purchasing) or the budget table itself (skill event-brief).
---

# Comparing venues and suppliers from quotes

A cheaper quote is often a smaller scope. Compare on the same need, the same headcount and the same terms.

## Inputs to ask for

- The brief: date, headcount (expected and maximum), format, accessibility and safety needs, budget line.
- The quotes, offers, floor plans and terms placed in `inbox/`, each with its date and validity.
- The criteria that matter to {{owner_display}} beyond price (location, image, flexibility, sustainability).

## Steps

1. **Requirements sheet.** Before reading any quote, write the need: date and hours (set-up, event, take-down),
   headcount and layout (theatre, classroom, cabaret, standing), rooms, catering service, audiovisual, internet,
   access and transport, step-free access and accessible toilets, storage, deliveries, noise or end-time rules.
   Mark each item must-have or nice-to-have.
2. **Read each quote against the sheet.** For each requirement: included, extra (with price), missing, unclear.
   An unclear item becomes a question to the supplier, written in the comparison.
3. **Normalise.** Bring every quote to the same basis: same headcount, same hours, same services, taxes and service
   charges added, mandatory extras added (cleaning, security, technician, corkage, minimum spend). Write the
   adjustment and its source line by line.
4. **Terms.** For each quote, extract: validity of the quote and of the option; deposit and payment schedule;
   cancellation scale (what is owed at each date); attrition (how far numbers can drop before paying anyway); date of
   final numbers; exclusive suppliers imposed by the venue; insurance required; force majeure wording; what happens
   if the venue is unavailable.
5. **Score.** Must-haves are pass or fail: a fail removes the option, whatever its price. Then score the
   nice-to-haves and the soft criteria from 1 to 5 with weights agreed with the lead (summing to 100); price is one
   criterion, scored on the normalised total. Show the scores and the reason for each.
6. **Recommend.** One option, the conditions to ask for before signing (a lower deposit, a later final-numbers date,
   a softer cancellation scale), and the runner-up.
7. **Site visit.** If a visit is planned, the questions and the things to see (below).

## The comparison

```markdown
# <Event>: comparison of <venues | caterers | ...>, YYYY-MM-DD
## Requirements (M must-have, N nice-to-have)
| Requirement | M/N |
## Coverage
| Requirement | Option A | Option B | Option C |
|---|---|---|---|
| ... | included / extra <amount> / missing / unclear |
## Normalised total (same basis: <headcount, hours, services>)
| | A | B | C |
| Quoted total | | | |
| Adjustments | <line: amount, source> | | |
| Normalised total incl. tax | | | |
## Terms
| | A | B | C |
| Quote valid to / option to | | | |
| Deposit and schedule | | | |
| Cancellation scale | | | |
| Attrition and final numbers | | | |
| Imposed suppliers, insurance | | | |
## Score (weights agreed YYYY-MM-DD)
| Criterion | Weight | A | B | C |
## Recommendation
<option>, because ... Conditions to ask before signing: ... Runner-up: ...
## Questions for the suppliers
```

## Site visit checklist

Access by public transport and car, parking, deliveries and loading; step-free route from the street to every room,
lifts, accessible toilets, hearing loop; capacity of each room in the chosen layout as certified; emergency exits and
assembly point; daylight, blackout, heating and cooling, noise from outside; power points and their load, internet
measured on site, mobile coverage; cloakroom, storage, green room for speakers; signage allowed; the contact on the
day and their hours.

## Checks

- No option is recommended that fails a must-have.
- Every number comes from a quote line or is marked as an assumption.
- Quotes past their validity date are marked "to renew".

## Limits

You read quotes and contracts for event logistics; you do not give legal advice on their clauses. A clause that
looks unusual is flagged for {{owner_display}} and, where needed, a lawyer. You request no quote and place no option:
the questions and requests are drafts for the lead.

## Where it goes

`events/<date>-<name>/compare-<what>.md`. Answer the thread with the recommendation, its normalised total, the
conditions to ask, and the date the option or quote expires.
