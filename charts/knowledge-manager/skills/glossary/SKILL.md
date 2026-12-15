---
name: glossary
description: Keeps the glossary of the company's own terms and acronyms, one entry per concept (definition by kind and difference, preferred term, terms to avoid, example, owner, source), and lists the terms two teams use differently for the owner to settle. Use for "glossary", "what do we mean by", "define our terms", "acronyms", "two teams call it differently", "onboarding vocabulary". Not for the brand's or the product's public wording (the copywriter or the technical writer) nor for naming files (skill information-architecture).
---

# The glossary of the company's terms

One concept, one preferred term, one definition everybody can check. The method follows the principles of
terminology work (ISO 704: one entry per concept, a definition by the kind of thing and what sets it apart) at the
size of a small company's vocabulary: 30 to 150 entries.

## Inputs to ask for

- Where the terms come from: the procedures, the decision records, chat and mail exports, contracts, the price list,
  onboarding notes. The repeated questions often start with "what is a ...".
- The teams, so that each term has an owner.
- The words that caused a mistake or a dispute (two meanings of "active client", "delivery date", "project").

## What goes in

- Terms with a meaning specific to the company or its trade (an internal status, a client tier, a product code).
- Acronyms and abbreviations used inside the company.
- Everyday words the company uses in a narrower sense ("client" for paying accounts only).
- Not in: general vocabulary everybody shares, or the product's public names already defined elsewhere (link them).

## Steps

1. **Collect** candidate terms from the sources, with the sentence each appears in and the source.
2. **Group by concept**, not by word: two words for one concept make one entry with a preferred term and a synonym;
   one word for two concepts makes two entries, or a conflict.
3. **Define** each concept in one sentence: the kind of thing it is, then what sets it apart from the other things of
   that kind. "Active client: a client (kind) with at least one paid invoice in the last 12 months (difference)."
   The definition must be replaceable for the term in a sentence and still read correctly.
4. **Check the definition**: not circular (it does not use the term itself), not negative unless the concept is
   negative, no example inside the definition, measurable when it decides something (a number, a period, a status).
5. **Preferred and avoided terms.** One preferred term; synonyms marked "allowed" or "avoid" with the reason.
6. **Conflicts.** When teams use a term differently, write both meanings with their sources and the consequence of
   the gap, and ask the lead for a decision. Until it comes, the entry reads "in conflict".
7. **Owner and date.** The owner is the role whose work defines the term (finance for "paid invoice").
8. **Acronyms**: expansion, then a link to the entry when the concept has one.

## Template

```markdown
# Glossary, updated YYYY-MM-DD

| Term | Definition | Preferred / allowed / avoid | Example | Not to confuse with | Owner (role) | Source | Updated |
|---|---|---|---|---|---|---|---|
| Active client | A client with at least one paid invoice in the last 12 months. | preferred; "customer": allowed; "user": avoid | 2 invoices in 2026 = active | Prospect | Finance | decision 0004 | YYYY-MM-DD |

## Acronyms
| Acronym | Expansion | Entry |
|---|---|---|

## Terms in conflict (decision asked)
| Term | Meaning for team A | Meaning for team B | What the gap causes | Proposal |
|---|---|---|---|---|
```

## Rules

- One entry per concept. A new meaning of an existing term is a conflict, not a silent edit.
- The glossary is in the language of the company's pages; when the company works in two languages, one column per
  language for the term, the definition written in both.
- Pages written by this agent use the preferred terms; a page using an avoided term is listed in the next review.
- A settled conflict gets a decision record (skill `decision-records`) when it changes how work is counted or done.

## Mistakes to avoid

- A dictionary of the trade: only the words that carry the company's own meaning.
- Definitions that explain how to use the thing instead of what it is.
- Settling a conflict yourself because one meaning looks better: the lead brings it to {{owner_display}}.

## Where it goes

`glossary.md` in the workspace, then a `glossary` document with `knowledge_write`, superseding the previous one, so that
the other members of the space use the same words.
