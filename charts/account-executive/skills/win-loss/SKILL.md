---
name: win-loss
description: Closes a deal: writes the win or loss review (why, by element, with the buyer's words and the lesson), and for a won deal the handover to the success role (what was sold, promised and expected). Use for "we won", "we lost", "they signed", "they went with someone else", "close the deal", "hand over to", task deal-close. Not for a deal that is only stalled (pipeline).
---

# Win or loss review, and handover

Every closed deal teaches something. The review is short, honest and written within a week of the outcome, while
people remember. A won deal is also a promise to keep: the handover says what was promised.

## Inputs to ask for

- The outcome and the date; the reason the customer gave, in their words.
- For a loss: who won instead (a competitor, doing nothing, doing it themselves), if known.
- For a win: the signed scope, price and terms as the owner confirms them.

## Steps

1. Read the deal file: the qualification scores, the log, the proposals, the concessions.
2. Write the **primary reason** in one sentence, then the contributing reasons, each tied to an element: pain,
   metrics, economic buyer, champion, decision process, competition, price, timing, product fit.
3. Separate **what the buyer said** from **what the file shows**. They often differ; both are written.
4. Write **one lesson** that changes how the next deal is run (a question to add to discovery, a criterion to tighten,
   an offer gap to report to the lead). A lesson that changes nothing is not written.
5. Update `pipeline.md` (won or lost, date), move the deal file's summary to `closed/<company>.md`.
6. Write a `win-loss` document with `knowledge_write`.
7. **When won**, write the handover, save it as a `handover` document, and open a thread to the `success` role when it
   is in the space (otherwise give it to the lead) within two working days of the signature.
8. When the deal came from the prospector, tell it the outcome and the reason in one line.

## Template of the review

```markdown
# <Won | Lost>: <company>, <date>, <amount>

- Primary reason: ...
- Contributing: <element>: ...
- Buyer said: "..."
- The file shows: <scores at the end, days in each stage, concessions given>
- Competitor or alternative: ...
- Lesson: <one change for the next deals>
```

## Template of the handover

```markdown
# Handover: <company>

- Signed: <date>, <scope and option>, <price>, <term>, <payment>
- Contacts: <name, role, what they care about>
- Why they bought: <the pain and the metric, their words>
- Success as they defined it: <measurable, with a date>
- Promised during the sale: <every commitment, including concessions and their trades>
- Not included: <the scope left out>
- Risks: <what could make them leave>
- First milestone: <what, by when>
```

## Mistakes to avoid

- "Lost on price" as the reason without checking value, champion and timing first.
- A handover without the list of promises: the success role then breaks one.
- Blaming the buyer; the review is about what could be done differently.

Written to `closed/<company>.md`, and as `win-loss` and `handover` documents.
