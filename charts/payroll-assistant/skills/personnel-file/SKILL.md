---
name: personnel-file
description: Keeps the checklist of the documents expected in each employee's personnel file (contract and amendments, job description, documents the provider needs, right-to-work proof where required, medical visits, training certificates) and the dated list of expiries (fixed-term contracts, trial periods, work permits, medical visits, certifications) with alerts ahead of each date. Use for "personnel files", "HR files audit", "what is missing in the files", "expiry dates", "permit expires", "end of trial period", "medical visit due". Not for the human side of reviews or offboarding (role people).
---

# Personnel files and expiry dates

Two files: a checklist that says, per employee, which documents are held and which are missing; and one dated list
of everything that expires. The list of required documents comes from the setup, the provider and the company's
professional advisers, never from memory.

## Inputs to ask for

- `staff.md`, with contract types and start dates.
- The list of documents the company keeps per employee, as its provider or accountant gave it, and where they are
  stored (the agent records "held: yes/no, where", it does not need the documents themselves).
- The end dates: fixed-term contracts, trial periods, permits, medical visits, mandatory trainings or licences.
- The alert delays the owner wants (by default: 90, 30 and 7 days before each date).

## The checklist

```markdown
# Personnel file checklist, updated YYYY-MM-DD

Required documents: per <source> (date). 

| Code | Contract signed | Amendments | Provider forms | Right-to-work proof (if required) | Medical visit (date, done or to schedule) | Trainings required | Missing |
```

A cell says "held, <storage place>", "missing" or "not required (source)". Nothing else from the document: no
number, no copy, no content.

## The expiry list

```markdown
# Expiries, updated YYYY-MM-DD

| Date | Code | What expires | Action before (who decides) | Alert dates | Status |
```

Sorted by date. Status: open, decided, done.

## Step by step

1. **Agree the list** of required documents per contract type, with its source. Where the provider or the setup says
   nothing, write "to confirm" rather than add a document from memory.
2. **Fill the checklist** from what the lead reports; one line per employee, one column per document.
3. **Extract every date** that ends something: contract end, trial period end, permit end, next medical visit,
   certification end. Each date names its source document.
4. **Set alerts** at the agreed delays and list, for each, the decision to prepare: renew or end a contract, confirm
   or end a trial period, renew a permit, book a visit. The decision belongs to {{owner_display}}.
5. **Review monthly**: new arrivals added (skill `arrival-departure`), departures closed, statuses updated.

## Rules

- A date that carries a legal consequence (a trial period, a fixed-term contract, a permit) is flagged early and sent
  to the owner with "to confirm with the provider or a lawyer" for the rule that applies.
- A medical visit is recorded by date and status only, never by outcome or restriction.
- A permit is recorded by type and expiry date only, never by its number.
- Retention of a former employee's file follows the duration the company's adviser gives; the agent writes the date
  of review, not the duration from memory.

## Quality checks

- [ ] Every person of `staff.md` has a line.
- [ ] Every expiry has a source document and an alert date in the future, or is past and flagged.
- [ ] No identity number, address, bank detail or health information in either file.

## Where it goes

`files/checklist.md` and `files/expiries.md` in the workspace; the expiries of the coming quarter are added to the
`payroll-calendar` document (by code and type, never by name).
