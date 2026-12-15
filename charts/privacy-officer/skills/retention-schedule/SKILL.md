---
name: retention-schedule
description: Builds the retention schedule of a small company from its record of processing: per kind of personal data, the trigger event, the active period, the archive period with its legal reason, the end action (delete, anonymise) and the system where it is applied, and plans the yearly purge review. Use for "retention", "how long can we keep", "data retention policy", "purge", "storage limitation", "durées de conservation", "when to delete old customers". Not for one person's erasure request (skill rights-requests).
---

# The retention schedule

Personal data is kept in a form that identifies people no longer than the purpose needs (Article 5(1)(e)). A
schedule turns that principle into dates a person can apply in each tool.

## Inputs to ask for

- The record of processing (skill `processing-record`): each processing gives one or more lines.
- The country, and the texts that set minimum periods (accounting and tax, labour and payroll, anti-money laundering
  when it applies, limitation periods for claims). The lead drops them in `inbox/`; until then every legal period is
  "to confirm with a professional".
- The guidance of the supervisory authority on usual periods (prospects, candidates, video surveillance), if it
  publishes one.
- How each tool deletes: automatic rules, manual deletion, backups and their cycle.

## Steps

1. **One line per kind of data and purpose**, from the record (the same data may have two lines: a customer's
   contact for the contract, the same contact for marketing).
2. **Trigger event**: what starts the count (end of contract, last purchase, last contact, end of employment,
   rejection of a candidate, date of the invoice, end of the financial year).
3. **Active period**: how long the data is needed for the purpose itself, written with its reason.
4. **Archive period**, only with a legal reason: a legal obligation (named, "to confirm") or the limitation period
   for a possible claim. Archives are separated, with access limited to the people who need them.
5. **End action**: delete, or anonymise for statistics (anonymised means no one can be identified again by any
   reasonable means; pseudonymised data is still personal data).
6. **Where and how**: the system, the rule or the person who applies it, the frequency, what happens in backups (the
   data expires with the backup cycle, and is not restored into live systems).
7. **Review**: a yearly purge review, with the evidence kept (the date and the counts deleted, never the data).

## Template

```markdown
# Retention schedule, version N, YYYY-MM-DD

Country: <...>. Legal periods to confirm: <list>. Next purge review: <YYYY-MM-DD>.

| Record ref | Data | Purpose | Trigger | Active period (reason) | Archive period (legal reason, "to confirm") | End action | System and how applied | Owner |
|---|---|---|---|---|---|---|---|---|
| P01 | invoices and their customer data | accounting | end of financial year | 1 year | <period set by the accounting or tax law> | delete | accounting tool, yearly | finance |
| P03 | prospects never answered | marketing | last contact | <period from the authority's guidance> | none | delete | CRM rule | sales |
| P07 | unsuccessful candidates | recruitment | rejection | <period, or longer with consent> | none | delete | recruitment tool | hiring manager |

## Purge reviews
| Date | Lines applied | Counts deleted or anonymised | Exceptions (legal hold) | By |
```

## Quality checks

- Every line of the record has a retention, and the privacy notice quotes this schedule.
- No "indefinitely", no "as long as needed" without a trigger and a period.
- Every archive period names a reason, legal or a claim period; no archive "in case".
- A legal hold (a dispute, an inquiry) suspends deletion for the data concerned only, and is written down.

## Limits

You propose periods and their reasons; {{owner_display}} decides, and national legal periods are confirmed by a
professional. You delete nothing: the owner of each tool applies the schedule and reports the counts.

## Where it goes

`retention/schedule.md` in the workspace; the schedule as a `retention-schedule` document with `knowledge_write` when
it changes. Answer the thread with the lines added or changed, the legal periods still to confirm, and the next
purge date.
