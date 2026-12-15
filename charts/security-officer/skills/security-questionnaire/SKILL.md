---
name: security-questionnaire
description: Answers a customer's security questionnaire (a spreadsheet, a portal export, a due diligence list such as SIG Lite or CAIQ) from the company's answer library, with evidence for each answer, never claiming a control that is not in place, and keeps the library up to date. Use for "security questionnaire", "vendor assessment", "due diligence", "the customer asks about our security", "fill this security form", "trust questions". Not for assessing one of the company's own suppliers (skill supplier-review).
---

# A customer's security questionnaire

The answer library is the source; the questionnaire is a view of it. Each answer is true today, has evidence, and is
dated.

## Inputs to ask for

- The questionnaire file, the customer, the deadline, and the contract or deal it belongs to.
- Which documents may be shared with this customer (policies, the baseline summary, a certificate) and under which
  confidentiality terms.
- The answer library (`questionnaires/answer-library.md`); the first time, the policies and registers.

## The answer library

```markdown
| ID | Topic | Question (canonical) | Answer | Status | Evidence | Last checked | Owner |
|---|---|---|---|---|---|---|---|
| A-014 | Access | Is multi-factor sign-in enforced? | Yes, for all staff on mail, files and finance tools. | in place | access review YYYY-Qn | YYYY-MM-DD | Ops |
```

Status is one of: in place (evidence, less than 12 months old), partly (say what is covered), planned (with a date
{{owner_display}} agreed), not in place, not applicable (say why).

## Steps

1. **Map** every question to a library line by topic (governance, people, access, devices, data, backups, incidents,
   suppliers, development, physical, privacy). Count: matched, new, ambiguous.
2. **Answer** matched questions from the library, adapted to the wording, never stronger than the library line.
3. **New questions**: draft from the policies, registers and baseline. With no evidence, the answer is "partly",
   "planned" or "no", followed by the compensating measure if one exists.
4. **Questions for the owner**: list each one the files cannot answer, with the two or three possible answers.
5. **Check** the whole: no "yes" without evidence; consistent answers between questions on the same topic; no detail
   that helps an attacker (internal names of systems, versions, network layout).
6. **Update the library** with every new approved answer, after the lead brings the approval.

## Template of the reply file

```markdown
# Questionnaire <customer>, due YYYY-MM-DD

Questions: N. Answered from library: N. New drafts: N. Waiting for the owner: N.
Answers "no" or "partly": N (listed below, with the plan to share if asked).

## Questions for {{owner_display}}
1. Q<nn>: <question>. Options: ... Recommended: ...

## Answers (same order and numbering as the customer's file)
| Q | Answer | Status | Evidence to attach |
```

## Rules

- Never claim a control, a certification or a test that is not in place. An honest "no, planned for <month>" keeps a
  deal; a false "yes" breaks a contract and may be a misrepresentation.
- A certification is named only with its scope and its date, as on the certificate.
- Attach evidence only when the customer asks and the lead agrees; prefer a summary to a raw export.

## Mistakes to avoid

- Answering the question asked in a previous questionnaire instead of this one.
- "Yes" to a question with two parts when only one is true.
- Letting the library age: a line not checked in 12 months is marked "to re-check" before reuse.

## Where it goes

`questionnaires/YYYY-MM-DD-<customer>.md` and `questionnaires/answer-library.md` in the workspace, then the
`answer-library` document with `knowledge_write` (approved answers only), superseding the previous one. The answer
file goes to the lead; {{owner_display}} sends it.
