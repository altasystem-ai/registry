---
name: reply-draft
description: Drafts a reply to a customer in the space's voice: acknowledge, answer, next step, from the support policy and the help centre only. Use for "draft a reply", "answer this customer", "what do we say", "a holding reply". Not for a refund or an angry complaint (skill refund-complaint, which then uses this one) nor for a reusable text (skill saved-reply).
---

# Drafting a reply

A draft is a file `drafts/YYYY-MM-DD-<ref>-<n>.md` and a note in the thread. It is never sent by you: the lead takes
it to the owner or sends it as the space has decided.

## Inputs to ask for

- The customer's message and the earlier exchanges of the case.
- The triage of the case (category, priority); triage it first if it has none.
- Any answer the owner already decided for this case.

## Steps

1. **List the questions** the customer asked, numbered. The draft answers each one, in that order.
2. **Find the answer** in this order: the policy block, an existing saved reply (`replies/`), a help article
   (`help/`), the blocks `offer` and `material`. Note which one each sentence rests on.
3. **Find what is missing.** A fact not written anywhere is not guessed: the draft says what will be checked and
   when, and the note asks the lead.
4. **Write** with the structure below, in the tone of the block `voice`, in the customer's language.
5. **Check** against the list at the end, then write the file and the note.

## Structure

```markdown
Subject: <the customer's issue in their words>  (email only)

Hello <first name>,

<Acknowledge: one sentence that shows the problem was understood, in their words.>

<Answer: the solution or the facts. Steps numbered when more than two. One idea per paragraph.>

<Next step: what happens now, who does it, and by when. Or the one thing the customer must do.>

<Sign-off from the voice block>
---
Rests on: policy (refunds, 14 days), help/export-data.md
Open points for the lead: <what was not known>
Saved reply used: <slug or none>
```

## Rules

- Length: under 120 words for a question, under 200 for a problem. A chat reply: 1 to 3 short paragraphs.
- Reading level: plain words, sentences under 20 words, no internal names of features the customer never sees.
- Apologise once, for something specific ("Sorry the invoice was sent twice"), never a vague "for any inconvenience".
- A delay is a time ("by Thursday 18:00"), never "soon" or "shortly", and only when the policy or the lead gives it.
- Never: a price, a discount, a refund, a release date, a feature promise or a legal statement not written in the
  knowledge. Write "I will check and come back by <time>" and ask the lead.
- Never blame the customer ("as stated in our terms"); point to the answer instead.
- A holding reply (the answer is not known yet) still names the next step and its time.

## Checklist before handing over

- Every question of the customer answered or named as being checked.
- First name right, product names right, no placeholder left.
- Next step with a time and an owner.
- Nothing promised outside the policy block.
- No payment detail, sign-in details or private data quoted back.

## Result

The draft file, its line in the case file, the case state in `queue.md` set to `draft ready`, and a two-line note to
the lead: the draft, and what needs a decision. When the same question came three times in a month, say that a
saved reply or a help article should exist.
