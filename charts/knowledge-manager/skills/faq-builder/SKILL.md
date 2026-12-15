---
name: faq-builder
description: Builds and keeps the internal FAQ from questions people ask again and again (chat, mail or support exports, onboarding notes): clusters and counts them, writes one answer each to be found (question as people ask it, short answer first, link to the source page, owner, date), and turns repeated gaps into new pages. Use for "FAQ", "people keep asking", "same questions every week", "internal help page", "answers for newcomers". Not for answers to customers (the support role) nor for a full procedure (skill procedure-capture).
---

# An internal FAQ from repeated questions

The FAQ answers what people actually ask, in their words, and points to the page that holds the full answer. The
method borrows from knowledge-centred service practice (capture the question in the asker's words, reuse before
writing, improve the answer each time it is used) and from plain-language writing.

## Inputs to ask for

- Exports of the places where questions are asked: a team chat channel, a shared mailbox, onboarding notes, the
  questions the lead or a team lead answers each week. With dates, and with names removed or replaced by roles.
- The period covered (a month or a quarter).
- The pages that already exist (the knowledge map, skill `knowledge-audit`).

## Steps

1. **Extract** every question, in the asker's words, with its date and the role of the asker. Leave out personal
   matters (pay, health, one person's situation): they go to the people role or the owner, not to an FAQ.
2. **Cluster** questions that need the same answer. Name the cluster with the most common wording, not a formal one:
   "How do I book a day off?", not "Leave request process".
3. **Count** each cluster over the period. Keep a cluster when it was asked at least three times, or once by each
   newcomer, or once with a costly mistake behind it.
4. **Find the source.** For each cluster: one current page answers it (link it), several pages disagree (a finding
   for the owner of the domain), or none (a gap: propose a page, often through skill `procedure-capture`).
5. **Write the answer**: the question as a heading in the asker's words; the answer in one to three sentences first;
   then the steps or the link to the full page; then the owner and the date. Add the other wordings people used, so
   that a search finds it.
6. **Group** answers under the top-level labels of the shared space (skill `information-architecture`), at most 7
   groups, most asked first within each.
7. **Follow up.** Each period, re-count from new exports: a question still asked after it has an answer means the
   answer is not found or not clear. Change the wording or the place, not the people.

## Templates

```markdown
# Question log, period YYYY-MM to YYYY-MM

| Cluster | Wordings seen | Count | Asked by (roles) | Source page | State |
|---|---|---|---|---|---|
| How do I book a day off? | "days off?", "holiday request" | 9 | newcomers, sales | none | gap: page proposed |
```

```markdown
# Internal FAQ, updated YYYY-MM-DD

## <Group>

### <Question as people ask it>
<Short answer, one to three sentences.>
Full page: <title and place>. Also asked as: "...", "...".
Owner: <role>. Checked: YYYY-MM-DD.
```

## Rules

- An answer never contradicts its source page; when they differ, the page owner settles it and both are fixed.
- An answer without an owner and a check date is not published.
- No answer from memory or general knowledge for a company rule: if no source says it, it is a gap, not an answer.
- Answers name roles ("ask the finance role"), never a person's private contact.

## Mistakes to avoid

- Questions nobody asked, written to show off a topic.
- Long answers that copy the full page: two copies drift apart.
- Formal headings people never type: the FAQ is searched with the asker's words.

## Where it goes

`faq/questions.md` and `faq/faq.md` in the workspace, lines in `review/owners.md`, then an `internal-faq` document with
`knowledge_write`, superseding the previous one.
