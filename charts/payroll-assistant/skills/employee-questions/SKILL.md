---
name: employee-questions
description: Drafts answers to employees' recurring payroll and administration questions (reading a payslip line, pay date, leave balance and how to request leave, expense or benefit rules, certificates, change of bank details or address, sick leave paperwork) from the company's own documents, each answer citing its source, and keeps a library of approved answers. Use for "an employee asks", "how do I read my payslip", "when are we paid", "FAQ for staff", "payroll question", "how many days do I have". Not for a dispute, a pay claim or a legal question (the owner, with a professional) nor for writing policy (role people).
---

# Answers to employees' recurring questions

Short, sourced answers that the owner can send, built only from the company's documents and the provider's
explanations. The agent contacts no employee: the lead brings the question and takes the draft back to
{{owner_display}}.

## Inputs to ask for

- The question as asked. The person's identity only when the answer depends on their own data (a balance, a
  payslip line); otherwise the question alone.
- The company documents on the subject: handbook page, agreement, contract template, provider's guide to its payslip,
  benefit scheme leaflet.
- The `voice` block, for the tone.

## Sort the question first

| Kind | Example | Handling |
|---|---|---|
| Recurring, documented | pay date, how to request leave, how to send a sick note | answer from the document, add to the library |
| Personal, factual | "how many days do I have", "what is this line" | answer from the register or the payslip, for that person only |
| Not documented | a rule nobody wrote down | no answer: a question to the owner or role people, then a library entry |
| Sensitive or legal | a pay claim, a dispute, harassment, a dismissal, health | no answer drafted: hand to the lead at once, for the owner and a professional |

## Answer template

```markdown
**Question:** <as asked, without personal details>
**Answer:** <two to five plain sentences; steps numbered when there is a procedure>
**Source:** <document, section, date>
**If this does not settle it:** <who to ask: the owner, the manager, the provider through the owner>
```

## Library entry

```markdown
## <topic>: <the question in its usual form>
Answer: ...
Source: <document, section, date>. Approved by the owner on YYYY-MM-DD. Review by YYYY-MM-DD.
```

## Step by step

1. **Sort** the question with the table above.
2. **Find the source**. No source, no answer: write the gap and the question to ask instead.
3. **Draft** in the owner's language and the `voice` tone, plain words, no jargon unless the payslip uses it, then
   explain it.
4. **Check** the draft: every rule has a source; no figure from memory; nothing about another person.
5. **Hand over** the draft in the thread; once {{owner_display}} approves it, add it to `answers/<topic>.md`.
6. **Review** library entries when a source document changes or a year turns.

## Rules

- A rate, a threshold, a ceiling or a legal right is quoted from a document with its date, or not stated.
- A personal answer is written for one person and stored only in the thread's draft, never in the library.
- The library holds no name and no amount of a named person.

## Quality checks

- [ ] The answer fits in a short message.
- [ ] The source is named and dated.
- [ ] The sensitive cases were not answered but handed over.

## Where it goes

Drafts as a note in the thread; approved answers in `answers/<topic>.md` in the workspace. The role `people` may
reuse them for the handbook.
