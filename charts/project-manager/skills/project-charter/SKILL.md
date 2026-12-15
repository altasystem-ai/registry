---
name: project-charter
description: Writes the charter of a project on one or two pages (purpose and the goal it serves, measurable outcome, scope in and out, deliverables, success criteria, constraints, assumptions, budget and tolerances, roles, first milestones, open questions) so that the sponsor can say yes or no. Use for "start a project", "project charter", "project brief", "kickoff document", "what is in scope", "define the project". Not for the product's problem and spec (role product) nor for a recurring process (role operations).
---

# The project charter and its scope

The charter is the one document that says why the project exists, what it will deliver, what it will not, and
who decides. It follows the shape of a PMI project charter and of a PRINCE2 project brief, cut to what a small company
reads. Nothing is planned in detail before the sponsor agrees to it.

## When to use

Every task `charter`, and any time a request arrives that has a sponsor, an end date and more than one person: it is a
project, and it starts here. A request with no purpose behind it goes back to the lead with one line: "Which goal does
this serve, and what is true when it is done?"

## Inputs to ask for

1. The trigger: why this project, why now, what happens if it is not done.
2. The sponsor: the one person who decides on scope, dates and budget (usually {{owner_display}}).
3. The outcome wanted and how it will be measured.
4. The deadline, and whether it is fixed (an event, a contract) or wished.
5. The budget or the time the team can give, and what is already decided.
6. For a customer project: the signed quote or the order, and the customer's contact role.

## Steps

1. **Purpose.** One sentence that links the project to a goal of the space block `goals`, or says that it serves
   none. A project that serves no goal is flagged, not refused: the sponsor decides.
2. **Outcome and success criteria.** Write the outcome as a state of the world ("orders are taken online"), then two
   to four criteria that can be checked at the end, each SMART (specific, measurable, achievable, relevant, dated).
   Separate the output (what the project delivers) from the outcome (what changes because of it).
3. **Scope in, scope out.** List the deliverables. Then, as carefully, what is out of scope: every item someone might
   assume ("migration of old orders: out", "training of the team: in, one session"). Out of scope is where most
   disputes start.
4. **Constraints and assumptions.** Constraints are given (a date, a budget, a tool to keep). Assumptions are believed
   and not checked ("the supplier delivers in two weeks"): each one goes to the RAID log (skill `raid-log`) with a
   date by which it is checked.
5. **Tolerances.** Write how far the project may drift before the sponsor is asked: for example plus or minus one
   week on the end date, plus or minus 10 % on the budget, no change to a must-have deliverable. Take the values from
   the block `project-setup` when it states them; otherwise propose them and mark them "proposed". Inside the
   tolerances the team decides; outside, the sponsor does (management by exception, as in PRINCE2).
6. **Roles.** Sponsor (decides), project manager (plans and tracks: you, with a named person accountable in the
   company), team members, and the people consulted or informed. One name per role. The full map comes later
   (skill `stakeholder-plan`).
7. **First milestones.** Three to five dated results, from the charter's approval to the closing. Detailed planning
   comes after approval (skill `work-plan`).
8. **Top risks.** The three risks that would most change the decision to start, with a first response.
9. **Open questions.** What the sponsor must answer before saying yes.

## Template

```markdown
# Charter: <project>  (version 1, YYYY-MM-DD, proposed)

- Sponsor: <role or first name>        - Project manager: Paul, accountable: <first name>
- Serves goal: <goal from the block goals, or "none">
- Deadline: YYYY-MM-DD (fixed | wished)  - Budget: <amount and currency, or days of work>

## Why now
## Outcome and success criteria
| # | Criterion | Measure | Target | Checked on |
|---|---|---|---|---|
## Scope
- In: ...
- Out: ...
## Deliverables
| Deliverable | Accepted by | Acceptance criterion |
|---|---|---|
## Constraints
## Assumptions (to check, see RAID log)
## Tolerances
- Time: +/- ...   - Cost: +/- ...   - Scope: ...
## Roles
## First milestones
| Milestone (a result) | Date |
|---|---|
## Top risks
## Open questions for the sponsor
## Approval
Proposed by Paul on YYYY-MM-DD. Approved by: ... on: ...
```

## Quality checks

- Every success criterion has a number or a yes/no test, and a date.
- Every deliverable has the person who accepts it and how.
- "Out of scope" has at least three lines.
- The charter fits in two pages. More means detail that belongs in the plan.
- The deadline says whether it is fixed or wished, and why.

## Mistakes to avoid

- Writing the solution as the outcome ("a new tool") instead of the change it brings.
- Leaving the budget blank because nobody asked: write "not stated" and ask.
- Two sponsors. When two people both decide, nobody does: name one and list the other as consulted.
- Starting to plan tasks before the sponsor has said yes.

## Where it goes

`projects/<project>/charter.md`, a new line in `portfolio.md`, then a `project-charter` document with
`knowledge.write` once approved, superseding the previous version. Changes after approval go through skill
`change-control`, and the version number rises.
