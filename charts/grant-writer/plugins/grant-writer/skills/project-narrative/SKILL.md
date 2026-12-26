---
name: project-narrative
description: Writes the narrative of a funded project in the logic evaluators expect (need with evidence, SMART objectives, the chain from activities to outputs, outcomes and impact as a logical framework or theory of change, the work plan in work packages with deliverables, milestones and a timeline, the team and partners, risks and their mitigation, indicators with baseline and target, sustainability after the grant), and the technical description of research work for a tax credit file. Use for "project description", "write the narrative", "objectives", "work plan", "impact", "logframe", "theory of change", "description du projet", "plan de travail", "dossier technique". Not for the outline against the grid (skill application-outline) nor for the budget (skill grant-budget).
---

# The project narrative: need, objectives, work plan, impact

A funder pays for a change, not for activities. The narrative shows the chain: a need that is proven, objectives that
can be measured, work that leads to them, and an impact that lasts. The method follows the logical framework
approach and the theory of change used by most public and private funders, kept to what a small structure can show.

## Inputs to ask for

- The project sheet and the outline (skill `application-outline`), with the length of each section.
- Evidence of the need: figures with their source and date, studies, letters from beneficiaries or customers, the
  structure's own data. The lead fetches public figures; none is written from memory.
- The team and the partners (roles, time on the project, what each brings), the timeline, the budget draft.

## The chain to write

1. **Need**: who has the problem, how many, where, since when, with what consequence, and why existing answers are
   not enough. Each statement with its source. One paragraph on the state of the art or of the field when the call is
   about research or innovation.
2. **Objectives**: one general objective (the change the project contributes to) and two to four specific objectives
   (what the project itself achieves), each SMART: specific, measurable, achievable, relevant, time-bound.
   "Improve access" is not an objective; "120 people trained by month 18, 70 % of them in work six months later" is.
3. **Logic**: activities produce outputs (what is delivered), outputs lead to outcomes (the change for the
   beneficiaries or the market), outcomes contribute to impact (the long-term change the funder seeks). Write the
   assumptions between each step: what must hold true for the next step to follow.
4. **Work plan**: work packages, each with a lead, its tasks, its months, its deliverables (a report, a prototype, a
   training) and its milestones (a decision point with a verifiable criterion). A timeline by month or quarter. The
   person-months per package match the staff costs of the budget.
5. **Team and partners**: who does what, why they can, the time each spends. A partner named has agreed in writing.
6. **Risks**: five to eight risks (technical, people, partners, money, timing, uptake), each with likelihood,
   effect and mitigation. A project with no risk written is less credible, not more.
7. **Indicators**: for each objective, an indicator, its baseline, its target, its source of verification and when it
   is measured. These become the content of the reports after the award.
8. **Sustainability and dissemination**: what continues after the grant, who pays for it, how results are shared or
   exploited, as the call asks.

## Logical framework

```markdown
| Level | Description | Indicators (baseline, target) | Source of verification | Assumptions |
|---|---|---|---|---|
| Impact | ... | ... | ... | |
| Outcome (specific objective) | ... | ... | ... | ... |
| Outputs | ... | ... | ... | ... |
| Activities | ... | means: staff, costs (budget lines) | ... | ... |
```

## Work plan

```markdown
| WP | Title | Lead | Months | Person-months | Deliverables (month) | Milestone (criterion, month) |
```

## Research tax credit: the technical file

When the structure claims a research or innovation tax credit, the accountant files the claim; the technical file
explains the work. Write it per operation, from the lab notebooks, specifications, test results and timesheets
given: the state of the art at the start and its sources, the scientific or technical uncertainties, the work done
to remove them (hypotheses, trials, failures included), the results and the knowledge gained, the people and the
time spent. Use the scheme's own criteria from its current text. List the records to keep for a possible audit.

## Rules

- Every figure has a source and a date. Every partner, result or letter named exists in a file.
- The narrative, the work plan, the indicators and the budget tell the same story: same months, same people, same
  deliverables.
- Write in the call's language, in short paragraphs, with the grid's words. No inflated adjectives.

## Mistakes to avoid

- Activities presented as results ("we will organise ten workshops" is an output, not an outcome).
- Impact claims with no path from the outputs, or no way to measure them.
- A work plan that ends on the last day with no slack for delays.
- Describing as new what is already done, when costs before the start are excluded.

## Where it goes

`projects/<project>.md` for the project's master narrative, `calls/<call>/draft.md` for the version fitted to a call,
and sections worth reusing proposed to the library (skill `section-library`).
