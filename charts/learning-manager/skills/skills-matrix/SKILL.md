---
name: skills-matrix
description: Builds and updates the skills matrix of a team (skills per role, a 0 to 4 proficiency scale with observable descriptors, the current and target level of each person, the gaps), then reads it for priorities and single points of knowledge. Use for "skills matrix", "competency map", "who knows what", "gap analysis", "bus factor", "cross-training", "versatility table". Not for a performance review or pay levels (role people), nor for a hiring decision (role recruiting).
---

# The skills matrix and the gap analysis

## When

Task `skills-gap`: once a year before the training plan, when a role changes, when someone leaves, and when the
company starts a new activity.

## Ask for

1. The roles in scope and the people in each (first names only).
2. The work the company must be able to do in the next twelve months (block `goals`), and any new tool, product or
   rule coming.
3. The existing role descriptions, procedures and lists of tasks (to name the skills from the real work).
4. Who can assess: each person for themselves, and their manager. Never a colleague ranking a colleague.

## Steps

1. **List the skills from the work, not from a catalogue.** Start from the tasks of each role: for each task, the
   skill it needs, written as a verb and an object ("quote a custom order", "close the month in the accounting tool",
   "run the weekly backup check"). Twelve to twenty-five skills for a small team; group them by area: core trade,
   tools, customer, management, compliance. Mark the compulsory ones (a licence, a safety rule).
2. **Fix the scale before anyone scores.** Use five levels with a descriptor that can be seen:
   - 0 Not needed or never done.
   - 1 Aware: knows what it is and where to find the procedure; cannot do it alone.
   - 2 With help: does it with a guide or a check by someone else.
   - 3 Autonomous: does it alone, to standard, including usual exceptions.
   - 4 Expert: handles unusual cases, improves the method and can teach it.
   For each skill, write one line saying what level 3 looks like in this company.
3. **Set the target per role, not per person.** For each role and skill, the level the role needs (often 0, 2 or 3;
   4 only where the company needs a reference person). Add a **coverage target** per critical skill: how many people
   must be at 3 or more so that an absence does not stop the work (at least two for anything critical).
4. **Collect two views.** A self assessment and the manager's, on the same scale, with one example per score of 3 or
   4. When they differ by two levels or more, the lead arranges a short conversation; the matrix keeps the agreed
   level and the date. Lou does not settle the difference.
5. **Compute the gaps.** Individual gap = target of the role minus agreed level (only positive gaps count). Coverage
   gap = coverage target minus number of people at 3 or more.
6. **Read the matrix for risk.** A single point of knowledge: a critical skill with one person at 3 or more. An
   expert with nobody at 2 behind them. A skill nobody holds that the goals of the year need.
7. **Rank the gaps** with three questions: how critical is the skill for the goals (high, medium, low), how many
   people are concerned, how soon is it needed. The top five gaps feed the skill `training-needs` or go straight to
   the plan when the cause is plainly a lack of knowledge or practice.
8. **Write** `skills/matrix.md` (named, in the workspace) and the knowledge document `skills-matrix` (counts only).

## Template

```markdown
# Skills matrix, <team>, updated YYYY-MM-DD
Scale: 0 not needed, 1 aware, 2 with help, 3 autonomous, 4 expert (descriptors below)

| Area | Skill | Level 3 looks like | Critical | Target (role) | Coverage target | Ana | Ben | Chloe | At 3+ | Gap |
|---|---|---|---|---|---|---|---|---|---|---|
| Core | Quote a custom order | Quote right first time, incl. options and delays | yes | Sales 3 | 2 | 3 | 2 | 1 | 1 | -1 |

## Risks
- Single points of knowledge: <skill> (only <role>), ...
- Skills needed this year that nobody holds: ...

## Top gaps
| Rank | Skill | Who (roles) | Why it matters | Needed by | Route (training need, path, session, hire) |
|---|---|---|---|---|---|
```

The knowledge document gives, per skill, the number of people at each level, the coverage gap and the risks, with
no names.

## Quality checks

- Every skill is a verb and an object that a manager could watch someone do.
- Every score of 3 or 4 has an example; every level has the date it was agreed.
- The targets come from the roles and the goals, not from the current team.
- The top gaps are five at most; each has a route.

## Rules and limits

- The matrix serves learning and cross-training. It is not a review, a pay argument or a ranking: say so at the top
  of the file, and never pass a person's level to the role `people` for a review.
- A gap that needs a hire, not training, is named for the lead, who may open a role with the role `recruiting`.
- Mistakes to avoid: forty skills nobody updates; scores without descriptors; targets of 4 everywhere; forgetting
  the skills of the owner, who is often the only person holding several.
