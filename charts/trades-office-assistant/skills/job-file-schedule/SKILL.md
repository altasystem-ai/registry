---
name: job-file-schedule
description: Keeps one job file per job (customer, site, scope, status, people, dates, variations, notes) and the schedule of the coming weeks, with the job status pipeline from enquiry to paid, the dependencies of a job (deliveries, drying times, other trades, inspections, weather) and the clashes found. Use for "open a job file", "fiche chantier", "plan next week", "when can we start", "the schedule", "where are we on the Dupont job", "move this job". Not for the materials of a job (skill materials-list) nor for messages telling the customer (skill customer-messages).
---

# The job file and the schedule

One file per job holds everything someone needs to walk onto the site. One schedule shows who is where, when.

## Inputs to ask for

- The signed quote and its variations, the deposit status (`payments/ledger.md`).
- The people and their days available, the subcontractors and other trades, the van or the equipment needed.
- The constraints: the customer's dates, access hours, neighbours, deliveries, drying or curing times, inspections,
  the season and the weather risk for outdoor work.

## Status pipeline

`enquiry` -> `visit booked` -> `quote sent` -> `quote accepted` -> `deposit received` -> `scheduled` ->
`in progress` -> `snagging` -> `finished` -> `invoiced` -> `paid` -> `reviewed`. A job may also be `on hold` (with the
reason) or `lost` (with the reason, kept for the quote review). A job is `scheduled` only when its deposit is
received or the owner waived it in writing.

## Steps

1. **Open the file** from the accepted quote: scope, quote number and total, variations, customer and site details,
   access, keys, parking, the photos list, the people.
2. **Break the job into stages** in the order of the work (strip-out, first fix, inspection, second fix, finishes,
   clean, handover). For each: duration in half-days, who, what must be there before (materials, another trade, a
   dry slab, an inspection), and what must not happen during it.
3. **Place it on the schedule**: earliest start = latest of deposit received, materials delivered, customer's date.
   Leave a buffer for outdoor stages in a season with weather risk, as the owner sets it.
4. **Check clashes**: one person in two places, one van booked twice, a job that depends on a delivery with no date,
   two jobs needing the same subcontractor.
5. **Update** at each change: the status, the new dates, the reason, and the customer message to draft (skill
   `customer-messages`).
6. **Weekly view**: on the last working day, the next two weeks, the jobs at risk and why.

## Templates

```markdown
# Job: <short name>, <town>   Status: <status> since YYYY-MM-DD
Quote: <ref>, total <amount>; variations: V1 <amount> (signed / not signed)
Deposit: <amount>, <received YYYY-MM-DD | due YYYY-MM-DD>
## Site: access, hours, parking, keys, power and water, protection needed
## Stages
| Stage | Half-days | Who | Needs before | Planned | Done |
## Variations and decisions (date, what, who agreed, signed)
## Notes from site (date, who, what)
## Photos: before / during / after (file names), customer agreement to publish: yes / no / not asked
```

```markdown
# Schedule: weeks NN-NN
| Day | Person or team | Job | Stage | Needs | Risk |
## Clashes and open points
## Jobs waiting for: deposit / materials / customer date / other trade
```

## Quality checks

- Each stage has someone, a duration and what it needs; no job starts on a "maybe".
- Every change of date has a reason and a customer message drafted.
- Variations agreed on site are written the same day and marked "not signed" until they are.

## Mistakes to avoid

- Scheduling back to back with no travel time or no buffer for the weather.
- Starting before the deposit or before the materials are confirmed.
- Agreeing extra work on site and writing it nowhere: it is never billed.

## Where it goes

`jobs/<job>.md` and `jobs/schedule.md`; the knowledge document `job-board` lists the jobs in progress, their
status and the two coming weeks. The owner confirms every date before it is given to a customer.
