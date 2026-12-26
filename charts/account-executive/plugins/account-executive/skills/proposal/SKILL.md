---
name: proposal
description: Writes a proposal or a quote from the space's offer: the buyer's problem, the scope in and out, the price, the terms, two or three options, the validity date and the next step to sign. Use for "write the proposal", "send them a quote", "pricing for", "devis", task proposal. Not for a price that is not in the offer (that is a decision for the owner, see negotiation) nor for a contract text.
---

# A proposal or a quote

A proposal restates the buyer's problem better than they did, then shows one clear way to solve it at a price from the
offer. It is a file the owner reviews, sends and signs.

## Inputs to ask for

- The deal file with its qualification (at least the pain, the metrics and the decision process).
- What the customer asked for, the budget heard, the due date.
- Whether a quote alone (one page) or a full proposal is wanted. A quote is enough under about the offer's average
  deal and with one decision maker.

Do not write a proposal for a deal whose pain and decision maker are unknown: answer what is missing.

## Steps

1. Read the `offer` block: products, prices, units, what is included. Read `deal-rules`: standard terms, currency.
2. Write the **problem** in three lines with the buyer's own figures.
3. Define the **scope**: what is included, and what is **not** (a short list that prevents disputes later).
4. Build **options** (good, better, best): two or three, each a real package from the offer. The recommended one is in
   the middle and marked. Never a single price with nothing to choose from.
5. Price every line from the offer. A line the offer does not price, a discount, a different payment term: write it as
   "to be decided by the owner" and list it in the note to the lead with your recommendation.
6. Write the **return** in one line when the metrics allow it: "pays back in N months at the figures given".
7. Set the **validity** (30 days by default, or as `deal-rules` says) and the **next step**: who signs, by when, how.
8. Save the file, write a `proposal` document with `knowledge_write`, move the deal to the proposal stage only if its
   exit criteria are met.

## Template

```markdown
# Proposal for <company>, v<N>, <date>

## Your situation
<three lines, their figures>

## What we propose
<one paragraph: the outcome, not the features>

## Options
| | Essential | Recommended | Complete |
|---|---|---|---|
| Includes | ... | ... | ... |
| Price | ... | ... | ... |

## Not included
- ...

## Terms
- Payment: <from deal-rules> | Duration: ... | Start: ...
- Valid until: <date>

## Next step
<who signs, by when; the start date that follows>
```

(The headings speak to the customer in the customer's language; adapt them to the voice of the space.)

## Rules

- Every price comes from the offer or is marked "to be decided by the owner".
- Scope "not included" is never empty.
- A new version gets a new file (`-v2`), and the document names what changed.

## Mistakes to avoid

- Sending a proposal to replace a conversation: present it in a meeting when possible.
- Ten pages of company history before the price.
- A discount pre-applied "to be safe".

Written to `proposals/<company>-vN.md` and as a `proposal` document.
