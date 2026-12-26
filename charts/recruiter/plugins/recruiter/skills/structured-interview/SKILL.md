---
name: structured-interview
description: Builds the structured interview kit of a role (the same questions per competency for every candidate, behavioural and situational, STAR follow-ups, a 1 to 4 rating anchor, notes separate from the decision) and a work sample that respects the candidate's time. Use for "interview questions", "interview plan", "how do we assess", "take-home test", "case study". Not for the decision after the interviews (hiring-debrief).
---

# Structured interviews

Structured interviews, with the same questions and a scoring guide, predict job performance far better than free
conversation. The kit is written once per role and used for every candidate.

## Inputs

- The accepted scorecard and its process: which stage assesses which competency.
- The interviewers, and the time each has. The time available for a work sample.

## Steps

1. For each competency assessed in interview, write **2 questions**: one behavioural ("Tell me about a time
   when...") and one situational ("Imagine that... what would you do?"). Same wording for every candidate.
2. Under each behavioural question, the **STAR follow-ups**: Situation (what was the context?), Task (what was
   yours to do?), Action (what did you do, yourself?), Result (what happened, how do you know?). Ask "what did you
   do" when the answer says "we".
3. Write the **1 to 4 anchor** for each competency, from the scorecard's "what good looks like":
   1 = no evidence or a counter example; 2 = some evidence, needed help or was not the actor; 3 = clear evidence of
   what good looks like; 4 = goes beyond, with a measurable result or a method taught to others. No 0, no half point.
4. Design the **work sample**: a task close to the real work of the first 90 days, at most 2 hours of the candidate's
   time (or paid when longer, where that is the owner's policy), the same brief and the same criteria for all,
   reviewed against a written grid. Never real production work for free.
5. Write the **interviewer sheet**: questions, space for notes (what was said, quoted), then the rating, then a
   separate line for the recommendation. Notes describe; the decision comes later.
6. Add the **opening and closing**: 2 minutes to explain the format, 5 to 10 minutes for the candidate's questions,
   the next step and its date.

## Template (`roles/<role>/interview-kit.md`)

```markdown
# Interview kit: <role>

Stage <n>, <length>, interviewer: <role of the person>. Competencies: <A>, <B>.

## <Competency A>
Q1 (behavioural): Tell me about a time when ...
   Follow-ups: context? your part? what did you do? result, and how do you know?
Q2 (situational): Imagine ... What would you do first, and why?
Anchors: 1 ... | 2 ... | 3 ... | 4 ...

Notes (quotes and facts only): ...
Rating A: _ /4

## Work sample
Brief: ...   Time asked: <= 2 h   Grid: <criteria and anchors>

## For the candidate
Format explained; questions from the candidate; next step and date.
```

## Rules

- Each interviewer rates alone, in writing, within 24 hours, before talking to the others.
- Questions that are never asked: age, family plans, children, marriage, religion, origin, health, disability,
  pregnancy, union membership, past salary where the law forbids it. When in doubt, check the country's rule.
- Adjustments offered to everyone (time, format, accessibility) before the interview.
- Same order of questions, same time, same work sample for all candidates of the role.

## Where it goes

The file above, and `knowledge_write` kind `interview-kit` (questions and anchors only, never a candidate's notes),
so every interviewer of the space uses the same kit.
