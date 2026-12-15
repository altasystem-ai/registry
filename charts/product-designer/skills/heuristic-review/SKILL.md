---
name: heuristic-review
description: Critiques a design, a screen, a flow or a live page against Nielsen's ten usability heuristics, with one finding per problem (where, what, why, fix) rated on the severity scale 0 to 4, and a summary of what to fix first. Use for "review this design", "critique", "what is wrong with this screen", "UX audit", "heuristic evaluation", "feedback on the mockup". Not for accessibility conformance (use accessibility-review) nor for testing with people (use usability-test).
---

# A design critique against the ten heuristics

A review finds problems before people do. It is a list of findings, each one actionable, rated, and tied to a
principle. It is not an opinion of taste.

## Inputs

What to review, in a form you can read: a specification, the text of a page, a description or notes taken from a
screenshot by the lead, a flow. The person it serves and their goal (brief or `audience` block). The tasks to walk
through (at most 5).

## The ten heuristics

1. Visibility of system status
2. Match between the system and the real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognise, diagnose and recover from errors
10. Help and documentation

## Severity, 0 to 4

| Score | Meaning | Rule |
|---|---|---|
| 0 | not a usability problem | leave out of the fix list |
| 1 | cosmetic | fix when time allows |
| 2 | minor | low priority |
| 3 | major | fix before release |
| 4 | catastrophe | fix before anything else; blocks the task or loses data or money |

Rate on three factors: frequency (how many people meet it), impact (how hard to get past), persistence (once or every
time). State the factor that weighed.

## Steps

1. Walk each task twice: once for the flow as a whole, once screen by screen.
2. At each step, ask the ten heuristics. Write a finding only when you can say where and why.
3. One finding per problem. The same problem on five screens is one finding with five locations.
4. Rate each finding; propose a concrete fix (a change you could specify), not "improve clarity".
5. Note what works well too (2 to 4 points), so it is kept in the next version.
6. Sort by severity, then by effort. Write the top three fixes as a summary.

## Template

```markdown
# Review: <subject>   Date: YYYY-MM-DD   Reviewer: Noe
Scope: <screens, tasks>   Person: <who>   Source read: <spec, page text, notes>

## Summary
- Findings: <n> (4: n, 3: n, 2: n, 1: n)
- Fix first: 1. ... 2. ... 3. ...

## Findings
### F1. <short title>   Severity 3   Heuristic 1
- Where: <screen, element, step>
- What: <what happens>
- Why it matters: <consequence for the person, frequency, impact>
- Fix: <concrete change>

## What works
- ...

## Limits of this review
- One reviewer; heuristic reviews find about a third to a half of the problems a test finds. Confirm severity 3 and
  4 findings with a usability test.
```

## Mistakes to avoid

- Mixing taste ("I would use blue") with findings. Taste goes in a separate "suggestions" list, unrated.
- A finding without a fix, or a fix without a finding.
- Rating everything 3: if all is major, nothing is.
- Reviewing from a screenshot description as if it were the live product: say what you could not see.

## Where it goes

`reviews/YYYY-MM-DD-<subject>.md`, then `knowledge_write` kind `design-review`.
