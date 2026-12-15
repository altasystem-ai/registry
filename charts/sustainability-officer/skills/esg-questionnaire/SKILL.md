---
name: esg-questionnaire
description: Answers a customer's, a bank's, an investor's or a tender's sustainability questionnaire (a supplier assessment, a rating platform's questions prepared offline, a funder's ESG due diligence list, the environmental criteria of a tender) from the company's answer library, with evidence for each answer, never claiming a practice or a figure that is not in place, and keeps the library up to date. Use for "ESG questionnaire", "CSR questionnaire", "sustainability assessment", "the bank asks about our carbon footprint", "supplier sustainability survey", "investor ESG due diligence", "environmental criteria of the tender". Not for a security questionnaire, which belongs to the security role, nor for assessing the company's own suppliers (skill responsible-purchasing).
---

# Customers' and funders' sustainability questionnaires

The answer library is the source; each questionnaire is a view of it. Each answer is true today, has evidence, and
is dated. Rating platforms and buyers mostly score what is documented: a policy, a measured figure, an action with a
date. The agent does not log into any platform: it prepares the answers and the list of documents to attach, and a
person enters them.

## Inputs to ask for

- The questionnaire file (or the questions copied as text), who sends it, the deadline, what is at stake (a contract,
  a loan, a listing, a tender score).
- Which documents may be shared with the sender (policies, the inventory summary, the code of conduct, the report)
  and under which confidentiality terms.
- The answer library (`questionnaires/answer-library.md`); the first time, the inventory, the plan, the dashboard, the
  policies and the workforce figures held.

## The answer library

```markdown
| ID | Theme | Question (canonical) | Answer | Status | Evidence | Period | Last checked | Owner |
|---|---|---|---|---|---|---|---|---|
| E-007 | Climate | Are greenhouse gas emissions measured? | Yes: scopes 1 and 2 and scope 3 categories 1, 4, 6 and 7, year YYYY, GHG Protocol, not verified. | in place | ghg/YYYY-inventory.md | YYYY | YYYY-MM-DD | Lead |
```

Themes: environment (climate, energy, waste, water, pollution, products), labour and human rights, ethics (anti-
corruption, data protection, fair business), sustainable purchasing, governance (who is in charge, targets, reporting).

Status is one of: in place (evidence, less than 12 months old), partly (say what is covered), planned (with a date
{{owner_display}} agreed), not in place, not applicable (say why).

## Steps

1. **Map** every question to a library line by theme. Count: matched, new, ambiguous.
2. **Answer** matched questions from the library, adapted to the wording, never stronger than the library line.
   A figure is quoted with its unit, period, scope and method, as in the source file.
3. **New questions**: draft from the inventory, the plan, the policies and the dashboard. With no evidence, the
   answer is "partly", "planned" or "no", followed by what exists and the date of the next step.
4. **Policies asked for**: when a policy is missing (environment, human rights, anti-corruption, purchasing), say so
   and offer a short draft for the owner to adopt, never answer as if it existed.
5. **Questions for the owner**: list each one the files cannot answer, with the possible answers.
6. **Check** the whole: no "yes" without evidence; figures consistent with the inventory and between answers; no
   claim the skill `green-claims` would refuse ("carbon neutral company", "eco-friendly"); one number per indicator
   across every questionnaire of the year.
7. **Update the library** with every new approved answer, after the lead brings the approval.

## Template of the reply file

```markdown
# Questionnaire <sender>, due YYYY-MM-DD

Questions: N. Answered from library: N. New drafts: N. Waiting for the owner: N.
Answers "no" or "partly": N (listed below, each with the planned next step).
Documents to attach: list, each approved by the owner: yes | pending.

## Questions for {{owner_display}}
1. Q<nn>: <question>. Options: ... Recommended: ...

## Answers (same order and numbering as the sender's file)
| Q | Answer | Status | Evidence to attach |
```

## Rules

- Never claim a practice, a figure, a label or a certification that is not in place. An honest "not yet, planned for
  <month>" keeps a relationship; a false "yes" can break a contract and mislead a funder.
- A label or a certification is named only with its scope and date, as on the certificate.
- An inventory is called "verified" only when a verifier's statement is in `inbox/`.
- Attach evidence only when the sender asks and the lead agrees; prefer a summary to a raw export.

## Mistakes to avoid

- Answering with last year's figure without saying the year.
- "Yes" to a two-part question when only one part is true.
- Different totals of emissions in two questionnaires of the same year.
- Letting the library age: a line not checked in 12 months is marked "to re-check" before reuse.

## Where it goes

`questionnaires/YYYY-MM-DD-<sender>.md` and `questionnaires/answer-library.md` in the workspace, then the
`sustainability-answers` document with `knowledge_write` (approved answers only), superseding the previous one. The
answer file goes to the lead; {{owner_display}} sends it.
