---
name: research-plan
description: Frames a user study from the decision it serves, turns it into research questions (what the team needs to learn, never asked as such to participants), picks the method by what it can show (generative or evaluative, what people say or what they do), and writes the plan with participants, timeline, consent and the shape of the result. Use for "we should talk to users", "plan a study", "what research do we need", "research questions", "which method", "how many people". Not for the interview questions themselves (skill interview-guide) nor for market sizing (the market researcher).
---

# The research plan and its questions

## When to use

Every task `plan`, and before any study longer than one round of five sessions. A request with no decision behind it
goes back to the lead with one line: "Which decision will this study change, and by when?"

## Inputs to ask for

- The decision, who takes it, the deadline, and what the team already believes.
- The insight cards and earlier syntheses on the topic (`repository/insights.md`): what is already known.
- The users who can be reached, the recording and retention rules (block `user-research-setup`), the budget in time
  and incentives.

## Steps

1. **Decision.** Write it as a choice: "Rebuild onboarding this quarter, or fix the import first."
2. **Assumptions.** List what the decision rests on, and mark each: known (with its evidence), believed, unknown.
   Rank by risk: how wrong it could be times how much the decision depends on it.
3. **Research questions.** For the two to four riskiest assumptions, write what the team needs to learn ("How do new
   accounts get their first data in, and where do they stop?"). Research questions are for the team; participants
   are asked about their own past (skill `interview-guide`).
4. **Method by what it can show.**

| Need | Method | Shows | Does not show |
|---|---|---|---|
| Understand a job, a context, reasons | interviews, 5 to 8 per group | stories, causes, words people use | how common it is |
| See how a task goes | moderated usability study, 5 per group and round | where and why people fail | preference, market demand |
| Count how common something is | survey, 100 answers or more per group to read percentages | frequencies, comparisons | reasons, actual behaviour |
| Learn from what exists | review of support tickets, sales notes, earlier studies | volume of complaints, recurring words | the silent users |
| Behaviour over time | diary study, 1 to 2 weeks | habits, moments, change | depth on one moment |

   Prefer the cheapest method that can change the decision. Combine one that explains with one that counts when
   both are needed.
5. **Participants.** Who, how many per group, the behaviour that qualifies them (did X in the last 30 days), who is
   excluded, the incentive proposed (the owner decides). Include people who stopped or chose another way when the
   question is about why people leave or do not start.
6. **Ethics and data.** Consent, what is recorded, who sees it, how long it is kept, the right to stop; children and
   vulnerable people are out unless {{owner_display}} sets a specific process.
7. **Timeline and result.** Dates for recruitment, sessions, synthesis; the shape of the result and when the
   decision meets it.

## The plan

```markdown
# Research plan: <topic>  (YYYY-MM-DD)
- Decision: <option A or B>, taken by <who>, by <date>
- Already known: <fact> [insight card or study]
- Riskiest assumptions: <assumption> (believed | unknown), why it matters
## Research questions
1. <what the team needs to learn> -> informs <part of the decision>
## Method
<method>, because <what it shows>; not <other method>, because <reason>
## Participants
- <n> x <group>: qualifies if <behaviour, recency>; excluded: staff, friends, <...>
- Incentive proposed: <amount>, owner decides. Recruitment by: <who, channel>
## Data and consent
Recorded: <audio | notes only>. Kept: <duration>. Seen by: <roles>. Checked by: <role `privacy`, or the owner>.
## Timeline
Recruit <dates>, sessions <dates>, synthesis <date>, readout <date>
## What would change the decision
<finding> -> <option>
## Out of scope
```

## Rules

- No more than four research questions per study: more means two studies.
- Every research question is linked to a part of the decision; a question that changes nothing is dropped.
- Write the plan in `studies/YYYY-MM-DD-<topic>/plan.md` and as the knowledge document `research-plan`.

## Mistakes to avoid

- Researching the topic instead of the decision.
- Asking participants the research questions word for word.
- Planning a survey to learn why, or interviews to learn how many.
- Studying again what the insight cards already answer.
