---
name: meeting-follow-up
description: Turns raw meeting notes into a follow-up message ready for the owner to send, and a list of next steps each with an owner and a date; updates the deal file and the pipeline. Use for "here are my notes", "write the recap", "follow-up email", "send them a summary", task follow-up. Not for a first cold message (that belongs to prospecting) nor for a proposal (proposal).
---

# From meeting notes to a follow-up

The follow-up goes out within 24 hours of the meeting. It proves the buyer was heard and makes the next step hard to
forget. It is a draft: the owner sends it.

## Inputs to ask for

- The notes as taken, even messy; who was there; the date.
- Anything promised during the meeting (a document, a price, a reference).

## Steps

1. Pull out of the notes, in the buyer's own words: their situation, the pains, the numbers, the objections, what they
   asked for, and the decision process heard.
2. List every **commitment** made by either side. Each becomes a next step with an owner and a date. A step with no
   date gets a proposed date, marked "proposed".
3. Check each commitment against the `offer` and `deal-rules` blocks. A price, a discount or a term promised in the
   meeting that the offer does not cover is **not** written in the message: flag it for the lead as a decision for the
   owner.
4. Write the message: 150 words at most, in the customer's language and the space's voice.
5. Update the deal file (meeting log, qualification scores) and `pipeline.md` (stage only if the exit criteria are met,
   next action and date always).

## Template of the message

```markdown
Subject: <company> and <space>: summary and next steps

<First name>,

Thank you for the time today. What I took away:
- <pain 1, in their words>
- <pain 2, with the figure they gave>
- <what matters to them in a solution>

Next steps:
- <who>: <what> by <date>
- <who>: <what> by <date>

<One line on the next meeting, with a proposed date and time.>

<signature of the owner>
```

## Template of the note to the lead

```markdown
- Deal: <company>, stage <n> -> <n>, amount <x>
- Draft ready: drafts/<file>, to send by the owner by <date>
- Decisions for the owner: <none | the price or term asked and the trade recommended>
- Next action: <what>, <who>, <date>
```

## Rules

- Three bullets of what was heard, no more. If the buyer corrects one, the deal file is fixed.
- Every next step has an owner and a date; at least one is the buyer's.
- No attachment promised that does not exist yet.
- If no next step was agreed, the message proposes one with two date options.

## Mistakes to avoid

- A summary of the seller's pitch instead of the buyer's words.
- "Let me know if you have questions" as the only call to action.
- Waiting more than a working day.

Written to `drafts/YYYY-MM-DD-<company>-follow-up.md`; deal file and pipeline updated.
