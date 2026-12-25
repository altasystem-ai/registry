---
name: role-learning-path
description: Writes the learning path of a role for its first 90 days (what to learn, in what order, through which activities, from which documents and people, and how each stage is checked), reusable for every new person in the role and fit to slot into an onboarding plan. Use for "learning path", "training path for a new hire", "ramp-up", "30 60 90 learning plan", "what should a new <role> learn first", "cross-train someone on". Not for the onboarding logistics (equipment, accesses, buddy, check-ins, probation: role people).
---

# The learning path of a role, 30-60-90

## When

Task `learning-path`: a role is being hired for, a role has changed, or someone moves to a new role. The role
`people` may ask for it to place inside an onboarding plan; it keeps the logistics and the check-ins.

## Ask for

1. The role, and what the person must be able to do alone at day 30, 60 and 90, in the manager's words.
2. The role's skills and targets from `skills/matrix.md`, if the matrix exists.
3. The documents of the role: procedures, manuals, templates, recorded sessions, past examples of good work.
4. The people who hold each skill (roles), and how much time they can give.

## Steps

1. **Turn the 90 days into outcomes**: two to four per stage, each a task done alone to standard ("handles a
   standard customer return from start to end", not "learns returns"). Day 30 is the routine work under supervision,
   day 60 the routine work alone, day 90 the usual exceptions alone and one improvement proposed.
2. **Break each outcome into skills** (reuse the matrix names) and order them: what is used every day first, what
   depends on another skill after it, rare cases last. Leave out what can be looked up when needed: point to the
   document instead.
3. **Choose the activity per skill**, mostly by doing: a guided task on real work, shadowing then being shadowed, a
   short internal course or recorded session, a reading with three questions to answer, a practice case. The common
   70-20-10 idea (most learning on the job, some from others, a little from courses) is a reminder to keep courses
   short, not a ratio to fill.
4. **Space it.** No more than one new area a day in week one. Bring each skill back a few days later with a new case
   (spaced practice), and start each week with five questions on the previous one (retrieval).
5. **Name the source and the person** for each skill: the document, and the role that answers questions.
6. **Write the check of each stage**: a task observed by the manager with a short checklist, a practice case
   reviewed, or a quiz from the skill `assessment-design`. The check says "ready" or "practise more on <skill>",
   never a grade.
7. **List the gaps in material**: a skill with no document and one person holding it is a candidate for a knowledge
   session or a short course; name it for the lead.
8. **Write** `paths/<role>.md` with no name or date, and the knowledge document `learning-path`.

## Template

```markdown
# Learning path: <role> (version YYYY-MM-DD)
Outcomes agreed with: <manager role>

## Day 30: <one-line summary>
| Outcome | Skills (in order) | Activity | Source | Who answers | Check |
|---|---|---|---|---|---|
| Handles a standard return | Read the return policy; Check the item; Refund in the tool | Read + 3 questions; shadow 2 returns; do 3 under review | Returns procedure v3 | Support lead | 3 returns reviewed, checklist |

## Day 60: ...
## Day 90: ...

## Weekly rhythm
Monday: 5 recall questions on last week | Friday: one case reviewed with the manager

## Material missing
- <skill>: no document, held by <role> only. Proposed: knowledge session / short course.
```

## Quality checks

- Every outcome is a task done alone and can be observed.
- Nothing in week one requires a skill that comes later in the path.
- Every skill has a source and a person; every stage has a check.
- The path fits the time the team can give: write the hours asked of each role.

## Limits

- Pre-boarding, accesses, equipment, the buddy, check-ins and the end of probation belong to the onboarding plan of
  the role `people`; this path is the learning part it can include.
- The path describes the role. A version for a named person is made by the role `people` from it.
