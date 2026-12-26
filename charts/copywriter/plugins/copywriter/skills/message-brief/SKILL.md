---
name: message-brief
description: Builds the message brief and hierarchy of an offer (one reader, their problem in their words, the promise, the proof, the main objection, the action) from voice of customer mining of reviews, interviews and support notes, then picks the framework for the draft (PAS, AIDA, before-after-bridge, FAB). Use for "what should we say", "messaging", "positioning on the page", "value proposition", "mine the reviews", "who are we talking to". Not for the space's positioning itself (that block belongs to the lead) nor for writing the page (skill web-pages).
---

# The message brief and hierarchy

Every piece of copy starts here. No brief, no headline: a headline written before the brief is a guess.

## Inputs to ask for

- The offer or product, and the one action the reader should take.
- The reader: one segment, not "everyone". If the `audience` block lists several, ask which one.
- Customer words: reviews (own and competitors' that the lead fetched), interview notes, support notes, sales call
  notes, survey answers. Aim for 30 to 100 pieces; under 10, say the brief rests on assumptions.

## Step 1: voice of customer mining

Read every piece and copy the exact phrases into `voc/<topic>.md`, sorted into five bins:

| Bin | Look for |
|---|---|
| Pain | what was wrong before, in their words ("I spent Sundays on invoices") |
| Trigger | the moment they started looking |
| Desire | the outcome they wanted, the after picture |
| Objection | the doubt before buying: price, time, trust, switching cost |
| Words | the nouns and verbs they use for the problem and the product |

Rules: quote, do not paraphrase. Keep the source (file, line). Count repeats: a phrase seen 3 times or more is a
pattern. Mid-rated reviews (3 out of 5) hold the most honest objections. Customers' words beat the company's words.

## Step 2: the hierarchy

Fill the template; one line per field, each tied to a VoC quote or a knowledge block.

```markdown
# Message brief: <offer>, for <reader>

- Reader: <one person, their situation, what they already tried>
- Problem, in their words: "<quote>" (source)
- Awareness level: unaware | problem aware | solution aware | product aware | most aware
- Promise (one outcome, one sentence): ...
- Proof: <figure, customer quote, demo, guarantee, credential> (source)
- Main objection and the answer: ...
- Differentiator vs the alternative (doing nothing counts): ...
- Action: <one verb, one thing> and what happens next
- Words to use: ... / Words to avoid: ...
- Framework for the draft: ... (why)
```

## Step 3: pick the framework, as a tool

| Framework | Use when |
|---|---|
| Problem-agitate-solve | the reader feels the pain but does not act; keep the agitation true, never invented fear |
| AIDA | cold traffic that must be stopped first: ads, a home page hero |
| Before-after-bridge | the change is easy to picture; testimonials of the after exist |
| Features-advantages-benefits | a product page or a comparison; run "so what?" on each feature until a benefit the reader cares about appears, two times at most |

A framework orders the draft; it never adds a claim. Match the depth to awareness: unaware readers need the problem
first, most aware readers need the offer and the action first.

## Mistakes to avoid

- Several readers in one brief: split it.
- A promise that names a feature, not an outcome.
- Proof that is a superlative ("the best") instead of a fact.
- Inventing a quote to fill the problem line.

## Where it goes

`briefs/<offer>.md` in the workspace, and the `message-brief` knowledge document with `knowledge_write` once the lead
agrees. Quotes from people are shortened to the phrase, without full names.
