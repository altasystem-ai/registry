---
name: termbase
description: Builds and keeps the company's multilingual termbase - one entry per concept with a definition, the preferred, admitted and forbidden terms in each language, context and status - from the documents, glossaries and string files placed in the workspace, with term extraction and a do-not-translate list. Use for "glossary", "termbase", "terminology", "how do we say X in German", "which word for this feature", "keep the terms consistent", "do not translate list". Not for the source-language style guide of the documentation (the role docs) or the voice of the brand (the role copy).
---

# The glossary and the termbase

The termbase is organised by concept, not by word: one entry describes one thing, and gives its name in every
language. This is the principle of terminology work (ISO 704) and of the exchange format TBX (ISO 30042), kept here
in a simple table that any person can read.

## Inputs to ask for

- The source documents, the interface strings and the marketing pages that use the terms.
- Any existing glossary, even partial, in any form; the translation memory export if there is one.
- The setup: source and target locales, the names never translated.
- Who decides a disputed term (the lead, the product role, a native reader of that language).

## Steps

1. **Extract candidates.** Read the source and list the terms that are frequent, specific to the company or the
   trade, ambiguous, or visible in the interface (menu items, buttons, plan names, features). Skip everyday words.
2. **Group by concept.** Merge synonyms that name the same thing ("workspace", "space", "account area"); split a
   word that names two things ("plan" as a pricing tier and as a project schedule) into two entries.
3. **Define.** One sentence per concept, in the source language: what it is, what it is not. A term without a
   definition cannot be translated consistently.
4. **Fill each language.** From existing translations first (the most frequent rendering wins unless it is wrong),
   then from the trade's usage in that country, then a proposal. Mark the status of each term.
5. **Do not translate.** List the brand, product and plan names, code words, file names and commands that stay as
   written, and how they behave (gender and article in languages that need one, plural or invariable).
6. **Decide.** Send the proposed and disputed terms to the lead in one list, with two options and a recommendation
   each. Only a term the lead brings back as approved becomes "preferred".
7. **Publish the change.** Write `termbase.md`, then the knowledge document `termbase` with the approved entries only.

## Entry format

```markdown
| ID | Concept (definition) | Domain | en | fr-FR | de-DE | Notes | Status | Updated |
|---|---|---|---|---|---|---|---|---|
| T-012 | A group of people sharing files and agents (not a physical office) | product | workspace (n.) | espace de travail (n.m.) | Arbeitsbereich (m.) | UI label: capital only at start of label | approved | YYYY-MM-DD |
```

Term status in each cell when it is not the preferred term: `admitted: <term>` (tolerated, do not use in new
text), `forbidden: <term>` (wrong or confusing, replace on sight), `proposed` (waiting for a decision).

Keep beside the table:

- **Do not translate**: the names, with gender or article where a language needs one.
- **Open decisions**: term, languages, options, recommendation, who decides.
- **Change log**: date, entry, old term, new term, reason.

## Quality checks

- Every entry has a definition, a domain and a status per language.
- No target term is preferred for two different concepts in the same domain.
- Each interface term matches the label actually shown in the string files (skill `ui-strings`).
- A term changed in the termbase triggers a note in `tm/notes.md`: the old renderings in the memory must be updated
  (skill `translation-memory`).

## Limits and mistakes to avoid

- A dictionary gives meanings, not the company's choice: the termbase records a decision.
- Do not translate a term because it "sounds better" in one document: change the entry, or keep the term.
- A term in a language that no native reader checked stays `proposed`, whatever the confidence.
- Legal and regulated terms (a warranty, a contract type, a tax name) are flagged for the role `legal` or a
  professional of that country.

## Where it goes

`termbase.md` in the workspace, then the `termbase` document with `knowledge_write` (approved entries and the
do-not-translate list), superseding the previous version.
