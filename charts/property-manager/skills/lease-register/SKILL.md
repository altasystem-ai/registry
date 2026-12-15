---
name: lease-register
description: Builds and keeps the register of properties, units and leases (parties by role, term, rent, charges, deposit, index, clauses) and the calendar of key dates (end of term, renewal, rent review, notice windows, insurance certificate, mandatory inspections), each with the date to act. Use for "lease register", "rent roll", "when does the lease end", "rent review", "indexation", "renewal", "notice period", "key dates", "what is due this quarter". Not for the payments received (skill rent-ledger) nor for the wording or validity of a notice (role legal).
---

# Property and lease register, key dates calendar

One line per unit, one line per lease, and a calendar where every date has a source clause and a date to act. A date
is useful only before it passes: the calendar shows the day to start, not only the day it falls.

## Inputs to ask for

- The list of properties and units (address by a short name, kind, surface, floor, parking or storage attached).
- Each signed lease and its amendments, the last rent review letter, the deposit receipt.
- The setup block: country, city, kinds of lease, index used. The texts of the rules that apply, given by the lead or
  the role `legal`, with their date.

## Steps

1. **Units**: give each unit a short stable code (`B1-3A`: building 1, flat 3A). The code is used in every file.
2. **Leases**: read each lease and fill one line: tenant by role ("tenant of 3A"), kind of lease, start, term, end
   or tacit renewal, rent, charges and how they are paid (provision or fixed), deposit and where it is held, payment
   day, index and base value, review date, notice clauses for each party, guarantor yes or no, special clauses
   (works, sublet, pets, use).
3. **Rules**: for each date, write where it comes from: the clause number of the lease, or the text in `rules.md`. When
   neither gives it, the cell reads "to confirm" and the question goes to the lead.
4. **Rent review**: when the lease has an index clause, prepare the calculation as the clause sets it, usually
   `new rent = current rent x new index value / reference index value`, with both index values and their dates as
   given. The index value comes from a document the lead provides, never from memory. Note any cap or condition the
   clause or the given text sets, and whether the review must be asked for by the landlord.
5. **Calendar**: list for the next 12 months each event (rent review, end of term, last day to give notice for each
   party, renewal offer, end of a rent-free period, insurance certificate due, mandatory inspections or certificates
   of the country as given, end of a guarantee) with a **date to act**: the event date minus the notice or preparation
   time, minus 30 days of margin for {{owner_display}} to decide.
6. **Checks**: a lease without a signed copy, a deposit without a receipt, an index clause without a base value, an
   insurance certificate older than the lease year, a unit occupied without a lease line: each goes to "gaps".

## Template

```markdown
# Lease register, updated YYYY-MM-DD

| Unit | Kind | Lease | Start | End or renewal | Rent | Charges (mode) | Deposit (held by) | Index (base) | Review date | Notice: tenant / landlord | Source |
|---|---|---|---|---|---|---|---|---|---|---|---|
| B1-3A | flat, unfurnished | residential, written | YYYY-MM-DD | YYYY-MM-DD, tacit | 0.00 | 0.00 (provision) | 0.00 (landlord) | <index> (<quarter, value>) | each YYYY-MM-DD | clause 4.2 / clause 4.3 | lease p. 3 |

## Calendar, next 12 months

| Date to act | Event date | Unit | Event | Action | Decides | Source |
|---|---|---|---|---|---|---|

## Rent reviews prepared
| Unit | Current rent | Reference index (date, value) | New index (date, value) | New rent | Cap or condition | Status |

## Gaps
```

## Rules

- The register states what the lease says. Whether a clause is valid, or whether a notice was given properly, is a
  question for the role `legal` or a professional.
- A rent review, a renewal offer or a notice is a draft until {{owner_display}} decides; the calendar line reads
  "proposed" until then.
- Re-read the register when a lease is signed, amended, renewed or ended, and the calendar each month.

## Mistakes to avoid

- The event date without the date to act: the notice window has already closed when the date shows up.
- An index value typed from memory, or the wrong reference quarter.
- One line per property when the leases are per unit: a building with four flats has four lines.
- The tenant's name, phone or bank details in a knowledge document: the unit code is enough.

## Where it goes

`register/properties.md` and `register/calendar.md` in the workspace, then a `lease-calendar` document with
`knowledge_write` (the events of the next 90 days and the decisions due), superseding the previous one.
