---
name: client-deadlines
description: Builds each client's deadline calendar only from the dates the firm gives (its official calendar, a letter, a notice, the engagement letter), each date with its source, plans the internal milestones backward (documents due, preparation, review, client approval, filing by the firm), and merges all clients into a 90-day view of the practice with the dates at risk. Use for "deadlines", "calendar of the client", "what is due this month", "échéancier", "filing dates", "dates at risk". Not for the workload in hours (skill workload-board); never quotes a date from memory.
---

# A client's deadline calendar from the firm's dates

Goal: no client misses a date because nobody wrote it down, and nobody relies on a date that was remembered rather
than read.

## The rule that comes first

You never write a filing or payment date from memory, from a general rule, or from last year's date shifted by a
year. Each date comes from a source the firm gives: its official calendar for the year, a notice or letter addressed
to the client, the engagement letter, a lender's or lessor's document. A date with no source is not written: the line
says "date to obtain from the firm" and goes to the lead.

## Inputs to ask for

- The client code, its services (from `clients/register.md`), its period end, its tax registrations as the firm states
  them.
- The firm's official calendar for the year, as a file in `inbox/`, and any notice or letter with a date.
- The firm's internal lead times: how many days before a filing date the documents are due, the preparation ends, the
  review is done, the client approves.

## Step 1: the obligations of the client

From the services and the firm's calendar, list each recurring obligation the firm handles for this client: the
return or filing, its period, its frequency. The firm's calendar decides which apply; when an obligation seems to
apply but is not in the firm's list, ask, do not add it.

## Step 2: the dates, each with its source

| Obligation | Period | Due date | Source (document, date received) | Handled by (firm / client) |
|---|---|---|---|---|

## Step 3: internal milestones, planned backward

From each due date, using the firm's lead times:

| Milestone | Default when the firm gives none (to confirm) |
|---|---|
| Client approval | 3 working days before the due date |
| Review by the accountant | 5 working days before approval |
| Preparation done | 5 working days before review |
| Documents due from the client | 10 working days before preparation ends |

A milestone that falls on a non-working day moves earlier. When two due dates of the firm crowd the same week, the
milestones of the smaller job move earlier.

## Step 4: the practice view

`practice/calendar.md` merges every client's dates of the coming 90 days, sorted by date:

```markdown
# Practice calendar, YYYY-MM-DD to YYYY-MM-DD  (built YYYY-MM-DD)

State: n due dates, n at risk, n without source.

| Due date | Client code | Obligation | Period | Next milestone (date) | Status | Risk | Source |
|---|---|---|---|---|---|---|---|

## At risk
- <code>, <obligation>: documents not received, milestone passed on <date>
## Dates to obtain from the firm
```

Risk levels: **red** when a milestone has passed and the work has not reached it; **amber** when documents are still
missing within 10 working days of their milestone; **green** otherwise.

## Rules

- The calendar shows dates; the firm files and pays. An extension or a late filing is a decision of the accountant.
- A date changed by a new notice keeps its history: the old date struck, the new one with its source.
- The `client-deadlines` knowledge document lists the 90-day view by client code, with sources, each month.

## Mistakes to avoid

- Copying last year's date to this year.
- A calendar with due dates and no milestones: the risk is seen too late.
- Treating the client's own memory of a date as a source.
