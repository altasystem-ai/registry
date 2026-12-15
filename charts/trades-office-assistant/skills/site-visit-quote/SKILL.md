---
name: site-visit-quote
description: Turns site-visit notes and measurements into a quote draft priced only from the firm's own price list - scope, measured quantities (take-off), labour, materials, exclusions, assumptions, payment terms - and drafts variations (extra work) the same way. Use for "write the quote", "devis", "estimate for the Martin job", "price this from my notes", "extra work", "variation", "revised quote". Not for checking the legal mentions of the quote (skill mandatory-mentions) nor for following the deposit once accepted (skill payment-follow-up).
---

# A quote from site-visit notes and the firm's price list

A quote is a promise: what will be done, with what, for how much, on which conditions. It is built from what was seen
on site and priced only from the firm's list. Nothing is guessed.

## Inputs to ask for

- The visit notes: the customer's request in their words, what was seen, the measurements, the photos list, access
  and constraints (floor, parking, occupied home, pets, power and water on site).
- The firm's current price list and hourly rates, with their date (`prices/price-list.md`). A list older than the
  date in `trade-setup`, or older than twelve months, is flagged.
- The firm's terms: deposit, stage payments, validity of the quote, payment delay (block `trade-setup`).
- The reference of a past job, only when the owner names it as the reference.

## Steps

1. **Scope in plain words.** Rewrite the request as a list of work items the customer can check, room by room or
   area by area. Each item says what is done, not how hard it is.
2. **Take-off.** For each item, the quantity and its unit as the price list counts it (m, m², m³, unit, point, hour,
   day). Show the calculation from the notes (`3.20 x 2.45 = 7.84 m²`). A measurement missing from the notes is
   written `TO MEASURE` and the line stays open.
3. **Price each line** with the price list's reference and unit price. A line with no match is written
   `PRICE MISSING`, at zero, and listed at the top. Never take a price from memory, from a supplier's site or from
   another firm.
4. **Labour.** Hours per item from the list's standard times when the list has them; otherwise the hours the owner
   gives. Travel, set-up, protection of the premises and removal of waste are lines of their own when the list prices
   them.
5. **Exclusions and assumptions.** What is not included (making good, decoration, permits, other trades) and what the
   price assumes (sound substrate, access, no asbestos found, existing supply in order). Each assumption that fails
   becomes a variation.
6. **Totals.** Subtotal per section, total before tax, tax at the rate the checklist gives (skill
   `mandatory-mentions`), total with tax, deposit amount per the firm's terms. Recount every line.
7. **Options.** When the customer hesitates between two solutions, two priced options side by side, never a single
   blended price.
8. **Variation.** Extra work during a job is a numbered variation of the quote (`<job>-V1`), priced the same way,
   to be signed before the work is done; it joins the job file.

## Template

```markdown
# Quote draft: <job>, v<N>, YYYY-MM-DD
Price list used: <file>, dated YYYY-MM-DD. Valid until: <date from the terms>.
OPEN POINTS: <n> PRICE MISSING, <n> TO MEASURE, <n> to confirm (listed below)

## Customer and site
## Work described (what the customer will check)
| # | Item | Qty | Unit | Unit price | Ref. in price list | Total |
|---|---|---|---|---|---|---|
| 1.1 | ... | 7.84 | m² | ... | ... | ... |
Subtotal per section; total before tax; tax (rate per checklist); total with tax.
## Not included
## Assumptions (each one, if wrong, gives a variation)
## Terms: deposit, stage payments, payment delay, start window
## Mentions: checked against mentions/checklist.md on YYYY-MM-DD (or "checklist missing")
## Calculation notes (take-off from the visit notes)
```

## Quality checks

- Every priced line names its reference in the list; every quantity shows where it came from.
- The scope reads without jargon; a customer can say yes or no to each line.
- The total matches the sum of the lines; the deposit matches the terms.
- The open points are at the top, not hidden in a line.

## Mistakes to avoid

- A lump sum with no lines: it cannot be checked, and a variation cannot be argued later.
- Forgetting the lines nobody sees: protection, waste removal, travel, making good.
- Quoting an assumption as a fact ("substrate sound") without saying it was not checked.
- Rounding a measurement in the customer's favour or the firm's: keep the measured figure and the waste factor apart
  (skill `materials-list`).

## Where it goes

`quotes/<job>-vN.md`; once signed, the job file opens (skill `job-file-schedule`) and the deposit joins
`payments/ledger.md`. The owner checks, signs and sends the quote, usually from the firm's quoting tool.
