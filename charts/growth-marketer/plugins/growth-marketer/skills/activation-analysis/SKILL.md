---
name: activation-analysis
description: Analyses activation and onboarding from a cohort export of sign-ups - defines the setup, aha and habit moments from the company's own data, measures time to value and the drop at each onboarding step, finds the action that best separates customers who stay, and proposes onboarding changes as testable hypotheses. Use for "activation", "onboarding", "aha moment", "time to value", "people sign up and do nothing", "trial conversion", "first week". Not for long-term retention curves (skill retention-analysis) nor for a named customer's onboarding plan (the success role).
---

# Activation and onboarding analysis from a cohort export

Activation is the moment a new customer first gets the value they came for. Found from data, it becomes the target of
onboarding; guessed, it becomes a vanity checklist.

## Inputs to ask for

- A cohort export of sign-ups (or first orders) over at least 8 weeks, one row per account: sign-up date, channel,
  plan or trial, and for each candidate key action, the date it first happened.
- A retention flag per account: still active (or still paying) at day 30 or 60, with the definition used.
- The onboarding steps as they are today, described step by step (screens, e-mails, calls), and which steps are
  required.
- Support questions and cancellation reasons from the first weeks, if collected.

## The three moments

| Moment | Meaning | Measured as |
|---|---|---|
| Setup | the customer can use the product (account created, first item imported, payment set up) | share of sign-ups reaching it, and median time |
| Aha | the customer sees the value once (first report sent, first order received, first invite accepted) | share of sign-ups reaching it within N days |
| Habit | the customer repeats the value at the product's natural frequency | the action done K times in the first M weeks |

## Steps

1. **Check the export.** Row count per week, duplicates, accounts created by the team or tests removed, dates in one
   time zone. Write the exclusions.
2. **Onboarding funnel.** For each step, in order: accounts reaching it, share of the previous step, share of all
   sign-ups, median and 75th percentile of time from sign-up. Find the largest drop and the slowest step.
3. **Candidate actions.** List 5 to 10 actions that could mark activation, from the product and from support
   questions.
4. **Find the activation event.** For each candidate and each threshold (did it once, three times, within 1, 3, 7
   days), build a two-by-two table: did it / did not, retained / not retained. Prefer the candidate that covers most of
   the retained accounts while few of those who did it churn anyway. Show the table for the chosen one.
5. **Say what it is not.** This is a correlation: customers who were going to stay may simply do the action more.
   It becomes a cause only when an experiment that pushes people to the action raises retention (skill
   `experiment-design`).
6. **Time to value.** Median days from sign-up to activation, by channel and plan. A long time to value is often the
   lever, more than the share.
7. **Friction list.** For each drop: what the step asks of the customer, what support questions say, what could be
   removed, delayed, done for them or explained.
8. **Hypotheses.** Turn the best three into backlog entries with their expected effect on the activation rate.

## Template

```markdown
# Activation and onboarding  (YYYY-MM-DD, cohorts YYYY-MM to YYYY-MM, export E..)
**Answer.** Activation = <action, threshold, window>. <x %> of sign-ups reach it (n = ..); retention at day 30 is
<a %> for them vs <b %> for the others. Largest drop: <step>.
## Data checks and exclusions
## Onboarding funnel
| Step | Accounts | % of previous | % of sign-ups | Median time | 75th pct time |
## The activation event
| | Retained | Not retained |
| Did <action> | | |
| Did not | | |
Other candidates tested: <list with the same two numbers>
## Time to value by channel and plan
## Friction and hypotheses
| Step | Friction | Hypothesis | Expected effect | Goes to |
## Limits
<correlation, cohorts size, definitions>
```

## Rules and mistakes

- A cohort is read only when its window has passed: a sign-up from last week cannot be "not activated at day 30".
- Small cohorts (under about 100 sign-ups) give rates that move by many points from chance: pool weeks and say so.
- Changing the onboarding is the product's or the owner's decision; e-mail steps are briefed to `email`.
- No individual account appears in the file: counts and rates only.
- Write in `analyses/YYYY-MM-DD-activation.md`; the activation definition goes into `metrics.md` and the growth model.
