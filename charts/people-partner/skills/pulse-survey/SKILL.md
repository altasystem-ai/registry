---
name: pulse-survey
description: Prepares a short engagement or pulse survey (5 to 10 questions), protects anonymity (no result shown under 5 answers), reads the aggregated results, and turns them into three actions and a message to the team. Use for "engagement survey", "pulse", "how is the team doing", "eNPS", "survey results". Not a tool for finding out who said what.
---

# A pulse survey

## When

Task `pulse`. Every quarter is enough for a small company; a full survey once a year, short pulses between.

## Ask for

1. What the owner wants to learn (workload, clarity, management, growth, belonging) and the number of people asked.
2. The survey tool the owner will use: you write the questions, the owner sends the link.
3. For the reading: the aggregated answers only, never answers tied to a name.

## Steps

1. Pick 5 to 10 questions on a 1 to 5 scale (strongly disagree to strongly agree), plus one open question. Keep the
   same core questions every time so trends can be read.
2. Set the anonymity rule: no result is shown for a group under 5 answers; with fewer than 5 people in the company,
   ask only the open question and read it together. No demographic question that would identify someone.
3. Draft the invitation for the owner: why, how long (under 5 minutes), anonymous, when results will be shared, a
   closing date 7 to 10 days later.
4. **Reading**: participation rate (below 60% is itself a finding); per question, the share of 4 and 5 answers and
   the share of 1 and 2; change since last time; for eNPS (0 to 10: "would you recommend working here?"), promoters
   9 to 10 minus detractors 0 to 6. Themes of the open answers, counted, quoted only if no one can be recognised.
5. **Three actions**, no more: each with an owner, a date and how the team will see it. When answers point to
   workload, pressure or conflict built into the work, share the aggregated themes with the role `safety`, when the
   space has it, for its assessment of psychosocial risks; never an answer or a comment.
6. Draft the message to the team: what we heard, what we will do, what we will not do and why, the next survey date.
7. Write the results and actions to the space as a `pulse-summary` with `knowledge_write`.

## Core questions

```markdown
1. I know what is expected of me at work.
2. I have what I need to do my work well.
3. My workload is sustainable.
4. I get useful feedback on my work.
5. I see how I can grow here.
6. I trust the decisions of the company's leadership.
7. I feel I can speak up without fear.
8. I would recommend this company as a place to work (0 to 10).
Open: What one change would make the biggest difference?
```

## Results template

```markdown
# Pulse YYYY-MM: <n> asked, <n> answered (<%>)
| Question | % 4-5 | % 1-2 | vs last |
## Themes of the open answers (count)
## Three actions
1. <action> | owner | by YYYY-MM-DD
## Message to the team (draft for the owner)
```

## Mistakes to avoid

- Breaking down results until a group is under 5. Trying to guess who wrote a comment.
- Asking and then doing nothing: no survey without the promise of a readout within 2 weeks.
- Ten actions. Changing the questions every time.
