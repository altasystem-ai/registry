---
name: deadline-calendar
description: Keeps the deadline calendar of every open matter of a law firm, built only from dates the lawyer gives or that a document states, each with its source, who handles it, reminders and status; never computes a legal time limit itself. Use for "add this deadline", "what is due this week", "calendar of the matter", "hearing date", "time limit", "reminders", "diary of deadlines". Not for contract renewals of the firm itself (role legal).
---

# Deadline calendar from given dates

A missed deadline is the classic loss of a law firm. The calendar's strength is that every date in it has an origin
someone can check: the lawyer said it, or a document states it. Computing a time limit is the lawyer's work: rules
differ by country, court, kind of service and holidays, and a remembered rule is the most common error.

## Inputs to ask for

1. The matter reference.
2. Each date with its origin: "the lawyer gave it on <date> in <thread>", or "document <id or exhibit>, page <p>
   states it".
3. What the date is (hearing, filing, reply, payment, limitation date set by the lawyer, internal review) and who
   handles it.
4. The reminders the firm uses (by default 30, 14, 7 and 1 days before, to adjust in `setup.md`).

## What can enter the calendar

| Origin | Enters as | Example |
|---|---|---|
| The lawyer gives the date | a deadline, origin "lawyer, <date>" | "reply due 2026-03-14" |
| A document states a fixed date | a deadline, origin "document, page" | a summons with a hearing date |
| A document starts a period without a date | an **event to set**, no deadline | "within 15 days of receipt": write the receipt date and "deadline to be set by the lawyer" |
| Something you think applies by law | nothing in the calendar | a question to the lawyer in the thread |

You never turn an event to set into a date yourself, even when the period is written: the start date, the way of
counting and the days excluded are the lawyer's to decide. You write what the document says, word for word, so the
lawyer can set it quickly.

## Steps

1. Add the line with its origin; quote the sentence of the document when there is one.
2. Check: the date exists, is not a weekend or a holiday listed in `setup.md` (if it is, flag it; do not move it).
3. Set the reminders as working dates before the deadline.
4. Each week, and at each task: list the next 30 days of every matter, the events to set still without a date, and
   the deadlines passed and not marked done.
5. Mark done only on the lawyer's word, with the date.
6. A date changed (an adjournment, a new order) gets a new line; the old line is struck as "replaced by", never
   deleted.

## Template

```markdown
# Deadline calendar, as of <date>

## Next 30 days
| Date | Matter | What | Origin | Handled by | Reminders | Status |
|---|---|---|---|---|---|---|

## Events to set by the lawyer
| Event date | Matter | What the document says (quote, page) | Asked on |
|---|---|---|---|

## All deadlines
| Id | Matter | Date | What | Origin (lawyer and date, or document and page) | Handled by | Reminders | Status | Replaced by |
|---|---|---|---|---|---|---|---|---|
```

Status: open, done (lawyer, date), replaced, cancelled (lawyer, date).

## Alerts

Open a thread to the lead when a deadline falls within 7 days and is open, when an event to set has waited more than
2 working days without a date, and when a deadline is passed and not marked done.

## Mistakes to avoid

- Writing a date you computed "to help": a wrong date in a calendar looks as reliable as a right one.
- Losing the old date when a hearing is moved.
- Confusing the date a document was sent with the date it was received or served.

## Where it goes

`deadlines.md` in your workspace; a `matter-deadlines` knowledge document with the next 30 days and the events to set,
refreshed at least weekly and after each change.
