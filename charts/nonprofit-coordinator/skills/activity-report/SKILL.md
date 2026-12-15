---
name: activity-report
description: Builds the association's theory of change in simple form (need, activities, outputs, outcomes, long-term change, assumptions), chooses a small set of indicators with their definition, source, baseline and target, collects them from the activity records, and outlines and drafts the yearly activity report presented to the general assembly and reused for partners. Use for "activity report", "annual report", "impact report", "theory of change", "logic model", "impact indicators", "outcomes", "what did we achieve", "rapport d'activité", "rapport moral", "théorie du changement", "indicateurs d'impact". Not for a funder's own report on a grant (role grants) nor for the financial report (skill treasurer-dashboard).
---

# The yearly activity report and its impact indicators

Members vote on the activity report, partners read it, and grant files reuse it. A good one shows what changed for
the people served, with figures that can be traced. The method follows the logic model used in evaluation practice
(inputs, activities, outputs, outcomes, impact) and a theory of change kept to one page.

## Inputs to ask for

- The year's activities and their records: attendance lists, numbers of people served, sessions held, distributions,
  surveys, feedback, photos with consent.
- The goals set at the last assembly or in the `goals` block.
- Last year's report and indicators.
- The volunteer review (skill `volunteer-programme`), the membership status (skill `members-register`), the
  treasurer's figures for the year (skill `treasurer-dashboard`).
- The indicators a funder expects, when the role `grants` has passed them on.

## Step 1: the theory of change, one page

```markdown
# Theory of change, version YYYY-MM-DD

- **Need**: who faces which problem, where, with the source of any figure.
- **Long-term change**: what is different for them if the association succeeds.
- **Outcomes** (short and medium term): two to four changes in knowledge, behaviour, situation or access.
- **Activities**: what the association does to cause them.
- **Outputs**: what the activities produce and can be counted.
- **Assumptions**: what must hold for activities to lead to outcomes (people come, partners refer, ...).
- **What the association does not claim**: changes it contributes to with others, not alone.
```

Read it from right to left once: "if we do these activities, then these outputs, then these outcomes, because these
assumptions hold". A link that does not hold is shown to the board as a question, not hidden.

## Step 2: the indicator sheet

Five to ten indicators, never more than the association can collect:

```markdown
| Indicator | Level (output / outcome) | Definition (what is counted, how) | Source | Frequency | Baseline (year) | Target | This year | Note |
|---|---|---|---|---|---|---|---|---|
| People supported | output | distinct people with at least one session | attendance lists | monthly | | | | |
| Share who found training or work within 6 months | outcome | of those who completed the course, asked at 6 months | follow-up call log | twice a year | | | | response rate n % |
```

Quality checks for each indicator: specific (one definition), measurable from a named source, owned (who collects),
comparable year on year (same definition), and honest about coverage (response rate, missing months). An indicator
with no data reads "not measured this year" and a plan to measure it.

Outputs are counted; outcomes are measured, usually by a short survey or follow-up. Do not present an output as an
outcome ("200 workshops" is not "200 people changed").

## Step 3: the report outline

1. **The year in one page**: three to five key figures with sources, one story, one word of thanks.
2. **Who we are**: purpose, people served, members, volunteers, staff (counts).
3. **What we did**: by activity, outputs against targets.
4. **What changed**: outcomes against the theory of change, with method and coverage.
5. **How we worked**: volunteers and hours (from records), partners, governance (meetings held, decisions).
6. **The money in brief**: income by source and spending by activity, from the financial report, with a pointer to it.
7. **What we learned and what comes next**: what did not work, the goals for next year.
8. **Thanks**: members, volunteers, donors and funders (named only with consent).

Stories: true, with the person's consent recorded, details changed when needed to protect them, and marked as
illustrative, not as the typical case.

## Rules

- Every figure has its source file and date in a note; figures from different periods are never added together.
- No figure of the report differs from the same figure in the financial report or the grant reports.
- Comparisons with last year use the same definition, or say that it changed.

## Mistakes to avoid

- A list of everything the association did, in calendar order: group by activity and by outcome.
- Twenty indicators collected badly instead of six collected well.
- "Impact" claimed from attendance figures alone.

## Where it goes

`report/theory-of-change.md`, `report/indicators.md` and `report/activity-YYYY.md` in the workspace, then an
`impact-indicators` document with `knowledge_write` (the theory of change and each indicator's latest value and
source), which the roles `grants` and `copy` may reuse.
