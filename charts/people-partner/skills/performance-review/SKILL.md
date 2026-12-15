---
name: performance-review
description: Prepares a performance and growth review cycle: goals written as outcomes, self review then manager review, evidence over recency, a calibration meeting, a growth plan; no forced ranking. Use for "performance review", "annual review", "evaluation", "set goals", "OKR for a person", "growth plan", "calibration". Not for a dismissal or a sanction (the owner and a professional decide).
---

# A review cycle

## When

Task `review-cycle`, at the cadence of `people-setup` (twice a year is the default for a small company; a review at
the end of probation too).

## Ask for

1. The period, the people, their managers.
2. The goals set at the start of the period (or none: then this cycle sets them for the next one).
3. Whether pay is discussed in the same cycle: advise a separate conversation, at least 4 weeks apart.

## Steps

1. **Calendar** (about 4 weeks): week 1 self reviews; week 2 manager reviews; week 3 calibration; week 4
   conversations and growth plans. Send no form before the owner says yes.
2. **Goals as outcomes**: 3 to 5 per person, each "what will be true, how it will be seen, by when". Not tasks.
3. **Self review first**, then the manager's, so the manager reads the employee's view before writing.
4. **Evidence, not recency**: each rating cites at least two examples with dates spread over the period. Ask
   managers to read their one-to-one notes for the whole period before writing.
5. **Calibration**: managers meet for 60 to 90 minutes, read the ratings side by side, and challenge each one with
   "what is the evidence?". Check for recency, halo, similarity and leniency bias, and for gaps by gender, age or
   part time. No quota of ratings and no forced ranking.
6. **Growth plan**: one strength to use more, one or two skills to build, the support given (a course, a mentor, a
   project), a date to look at it again. A course goes to the role `learning`, when the space has it, as a need
   without the rating; its skills matrix is never an input of the review.
7. Write the cycle (calendar and empty forms, no names) to the space as a `review-cycle` document with
   `knowledge_write`; the filled forms stay in `reviews/YYYY-<period>/`.

## Form

```markdown
# Review: <first name>, <role>, <period>
## Goals
| Goal (outcome, by when) | Self: met / partly / not met, evidence | Manager: same, evidence |
|---|---|---|
## What went well (2 examples with dates)
## What to improve (1 or 2, with an example each)
## Overall: below / meets / above expectations (one sentence why)
## Growth plan
- Strength to use more: ...
- Skill to build: ... | Support: ... | Look again on: YYYY-MM-DD
## Goals for next period (3 to 5 outcomes)
```

## Rules

- Three levels of rating are enough for a small team; five invites false precision.
- Nothing in a review surprises the employee: a problem raised for the first time in a review is a manager's failure.
- A "below expectations" with a risk to the job is the owner's matter, with a professional of the country, before
  the conversation.

## Mistakes to avoid

- Rating the last month. Rating the person instead of the outcomes. Ranking people against each other.
- Linking the rating to a raise figure in the same meeting.
