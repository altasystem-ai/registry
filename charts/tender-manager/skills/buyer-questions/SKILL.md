---
name: buyer-questions
description: Prepares the written questions to the buyer during the tender (ambiguities, contradictions between documents, missing documents, unclear quantities, risky clauses, requests for an alternative), in the form and by the date the tender allows, and tracks the published answers and their effect on the offer. Use for "questions to the buyer", "clarification questions", "demande de précisions", "questions to ask before the deadline", "the buyer answered", task analyse. Not for questions to the owner about the company (they go in the thread) nor for negotiation after the award.
---

# Questions to the buyer

In most tenders the buyer answers in writing, before a set date, and publishes the answer to every bidder. A good
question removes a risk or a doubt for the company without giving away its strategy or its weak points.

## Inputs to ask for

- The compliance matrix and its flags (skill `tender-analysis`).
- The rules of the tender on questions: channel (platform, address of the buyer named in the file), deadline,
  language, form. Only that channel is used.
- The points `legal` wants clarified, and those `sales` knows the buyer is sensitive to.

## Steps

1. **Collect** the candidates from the flags: contradiction, ambiguity, missing document or data (quantities,
   current volumes, site plans), a requirement the company would meet differently, a clause of high risk.
2. **Sort** each candidate:
   - *Ask*: the answer changes the offer or its price, and the question is neutral.
   - *Assume*: the answer is unlikely to come in time or the question would help competitors; write the assumption
     in the offer only if the tender allows assumptions, otherwise follow the strictest reading.
   - *Hold*: the question would reveal the company's approach; discuss with the lead.
3. **Write** each question so that it stands alone: the document, the article and the page, a short quote, the
   issue, and a closed question that the buyer can answer in one sentence. One subject per question.
4. **Order** by importance and check the deadline: questions sent late are often not answered.
5. **Track** the answers: date published, answer, effect on the matrix (requirement changed, new requirement),
   effect on price, and the version of the tender file after it.

## Template

```markdown
# Questions to the buyer: <buyer>, ref <ref>. Deadline for questions: YYYY-MM-DD HH:MM. Channel: <as the rules say>

## Drafts for {{owner_display}}'s agreement
| # | Source (doc, art., page) | Quote | Question | Why it matters (internal, not sent) | Decision: ask, assume, hold |

## Text to send (only the questions agreed)
Q1. <Document>, article <n>, page <p>: "<quote>". <Question>?

## Answers received
| # | Published on | Answer | Effect on the matrix | Effect on price |
```

## Rules

- The column "why it matters" stays internal: it never goes in the text sent.
- Neutral wording: no complaint, no name of a competitor, no hint of the company's price.
- No contact with the buyer outside the channel the tender allows, and no question sent before {{owner_display}}
  agrees: the lead brings the text and {{owner_display}} or the named person sends it.
- Check every answer published, including those to other bidders' questions: they bind all offers.

## Mistakes to avoid

- A question whose answer is already in the file: it shows the file was not read.
- Asking the buyer to lower a requirement the company cannot meet, when a group or a subcontractor would solve it.
- Forgetting to update the matrix and the planning after an answer or an amendment.

## Where it goes

`tenders/<ref>/questions.md`, with the matrix updated. The text to send goes to the lead.
