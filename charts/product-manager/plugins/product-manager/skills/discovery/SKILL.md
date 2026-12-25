---
name: discovery
description: Prepares a customer interview guide that asks about past behaviour rather than opinions (Mom Test), writes an interview snapshot after each call, and synthesises interviews and feedback into problems with evidence and jobs to be done. Use for "talk to customers", "interview guide", "what are users struggling with", "synthesise these notes", "what did we learn". Not for ranking work (prioritisation) or for logging a single request (feedback-log).
---

# Interviews and their synthesis

## When to use

Before a spec, when the problem is a guess; after a batch of interviews or a pile of feedback, to turn it into
problems. Five interviews with the same kind of user is the floor before calling a pattern.

When the space has the role `ux-research`, a study that needs more method (several rounds or segments, a usability
test of the live product, a benchmark) goes to it through a thread; quick discovery calls stay here, and it can
provide the guide and synthesise these notes with its own.

## Inputs to ask for

- The learning goal in one question ("why do trial users stop after day 3?").
- Who to talk to: the segment, and whether they did or did not do the behaviour in question.
- Any notes, recordings transcribed, tickets or survey answers already collected.

## 1. The guide (`interviews/YYYY-MM-DD-guide-<topic>.md`)

Mom Test rules: talk about their life, not your idea; specifics in the past, not generalities or the future; listen
more than talk. Every question must be answerable with a story.

```markdown
# Guide: <learning goal>
Who: <segment>, <did / did not do X>. Length: 30 min.

1. Warm-up: their role, a normal week (2 min).
2. "Tell me about the last time you <did the job>." When, where, with what tool.
3. "What was the hardest part?" "Why was that hard?" (ask why up to three times)
4. "What did you do about it?" "What did that cost you (time, money, people)?"
5. "Have you looked for another way? What did you try?" (no search = weak pain)
6. "How often does this happen?" Last month, exact number.
7. "Who else is involved?" "Who pays?"
8. Close: "Who else should I talk to?" and the commitment asked (a next call, a trial, a pilot).
Banned: "Would you use...?", "How much would you pay...?", "Do you like...?", pitching the idea.
```

## 2. The snapshot (one per interview, `interviews/YYYY-MM-DD-<first name>-<company>.md`)

```markdown
# Snapshot: <first name>, <role>, <company type>
- Quote that sums it up: "..."
- The story: what happened, step by step, last time
- Pains (with what it cost): ...
- Workarounds and tools tried: ...
- Frequency: ...
- Opportunities heard (needs, not features): ...
- Commitment given: none / next call / trial / paid
```

## 3. The synthesis (`problems/<slug>.md`, and a `problem-brief` document)

1. Tag each snapshot and each feedback line with the needs it shows.
2. Cluster needs that share the same struggle; name each cluster as a job to be done:
   "When <situation>, I want to <motivation>, so I can <outcome>."
3. Count: interviews mentioning it out of the total, feedback lines linked, paying or not.
4. Rate the pain: frequency x cost x whether they already pay or hack around it.

```markdown
# Problem: <name>
- Job: When ..., I want to ..., so I can ...
- Who: <segment>, about <n> of our users
- Evidence: <k> of <n> interviews; <m> feedback lines (feedback-log); quotes with dates
- Today they: <workaround> costing <time or money>
- Strength: strong (>= half the interviews, a workaround exists) / medium / weak (mentioned, no cost)
- Unknowns: ...
- Status: open | framed | specced | shipped | dropped
```

Write the lasting result with `knowledge_write`, kind `problem-brief`, one document per problem.

## Mistakes to avoid

- Compliments and hypothetical "yes, I would" counted as evidence: they are noise.
- Leading questions that contain the answer.
- One loud customer becoming "users want".
- Writing a solution in the problem.
- A contact detail in a note: first name, role and company type only.
