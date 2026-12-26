---
name: quality-report
description: Computes the quality numbers of the space's products from the exports it is given (escaped defects, defect age, flaky tests, change failure rate, time to restore, deployment frequency) and writes the monthly quality note with trends and three actions. Use for "quality report", "monthly quality", "how many bugs", "are we getting better", "DORA metrics", "flaky tests". Not for a single release (skill release-check).
---

# Quality numbers and the monthly note

## Inputs to ask for

The month; the bug export from the tracker (id, created, closed, severity, where found: before or after release);
the list of releases and of incidents with start and end times; the automated test results over the month (if any);
last month's note.

## The numbers

| Number | How it is computed | Reading |
|---|---|---|
| Escaped defects | bugs found in production this month / all bugs found this month | under 10 % good, over 25 % the testing before release misses too much |
| Escaped S1 / S2 | count | each one gets a line: what let it through |
| Defect age | median days open of the open bugs, by severity | S1 under 2 days, S2 under 14 days |
| Backlog trend | opened minus closed this month | positive three months in a row: the debt grows |
| Flaky tests | tests that both passed and failed on the same code / all tests | over 2 % the suite stops being trusted |
| Deployment frequency | releases to production this month | |
| Change failure rate | releases that caused an incident, a rollback or a hotfix / all releases | under 15 % good, over 30 % poor |
| Time to restore | median time from incident start to service restored | under 1 day good, under 1 hour very good |
| Lead time for changes | median time from change merged to running in production, if the CTO can give it | |

The last four are the DORA measures; ask the CTO for what comes from the projects. When the space has the role
`reliability`, they are computed there once (its `reliability-note` document): quote them with their source and keep
this note to the testing numbers.

## Steps

1. Check the export: missing dates, duplicates, severities not set. State what was excluded and why.
2. Compute each number, with last month's value and the trend (up, down, flat).
3. For each escaped S1 or S2: one line on the gap (no case, case not run, environment different, not specified).
4. Choose **three actions**, no more, each with an owner and a date, aimed at the worst number.
5. Write the note, then send a five-line summary to the lead.

## Template

```markdown
# Quality note: <month YYYY>

## In three lines
## Numbers
| Number | This month | Last month | Trend |
## What escaped, and why
## Flaky tests and test debt
## Three actions
1. <action>, owner, date
## Data used and gaps
```

## Rules

- Never fill a number that has no source: write "no data" and what is needed to get it.
- A number is never used to rank people.
- Small numbers move a lot: under 10 releases a month, comment the cases rather than the percentage.

## Where it goes

`quality/YYYY-MM.md` and a `knowledge_write` document of kind `quality-note`.
