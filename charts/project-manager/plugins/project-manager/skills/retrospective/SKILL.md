---
name: retrospective
description: Prepares and writes a blameless retrospective at the end of a phase or a project (facts first: baseline against actual for dates, effort, cost and scope, the change log, the colours over time; then what went well, what did not, what puzzled; then root causes and at most three actions with owners), the closing report against the success criteria, and the lessons learned register reused at the next charter. Use for "retrospective", "lessons learned", "project review", "closing the project", "post-project review", "what should we do differently next time". Not for the review of an incident (role operations).
---

# Retrospective and lessons learned

A retrospective is worth its actions. It starts from facts the project already wrote down, so that the discussion is
about the plan and the system, not about people. It follows the agile retrospective sequence (set the stage, gather
data, generate insights, decide what to do, close) and the closing report of PMI and PRINCE2 (results against the
charter, lessons, handover).

## When to use

At the end of each phase of a project longer than two months, at the end of every project, and after a project is
stopped (a stopped project has the most to teach). Within two weeks of the end, while memory is fresh.

## Inputs to ask for

- The charter (success criteria), the plan with each baseline, the change log, the status reports, the RAID log.
- The notes of the team, or their answers to three questions asked in advance: what helped, what hindered, what
  would you change.
- For the closing: the acceptance of each deliverable, and who takes over what remains.

## Steps

1. **Set the stage.** State the prime directive of retrospectives in the file: everyone did the best job they could
   with what they knew, their skills, the resources and the situation at hand. The aim is the next project.
2. **Facts.** Build the comparison from the files, not from memory:
   - Dates: each milestone, baseline v1 against actual, in days.
   - Effort and cost, if tracked: planned against actual, and the share due to accepted changes.
   - Scope: deliverables delivered, dropped, added (from the change log).
   - The colour of each weekly status, as a line (G G A A R A G): where did it turn, and was it seen in advance?
   - Risks that occurred: were they in the log, with which score?
   - Estimates: the five packages with the largest gap between estimate and actual.
3. **Insights.** Gather what went well, what did not, and what puzzled, in a simple format (start, stop, continue;
   or the four Ls: liked, learned, lacked, longed for). Group similar points. For the two or three that cost the
   most, find the cause with five whys, stopping at a cause the company can act on (a step missing in the plan, a
   rule, a habit), never at a person.
4. **Actions.** At most three, each a change to how projects are run (a template, a checklist item, a rule of
   estimation, a meeting), with one owner and a date. More than three are not done.
5. **Lessons.** Write each lesson as something to do at a precise moment of the next project: "When a customer
   provides data, plan a check of a sample in the first week." Add it to `lessons.md` with the project and the date.
6. **Closing** (end of a project only): the success criteria of the charter, met or not, with the measure; the
   deliverables accepted, by whom; open items handed over (to whom, by when); what becomes recurring goes to the role
   `operations` as a draft procedure; the project's files archived as read-only.

## Templates

```markdown
# Retrospective: <project or phase>, YYYY-MM-DD

## Facts
| Milestone | Baseline v1 | Actual | Gap (days) | Cause |
|---|---|---|---|---|
- Effort: planned ... actual ... (of which ... from accepted changes)
- Scope: delivered ..., dropped ..., added ...
- Status colours by week: ...
- Risks that occurred: R03 (score 12, response late), I05 (not in the log)
- Largest estimation gaps: ...
## What went well / what did not / what puzzled
## Root causes
## Actions (at most three)
| Action | Owner | Due |
|---|---|---|
## Lessons for the next project
```

```markdown
# Lessons learned (all projects)
| Date | Project | Lesson: when ..., do ... | Applied in | Status |
|---|---|---|---|---|
```

## Quality checks

- Every gap in the facts table comes from a file, with its source.
- No sentence names a person as the cause.
- Each action has one owner and one date; each lesson names the moment it applies.
- At the next charter, the lessons of similar projects are read and cited (skill `project-charter`).

## Mistakes to avoid

- A list of complaints with no action.
- Lessons so general they change nothing ("communicate better").
- Skipping the retrospective of a successful project: luck that helped is a risk next time.
- Writing the facts from memory when the status reports exist.

## Where it goes

`projects/<project>/retro-YYYY-MM-DD.md` and `lessons.md`, then a `lessons-learned` document with `knowledge.write`
(the lessons of this project and the actions decided), superseding the previous version for the same project. The
project's line in `portfolio.md` moves to closed.
