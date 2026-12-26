---
name: usability-study
description: Plans a usability study beyond a single quick prototype check (several rounds or groups, the live product, a comparison or a benchmark), with goals tied to decisions, realistic tasks with success criteria, the moderator script, metrics (task success, time, errors, SEQ, SUS), and the observation grid, then writes the findings report with frequency and a severity rating from 0 to 4. Use for "usability study", "benchmark the product", "test the live product", "compare two versions", "analyse the test sessions", "findings report", "severity". Not for the quick test of a prototype by the designer (role design) nor for interviews (skill interview-guide).
---

# The usability study and its rated findings

Five participants per group and round find most of the problems a round can find; several small rounds teach more
than one large one. A benchmark that counts success rates needs more participants and says how many.

## Inputs to ask for

- What is tested (live product, prototype, two versions) and its stage; the decisions the study informs.
- The groups of participants and the screener (skill `recruitment-screener`).
- For a report: the notes or transcripts of each session, coded P1 to Pn, and the plan they followed.

## Plan

1. **Goals.** Two to four questions, each tied to a decision: "If fewer than 3 of 5 complete the import, it is
   redesigned before the launch."
2. **Tasks.** Three to six scenarios in the participant's words, with a realistic reason to act; never the words
   of the interface. Each task: start point, success criterion, time limit, what counts as a partial success.
3. **Metrics.** Task success (complete, partial, fail), time on task, errors, the Single Ease Question after each task
   (1 to 7), and the System Usability Scale after the session (10 items, a score out of 100; a score near 68 is
   usually read as average). For a comparison, the same tasks in a counterbalanced order.
4. **Script.** Welcome, consent, think-aloud explained, warm-up, tasks, questionnaires, debrief. The moderator does
   not help: a question is answered with "What would you expect?".
5. **Observation grid.** One row per participant and task: result, time, path, errors, quotes, problems seen.
6. **Pilot** with one person before the round; fix the tasks, not the product, between pilot and round.

## Findings

1. **Tally** results per task: complete, partial, fail, as counts.
2. **List problems**: what happened, where, how many participants met it, the evidence (participant and task).
3. **Rate severity** from 0 to 4 on three factors: frequency (how many met it), impact (does it block, slow or
   annoy), persistence (does it come back once learned).
   - 4 catastrophe: blocks the task; fix before release.
   - 3 major: serious delay or errors; fix soon, high priority.
   - 2 minor: slows or confuses; low priority.
   - 1 cosmetic: fix when there is time.
   - 0 not a usability problem.
4. **Cause.** Why it happened, as seen: a label, a missing step, a wrong expectation.
5. **Recommendation** per problem, labelled as such; the design is the designer's.
6. **What worked**, so it is kept.

## Templates

```markdown
# Usability plan: <topic>  (YYYY-MM-DD)  Format: <remote moderated | in person>
## Goals and decisions
## Participants: <n> x <group>, screener: screener.md
## Tasks
| # | Scenario (participant's words) | Start | Success when | Partial when | Limit |
## Metrics: success, time, errors, SEQ per task, SUS
## Script
## Observation grid, P<n>
| Task | Result C/P/F | Time | Errors | Path | Quotes | Problems |
```

```markdown
# Usability findings: <topic>  (YYYY-MM-DD, n = 5)
**In short.** <the two or three problems that matter most, and what they mean for the decision>
## Task results
| Task | Complete | Partial | Fail | Median time | SEQ median |
## Problems
| ID | Problem | Where | Met by | Severity 0-4 | Cause | Recommendation |
## What worked
## SUS: <score>, n = <n> (indicative below 12 participants)
## Limits of this round
```

## Rules

- Counts ("3 of 5"), never percentages from a small round. A problem met by 1 of 5 stays a finding if its
  severity is 3 or 4.
- Severity is rated by two people when possible; disagreements are written.
- Participants are codes; no name, face or voice in the files or the knowledge.
- Write in `usability/YYYY-MM-DD-<topic>/`, then the knowledge document `usability-findings`, then the insight cards.

## Mistakes to avoid

- Tasks that name the button to press. Helping a participant who is stuck. Changing the product within a round.
- A list of 40 problems with no severity: the team fixes the easy ones, not the ones that matter.
