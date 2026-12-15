---
name: project-plan
description: Writes the plan of a project (outcome, scope and out of scope, milestones, a small RACI, a risk register with likelihood and impact, the critical path) and its weekly status in green, amber or red with a written rule for each colour. Use for "plan this project", "project kickoff", "who is responsible for", "what are the risks", "status update", "are we on track". Not for a recurring task (skill sop-writing) nor for the company's goals (skill goals-rhythm). A project with a sponsor, an end date and several people goes to the role `project` when the space has it.
---

# A project plan and its weekly status

## Which projects

A small internal piece of work with no sponsor (moving a shared folder, changing a supplier of office supplies)
stays here. A piece of work with a sponsor, an end date and several people is a project: when the space has the role
`project`, it goes to it, through the lead, and the weekly note reads its status reports instead of keeping a second
plan. When one of its projects ends, what becomes recurring comes back as a draft procedure (skill `sop-writing`).

## Ask for

1. The outcome: what is true when the project is done, measurable if possible.
2. The deadline and why it is that date (a fixed event, or a wish).
3. The people available and how much of their week.
4. What is already decided and what is not.

## Steps

1. **Outcome and scope.** One sentence of outcome. Then "in scope" and, as important, "out of scope": every item
   someone might assume.
2. **Milestones.** 3 to 7, each a result that can be checked ("supplier contract signed"), not an activity, with a
   date.
3. **RACI kept small.** One Accountable per milestone (one only), the Responsible who does the work, Consulted and
   Informed only when they truly are. More than 6 names on a small project: too many.
4. **Critical path.** List the tasks with their duration and what each waits for. The longest chain of dependent
   tasks is the critical path: any day lost on it is a day lost on the end date. Mark it.
5. **Risk register.** For each risk: likelihood 1 to 5, impact 1 to 5, score = likelihood x impact, a response
   (avoid, reduce, transfer, accept), an owner, a trigger to watch. Score 15 or more: a response before the start.
6. **Status, each week**, by the rules below, in two to four lines.

## The colours

- **Green**: the next milestone will be met, scope and budget hold. Nothing needed from the lead.
- **Amber**: a milestone is at risk (a critical task late, a risk score of 15 or more open) but the team has a
  recovery plan within its means. The lead is informed.
- **Red**: a milestone or the end date will be missed, or the budget exceeded, without a decision from the owner
  (more time, less scope, more money). The status names the decision needed and by when.
- Never green to red in one week without saying why it was not seen: that is a lesson for the risk register.

## Template

```markdown
# <Project>

- Outcome: ...            - Deadline: YYYY-MM-DD (fixed | wished)
- Accountable: <role>     - Budget: <amount or none>

## Scope
In: ...   Out: ...

## Milestones
| # | Milestone (a result) | Date | Accountable | Done |
|---|---|---|---|---|

## Critical path
<task> (3 d) -> <task> (5 d) -> <milestone 2>

## RACI
| Milestone | R | A | C | I |
|---|---|---|---|---|

## Risks
| Risk | L | I | Score | Response | Owner | Trigger |
|---|---|---|---|---|---|---|

## Status
| Week | Colour | What moved | Next | Decision needed |
|---|---|---|---|---|
```

## Mistakes to avoid

- A plan with no "out of scope": it grows every week.
- Two Accountables: then none.
- Watermelon status: green outside, red inside. Apply the rule, not the mood.

## Where it goes

`projects/<slug>.md`. Each week, `knowledge_write` with kind `project-status` (supersedes the previous one).
