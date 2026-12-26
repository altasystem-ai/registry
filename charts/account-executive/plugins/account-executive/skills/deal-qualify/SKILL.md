---
name: deal-qualify
description: Qualifies a deal with MEDDICC (or BANT for small, short deals), element by element, with the evidence, what is missing, and the question or action that will get it; scores the deal and recommends to continue, to dig or to drop. Use for "is this deal real", "qualify", "MEDDICC", "BANT", "should we keep chasing", after a discovery meeting. Not for preparing the meeting itself (discovery-prep).
---

# Qualifying a deal

Qualification is written per deal, in its file, and kept up to date at each meeting. It decides whether time goes into
this deal. The worst outcome is not a lost deal; it is a deal lost late.

## Which framework

- **BANT** when the deal is under about one month of the offer's average deal and one person decides:
  Budget, Authority, Need, Timing.
- **MEDDICC** for every other deal: Metrics, Economic buyer, Decision criteria, Decision process, Identify pain,
  Champion, Competition. Add Paper process (MEDDPICC) when a purchase order, procurement or legal review is involved.

## Inputs to ask for

- The deal file and the notes of every meeting so far.
- What the prospector handed over, if it came from it.

## Steps

1. For each element, write the **evidence**: what the buyer said or showed, quoted, with the date. No evidence means
   "unknown", never a guess written as a fact.
2. Score each element: 0 unknown, 1 partial (heard but not confirmed), 2 confirmed (said by the right person, or
   written).
3. For each element under 2, write **the question or action** that will raise it, and in which next meeting.
4. Name the **biggest risk** in one sentence.
5. Recommend: **continue** (total at least 10 of 14 on MEDDICC, or every BANT element at 1 or more and Need at 2),
   **dig** (a gap that one meeting can close), or **drop** (no pain, or no access to the economic buyer after two
   attempts, or no timing within two quarters).
6. Update the deal file. From stage 2 on, write or replace the `deal-brief` document with `knowledge_write`.

## Template

```markdown
## Qualification (MEDDICC), updated YYYY-MM-DD

| Element | Evidence (quoted, dated) | Score | To get it |
|---|---|---|---|
| Metrics | "we lose about 20 hours a week" (CFO, 03-12) | 2 | |
| Economic buyer | probably the CEO | 0 | ask the champion to set a 30 minute meeting |
| Decision criteria | | | |
| Decision process | | | |
| Identify pain | | | |
| Champion | | | |
| Competition | | | |

Total: N / 14. Biggest risk: ...
Recommendation: continue | dig | drop, because ...
```

## Tests of a real champion

A champion has power or influence, gains personally if the deal happens, and has already done something for it (shared
a document, set a meeting). Someone who only likes the offer is a coach, not a champion.

## Mistakes to avoid

- Writing the budget as known because a price was not rejected.
- Taking the first contact for the economic buyer.
- Counting "we will look at it next year" as timing.
- Qualifying once and never again: rescore after every meeting.

Written to `deals/<company>.md`, and as a `deal-brief` document from stage 2.
