---
name: yearly-review
description: Prepares the yearly pedagogical and commercial review of a training provider from its records: sessions, learners, learner-hours, completion and assessment results, satisfaction at the end and later, complaints and improvements, revenue by course and client type from invoices, fill rate and cancellations, and the decisions per course for next year. Use for "yearly review", "annual report", "bilan pedagogique", "how did the year go", "which courses to keep". Not for the accounts (role bookkeeping); a statutory return is filled by the owner or the accountant from the official form.
---

# The yearly pedagogical and commercial review

One document that says what was taught, to whom, how well, and what it brought in, then what to keep, change, stop
or start. Every figure comes from a record of the year and names it.

## When

Task `yearly-review`: after the year closes, before planning the next catalogue, or before a surveillance audit.

## Ask for

1. The year, `registers/sessions.md` and the session records.
2. The satisfaction analyses of the year, the assessment results, the improvement log.
3. The invoices or the sales export, the quotes sent if exported, the cancellations.
4. The goals set last year, and the official form of any statutory return in the country, if one applies.

## Steps

1. **Activity**: sessions held and cancelled, by course and format; learners trained (count each learner once per
   course); learner-hours (sum of hours attended); share of open and in-company sessions.
2. **Pedagogy**: completion rate (learners with full attendance / learners started), assessment results per
   objective where scored, satisfaction at the end and later with response rates, the main themes of open answers.
3. **Quality**: complaints and incidents with their outcome, improvements made and their effect, state of the
   quality file and the audit findings.
4. **Commercial**, from invoices: revenue by course, by client type (individual, company, public funder) and by
   format; fill rate (learners / maximum per session); cancellations and their reasons; repeat clients; quote
   conversion only if the quotes are exported. Amounts are as invoiced, without tax, in the currency of the books;
   any difference with the accounts goes to the role `bookkeeping`.
5. **Per course decision**: a line per course with its sessions, learners, satisfaction, results, revenue, and a
   proposal: keep, improve (what), retire, or a new course suggested by demand. The owner decides.
6. **Goals**: last year's goals and how they went; three to five goals for next year, each measurable from the
   records.
7. **Statutory return**: when the setup names one, list the fields of the official form placed in the workspace and
   the figure of the review that feeds each, with "to confirm with the accountant" where the definitions differ.

## Template

```markdown
# Yearly review YYYY, written YYYY-MM-DD. Sources: registers/sessions.md, surveys/..., inbox/<sales export>

## Activity | Sessions held / cancelled | Learners | Learner-hours |
## Pedagogy | Completion | Objectives reached | Satisfaction end (n) | Later (n) |
## Quality: complaints, improvements, audit
## Commercial | Course | Revenue | Client type | Fill rate | Cancellations |
## Courses: keep / improve / retire / new, proposed
## Goals: last year, next year
## Statutory return: fields and sources (if any)
```

## Quality checks

- Totals in the tables add up and match the register.
- Every rate gives its numerator and denominator; small numbers stay counts.
- No learner is named; revenue by client is shown only by type unless the owner asks otherwise.

## Limits

- Julia files nothing with an authority and does not close the accounts.
- Market trends or competitors are outside this review: they come from documents placed in the workspace or from the
  role `research` when the space has it.
