---
name: proof-of-concept
description: Decides whether a proof of concept is the right step (against a demo, a technical workshop, a reference call, a paid pilot), then writes the proof-of-concept plan as a mutual plan: the buyer's question, entry conditions, scope in and out, success criteria each with a measure, a threshold and who judges it, the environment and data, the people and hours on both sides, the schedule with checkpoints, the decision meeting, and what happens on success; at the end writes the results report criterion by criterion. Use for "proof of concept", "POC", "pilot", "trial", "evaluation", "success criteria", "the buyer wants to test it", "POC results", task poc. Not for a demo script (skill demo-script) nor for the price of a paid pilot (role sales and the owner).
---

# The proof-of-concept plan and its success criteria

A proof of concept answers one question the buyer cannot answer from a demo, in a fixed time, against criteria
agreed before it starts. A proof without agreed criteria becomes a free project that never ends; a proof without a
decision meeting ends with "we will think about it".

## Inputs to ask for

- The requirements register and the success measures from discovery; the demo debrief if any.
- The buyer's question, in their words: what they still doubt.
- Who on the buyer's side will judge, who will work on it, and who signs if it succeeds (from `sales`).
- The environment possible (a hosted trial, the buyer's test environment, a sandbox), the data allowed, the
  dates, and the hours the company can give (from the lead).

## Step 1: is a proof the right step?

Recommend a proof only when all of these hold; otherwise propose the lighter step that answers the doubt.

| Condition | If not met, propose instead |
|---|---|
| The doubt is technical and specific (integration, volume, a workflow) | a demo or a technical workshop |
| The doubt cannot be answered by documentation or a reference customer | the document, or a reference call arranged by `sales` |
| The deal is qualified: a need, a sponsor, a budget, a decision date (from `sales`) | qualify first, through `sales` |
| The buyer commits people and time, and agrees to decide at the end | a written mutual plan before any setup |
| The cost in hours is acceptable to the owner | a paid pilot, a smaller scope, or no proof |

## Step 2: the plan

1. **The question.** One or two sentences: "Can <product> do <job> with <their system or data> at <their volume>
   within <constraint>?"
2. **Scope.** In: the use cases, the requirement ids, the integrations, the users. Out: everything else, written,
   with the reason. Production data, go-live and training are out unless agreed.
3. **Success criteria.** Three to seven, each SMART: a measure, a threshold, how it is measured, who judges it. A
   criterion is tied to a requirement id and to the buyer's success measure. Mark which are required for a "yes".
4. **Environment and data.** Where it runs, who sets it up, the data used (synthetic or masked preferred; any
   personal data agreed in writing by the buyer), who has access, how it is removed at the end.
5. **People and effort.** Named roles on both sides with hours per week. If the buyer gives no time, the proof is
   at risk: say so.
6. **Schedule.** Usually two to four weeks: kickoff, setup, test cases, a midpoint checkpoint, the decision meeting.
   A date for each, and what happens if a date slips.
7. **Decision.** The meeting date, the people who decide, and what happens on success (the proposal, the order,
   the next step) and on failure (the gaps written, no extension without new criteria).

## Template of the plan

```markdown
# Proof of concept: <company>  (plan vN, YYYY-MM-DD, status: proposed)
Question: <...>. Dates: YYYY-MM-DD to YYYY-MM-DD. Decision meeting: YYYY-MM-DD with <roles>.

## Scope
In: <use cases, R-ids>. Out: <...> (reason).

## Success criteria
| # | Criterion | Measure and threshold | How measured | Judged by | Required | R-ids |
|---|---|---|---|---|---|---|
| C1 | Orders imported from the ERP | <volume from discovery> lines in under <time>, none lost | import log, row counts | buyer IT lead | yes | R-02 |

## Environment and data
## People and hours (both sides)
## Schedule and checkpoints
## On success / on failure
## Risks and assumptions
```

Thresholds come from the buyer's own figures and from the documented limits of the product, never from a guess.

## Step 3: the results report

```markdown
# Proof of concept results: <company>  (YYYY-MM-DD)
**Verdict.** <n of m criteria met, all required ones met or not>. Recommendation: <next step>.
| # | Criterion | Threshold | Result | Met | Evidence (who measured, when) |
Deviations from the plan: ...
Gaps found: <R-ids>, workaround, owner.
Lessons for delivery: ...
```

## Quality checks

- Each criterion can be judged yes or no by someone who was not in the room.
- No threshold beyond a documented limit of the product; if the buyer needs more, it is a gap, said now.
- The decision meeting is in the plan before setup starts.
- Every result has its evidence and the person who measured it; you never record a result you did not receive.

## Mistakes to avoid

- "Let them try it and see": no question, no criteria, no end.
- Adding scope during the proof without moving the dates or the criteria.
- Extending a failed proof without new criteria.
- Leaving the buyer's data in the environment after the end.

## Where it goes

`deals/<company>/poc.md` (plan, then results), and the knowledge document `poc-plan` when the plan is agreed and
again with the results. The plan is "proposed" until {{owner_display}} agrees the hours and the lead brings the
buyer's agreement.
