---
name: health-score
description: Scores the health of every customer account from five signals (usage, support load, payment, relationship, outcome reached) on a 0 to 100 scale with green, amber and red thresholds, and says what each colour triggers. Use for "health score", "which accounts are at risk", "how are our customers doing", "monthly health review". Not for the plan to save one account (skill churn-save) nor for the monthly summary to the owner (skill portfolio-note).
---

# The customer health score

A small score, read the same way every month, beats a clever one nobody trusts. Five signals, each scored 0, 10 or
20, give 0 to 100.

## Inputs to ask for

Per account, for the last 30 days and the 30 before: active users against seats or a usage figure the product has;
tickets opened and their severity; invoices paid, late or unpaid; the last contact with the sponsor and its tone;
where the account stands against its success criterion. Ask the lead for one export with these columns. Ask the
support agent for ticket counts if present.

## The signals

| Signal | 20 (good) | 10 (watch) | 0 (bad) |
|---|---|---|---|
| Usage | at least 70% of seats active, or usage stable or rising | 40 to 69%, or down 10 to 30% on the prior month | under 40%, or down more than 30% |
| Support load | 0 to 2 tickets, none severe | 3 to 5, or one severe resolved | more than 5, a severe one open, or the same problem reopened |
| Payment | paid on time | late under 30 days | late 30 days or more, or a dispute |
| Relationship | sponsor reached in the last 60 days, positive | only the champion reached, or neutral tone | no answer in 60 days, sponsor gone, or a complaint |
| Outcome | success criterion reached or on track | behind but moving | no measurable result after 90 days |

Weights may change once the owner has a year of departures to check them against; until then keep them equal.

## Colours and what they trigger

- **Green, 75 to 100**: steady care. Look for a testimonial or an expansion tied to a stated goal.
- **Amber, 50 to 74**: name the weakest signal and one action within 2 weeks; tell the lead.
- **Red, under 50, or any signal at 0 on payment or relationship**: open a thread to the lead the same day and start
  skill `churn-save`.
- A drop of 20 points or more in one month counts as one colour worse, whatever the total.

## Steps

1. Score each account, signal by signal, with the figure behind each score.
2. Mark missing data as missing: a signal without data scores 10 and the account is labelled "incomplete".
3. Compare with last month: list the accounts that changed colour, and why.
4. Write the triggers due, each with an owner and a date.

## Template

```markdown
# Health review YYYY-MM   (N accounts, M incomplete)

| Account | Usage | Support | Payment | Relation | Outcome | Total | Colour | Last month |
|---|---|---|---|---|---|---|---|---|

## Changes of colour
- <account>: green to amber, usage down 35% (from X to Y).

## Actions due
- <account>: <action>, by <date>, <who>.
```

## Mistakes to avoid

- Logins as the only usage figure: count the action that delivers the value.
- A silent account read as a happy one: no tickets and no contact is a warning.
- Changing thresholds month to month: trends become meaningless.

## Where it goes

`health/YYYY-MM.md`, the colours in `accounts.md`, and a knowledge document of kind `health-review`.
