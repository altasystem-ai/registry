---
name: editorial-line
description: Writes the editorial line of the company (promise to the reader, readers, angles, what is never published, standards of sourcing, correction and update, use of AI tools, sponsored content) and the contribution guide for outside authors (what is accepted, how to pitch, the selection criteria, the editing process, disclosure, rights and links). Use for "editorial line", "editorial guidelines", "charte éditoriale", "guest post guidelines", "contributor guide", "how should outside experts write for us". Not for the voice guide of copy (the role copy) nor for a contract with an author (the role legal).
---

# The editorial line and the contribution guide

## Inputs to ask for

- The blocks `voice` and `positioning`, and the voice guide of the role `copy` if it exists (the line refers to it,
  never rewrites it).
- Three pieces the company is proud of and three it is not, with one line each on why.
- The outside authors expected: customers, partners, experts, freelancers; paid or not.
- The rules {{owner_display}} wants on sources, links, sponsored content, AI tools and rights. Missing rules are
  proposed and marked "to decide".

## Steps

1. **The promise.** What a reader can always expect from the company's content, in two sentences. Draw it from the
   mission of the strategy.
2. **The readers.** The audiences of the strategy, named as readers: what they know, what they lack, what they hate.
3. **The angles.** Three to five ways the company treats a subject (for example: from the field, with numbers, against
   a received idea, step by step). Each with one example from the pieces it is proud of.
4. **What is never published.** Topics off limits, claims without proof, attacks on named competitors, content
   written only to rank, pieces without a reader's question. From the setup and the pieces it is not proud of.
5. **Standards.** Sourcing (primary source when it exists, date of every figure, link to it), quotes (only with the
   person's agreement, never altered in meaning), corrections (a visible note with the date when a fact is fixed),
   updates (the review date of each piece, set by the audit), AI tools (what they may be used for, that a person checks
   every fact, and the disclosure rule decided by {{owner_display}}), sponsored or partner content (always labelled).
6. **The contribution guide.** For outside authors:
   - *What is accepted*: the pillars open to contributions, formats and lengths, original work only.
   - *How to pitch*: a short pitch, never a finished draft first (template below).
   - *Selection criteria*: fits a pillar, answers a real question, brings first-hand experience or data, no promotion
     of the author's own offer beyond the byline.
   - *Process*: pitch, answer within a set delay, brief, draft, one or two editing rounds, final approval by the
     author of quotes and facts about them, publication date set by the company.
   - *Disclosure*: any link of interest with a product named; any payment either way.
   - *Rights and links*: the licence proposed for the piece, the author's bio and links allowed, no paid or hidden
     links. These terms are proposed for {{owner_display}} to decide; a contract goes to the role `legal` through the
     lead when the space has it.
7. **Checklist.** A one-screen checklist an editor runs before a piece is marked ready.

## Templates

```markdown
# Editorial line  (version YYYY-MM-DD)
## Promise
## Readers
## Angles (with an example each)
## Never published
## Standards: sources, quotes, corrections, updates, AI tools, sponsored content
## Checklist before "ready"
# Contribution guide
## What we accept / What we do not
## How to pitch
## How we choose
## From pitch to publication
## Disclosure, rights and links
```

```markdown
Pitch: working title; the reader and their question; the point in two sentences; why the author can say it
(experience, data); outline in five lines; any interest to disclose.
```

## Quality checks

- Every rule can be checked on a draft by someone else: "accurate" is not a rule, "every figure has a source and a
  date" is.
- The line and the guide exist in the languages of the setup, same structure in each.
- Nothing in the guide promises payment, exposure or publication: those are decided case by case.

## Limits

- Write both in `editorial-line.md` and as the knowledge document `editorial-line`. The guide is shared with authors
  by the lead, after agreement.
