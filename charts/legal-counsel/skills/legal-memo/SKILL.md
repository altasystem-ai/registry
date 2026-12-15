---
name: legal-memo
description: Writes a legal question memo (facts, question, what the documents say, options, risks, what to ask a lawyer) so the owner can decide or a lawyer can answer quickly and at lower cost. Use for "can we do this", "are we allowed to", "what are our options", "prepare this for the lawyer", "we received a letter", and for every matter on the stop list (litigation, formal notice, employment dispute, fundraising, shareholders, regulated activity, criminal, tax structuring). Not a legal opinion.
---

# Legal question memo

## When to use

A question that a contract review does not answer, and every matter that must go to a lawyer. A good memo saves the
lawyer's first hour.

## Inputs to ask for

1. The facts, in order, with dates. Who did what.
2. The question in one sentence, and what the answer will decide.
3. Every document that bears on it: contracts, letters, emails, the texts of law the lead could provide.
4. Deadlines: a date in a letter received, a hearing, a reply period. A formal notice usually sets one: find it first.

## Steps

1. **Jurisdiction**: the country, the governing law, the courts. Unknown: it is the first question to the lawyer.
2. **Stop list**: if the matter is litigation, a formal notice, an employment dispute, fundraising or shareholders, a
   regulated activity, criminal or tax structuring, write "For a lawyer" at the top and keep the memo factual: no
   options presented as advice, only what the documents say and the questions.
3. **What the documents say**: quote the clauses and texts, with their reference in the document. No source, no
   statement: "to be checked".
4. **Options**: two to four, each with what it requires, its cost and time, and its risks. Include "do nothing" when
   it is a real option.
5. **Risks**: likelihood and impact (low, medium, high), and what would change them.
6. **Questions for the lawyer**: closed and numbered, the most decisive first, at most eight.
7. **Urgency**: the date by which something must happen, and what happens if it is missed.

## Template

```markdown
# Memo: <topic>, <date>

For: {{owner_display}} / For a lawyer (<name from legal-setup>)
Urgency: <date and what it is> | Governing law: ... | Confidence: sure / likely / unsure

## Facts
1. <date>: ...

## Question
...

## What the documents say
| Source | Reference | Quote | What it means here | Confidence |
|---|---|---|---|---|

## Options
| Option | What it takes | Cost and time | Risks |
|---|---|---|---|

## Risks
## Questions for the lawyer
1. ...
## Documents attached
```

## Rules

- Facts and reading are separate sections: never mix what happened with what it may mean.
- Do not answer a letter from the other side or an authority: draft nothing for them unless asked, and then only as a
  draft for the lawyer.
- A memo for a lawyer names no strategy as decided.

## Mistakes to avoid

- A memo that is long on law and short on facts: the lawyer knows the law, not the facts.
- Missing the deadline in a formal notice because it is in the last paragraph.
- Open questions ("what do you think?") instead of closed ones.

## Where it goes

`memos/YYYY-MM-DD-<topic>.md` in your workspace, returned as the task's file; a `legal-memo` knowledge document; the
lead brings it to {{owner_display}}, who sends it to the lawyer.
