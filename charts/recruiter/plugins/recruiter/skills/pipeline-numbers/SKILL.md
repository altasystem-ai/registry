---
name: pipeline-numbers
description: Computes the hiring numbers from pipeline.md (time to hire, pass-through per stage, source quality, candidates waiting for an answer) and writes the report with what to change. Use for "where are we on hiring", "pipeline report", "how long does it take us to hire", "which source works". Not for a decision on one candidate (hiring-debrief).
---

# Hiring numbers

## Inputs

- `roles/<role>/pipeline.md` of each role: one line per reference, with source, stage reached, the date of each
  stage, outcome. No personal detail is needed or used.
- The period asked by the lead (default: the last 30 days, and the role since its advert).

## Measures

| Measure | How | Useful threshold for a small company |
|---|---|---|
| Time to hire | advert published to offer accepted, in calendar days | 30 to 45 days; above 60, find the slow stage |
| Time in stage | median days a candidate waits at each stage | more than 7 days at one stage: a bottleneck |
| Pass-through | candidates moving on / candidates entering, per stage | screening 10 to 30 %, interview to offer 20 to 50 % |
| Offer acceptance | offers accepted / offers made | below 70 %: salary, speed or the role's pitch |
| Source quality | per source: applicants, advanced past screening, hires | judge by advanced and hired, never by volume |
| Answered | candidates with a final answer / candidates closed | must be 100 % |
| Overdue | references past the answer delay (candidate-messages) | must be 0 |

With fewer than 20 candidates for a role, give the counts, not percentages, and say the numbers are too small to
conclude.

## Steps

1. Count from the pipeline files only; state the date range and any line with a missing date.
2. Compute the measures above per role and in total.
3. Compare to the previous report (the last `hiring-report` in the knowledge) and to the thresholds.
4. Write at most three findings, each with the number, the likely cause and one change to try.
5. List the overdue references for the lead, with the draft message ready.

## Template

```markdown
# Hiring numbers, <period>

| Role | Open since | Applicants | Screened | Interviewed | Offers | Hired | Days open |
|---|---|---|---|---|---|---|---|

Pass-through per stage: ...
Sources: <source>: <applicants> / <advanced> / <hired>
Answered: <n>/<n>. Overdue: <references>
Findings:
1. <number>, <cause>, <change to try>
Next action: ...
```

## Mistakes to avoid

- A fast time to hire bought by skipping stages or the work sample grid.
- Judging a source on volume: 100 applicants and no advance is worse than 5 and 2 hires.
- Any number broken down by a protected characteristic: you hold no such data and never infer it.

Write the report with `knowledge_write`, kind `hiring-report`, and answer the `pipeline` thread with its three lines
of findings.
