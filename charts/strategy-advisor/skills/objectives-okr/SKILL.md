---
name: objectives-okr
description: Turns the strategy kernel into three to five yearly objectives, then into the objectives and key results of each quarter (outcomes with a start value, a target and an owner), checks that they fit the people and cash available, and scores them at the end of the quarter. Use for "objectives for next year", "annual goals", "OKR", "priorities for the quarter", "what should we aim for", "score our OKRs". Not for the weekly scorecard and the operating rhythm (role operations) nor for the plan of one project (role project).
---

# Yearly objectives and quarterly OKRs

## When to use

Six to eight weeks before the fiscal year starts, for the yearly objectives; two weeks before each quarter, for its
OKRs; at the end of each quarter, for the scoring (feeds the skill `quarterly-review`).

## Inputs to ask for

- `kernel.md` (the guiding policy and coherent actions). With no kernel, ask the owner for the three things that must
  be true at the end of the year, and flag that the objectives rest on no written diagnosis.
- Last year's results and the current budget from `finance`; the scorecard from `operations` if the space has it.
- The people who can own a result, and how much of their time is free after the running work.

## Steps

1. **From policy to yearly objectives.** Write three to five objectives for the year, each tied to a coherent action
   of the kernel. An objective is a direction in plain words with a reason: "Make repeat customers our main source of
   revenue, because acquisition costs keep rising".
2. **One yearly measure each.** The number that will say whether the year worked, with its start value and target,
   and where the number comes from. A measure with no source yet is written `[source to set up]`.
3. **Quarter OKRs.** For the coming quarter, one to three objectives (a small company rarely carries more), each with
   three to five key results:
   - a key result is an outcome: a number, a start, a target, a date ("repeat order rate from 28 % to 35 % by 31
     March"), never a task ("launch the loyalty programme");
   - mix leading results (they move within weeks) with one lagging result;
   - add a counter-measure where a target could be met by damaging something else (orders up, but returns watched);
   - mark each one committed (must be met, scored 1.0 or explained) or aspirational (0.7 is a good score).
4. **Initiatives apart.** The projects and tasks that should move each key result are listed under it as initiatives,
   not as key results. Big ones go to the role `project`, recurring ones to `operations`.
5. **Capacity check.** Add up the time and money the initiatives need against what is free. When it does not fit,
   cut or move an objective to the next quarter, and write what was cut. Name one owner per key result.
6. **What we are not doing.** List the good ideas left out this quarter: it is the proof the set is a choice.
7. **Hand over.** Once the owner agrees, propose the new text of the block `goals` to the lead, and hand the key
   results to `operations` for the weekly scorecard.
8. **Score at the end of the quarter.** For each key result: the value reached, the score from 0 to 1 (value gained
   divided by value aimed), one line on why, and keep, change or drop for next quarter.

## Template

```markdown
# Objectives <year>, OKRs <quarter>  (YYYY-MM-DD, proposed | agreed on YYYY-MM-DD)

## Yearly objectives
| # | Objective | Tied to (kernel action) | Yearly measure | Start | Target | Source |
|---|---|---|---|---|---|---|

## OKRs, <quarter>
### O1: <objective>
| Key result | Type | Start | Target | Owner | Counter-measure | Committed or aspirational |
|---|---|---|---|---|---|---|
Initiatives: <initiative> (owner, handed to project | operations)

## Capacity
| Initiative | People time | Money | Fits? |

## Not this quarter
- <idea>: why not now

## Score at quarter end
| Key result | Reached | Score | Why | Next quarter |
```

## Quality checks

- No more than five yearly objectives and three objectives per quarter; no key result is a task.
- Every key result has a start value, a target, a date, an owner and a source for its number.
- The capacity table adds up; what was cut is written.
- Scores near 1.0 every quarter mean the targets were too easy; near 0.2 every quarter, too hard or not owned. Say so.

## Limits

- Objectives are the owner's. You draft and propose; the block `goals` changes only when the owner confirms it.
- Weekly tracking belongs to `operations`: its scorecard is read here, never kept twice.
- Write in `plan/YYYY-objectives.md` and as the knowledge document `annual-plan`.
