---
name: trial-conversion
description: Measures the trial-to-paid funnel by trial start cohort - trials started, activated where the data has it, converted to paid within the window, time to convert, conversion by plan, source and size, and the early churn of converted accounts - with the window and denominators fixed so months compare. Use for "trial conversion", "trial to paid", "free to paid", "how many trials convert", "conversion by source", task trial-funnel. Not for the onboarding changes and experiments (the role growth) nor for the sales pipeline (the role revops).
---

# The trial-to-paid funnel

A conversion rate is only comparable when the cohort, the window and the denominator stay the same. This skill fixes
them and reports the same table each month.

## Inputs to ask for

- The trial or sign-up export: account id, trial start date, plan, source or channel, company size if known, trial
  end date, and an activation flag or the first key action date if the product records it.
- The billing export: first paid date and starting MRR per account.
- The trial length and whether a card is required at sign-up (opt-in or opt-out trial): the two convert very
  differently and are never compared.
- For a free plan instead of a trial: the free sign-ups and their upgrade dates.

## Definitions to fix (in `definitions.md`)

- **Cohort**: trials grouped by start month (or week when volume allows).
- **Window**: converted when first paid within trial length + N days (for example 14 days of grace).
- **Denominator**: trials started, excluding duplicates, internal and test accounts (list the rule).
- **Activated**: the action the company chose, written once; if none, this step is left out.

## Steps

1. Clean the trials: remove duplicates (same company, several sign-ups), staff and test accounts; count what was
   removed.
2. For each cohort: started, activated, converted within the window, converted later (shown apart), median days to
   convert, starting MRR of converted accounts.
3. Only report cohorts whose window has closed; the current month is marked "open".
4. Cut by plan, source, size, card required or not, where each group holds about 30 trials or more.
5. Add the 90-day survival of converted accounts: a source that converts well and churns at once is not good.
6. Read: which step loses most, the trend over six closed cohorts, the sources that differ.

## Template

```markdown
# Trial-to-paid funnel, cohorts up to YYYY-MM (definitions vN)

**Trial-to-paid <x %> for the last closed cohort (<n> trials), <+/- n points> on the average of the 6 before.**

| Cohort | Trials | Activated | % | Converted in window | % of trials | Median days | Starting MRR | Paying at 90 days |
|---|---|---|---|---|---|---|---|---|

## By source, plan and size (groups of 30 or more)
## Late conversions (after the window)
## Reading
## Data limits (removed accounts, missing activation data, open cohorts)
```

## Quality checks

- The converted accounts of a month match the "new" accounts of the MRR statement that come from a trial; explain
  the rest (sales-led deals, direct purchases).
- Rates always with their counts.
- Opt-in and opt-out trials never averaged together.

## Mistakes to avoid

- Dividing this month's conversions by this month's trials: they are different people.
- Counting a plan bought after the window as a trial conversion without saying so.
- Treating an activation definition chosen after looking at the data as a finding.

## Where it goes

`trials/YYYY-MM.md` in the workspace. The summary line goes into the month's `saas-metrics-pack`. The funnel goes
to the role `growth`, which owns activation and onboarding.
