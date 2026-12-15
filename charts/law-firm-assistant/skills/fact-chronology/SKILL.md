---
name: fact-chronology
description: Builds the chronology of facts of a matter from its documents, one dated fact per line with the source document, page and paragraph, sorted by date, tagged by issue and person, with the gaps and contradictions between documents listed apart. Use for "chronology", "timeline of facts", "what happened when", "chrono", "summarise the file by date", "facts for the brief". Not for deadlines (deadline-calendar) or for a reading of the law (research-memo).
---

# Chronology of facts with sources

A chronology is the backbone of a matter: the lawyer writes the statement of facts from it and checks every
sentence against the page it points to. Its value is the reference, not the summary.

## Inputs to ask for

1. The matter reference and the documents to use (by default, every file in `matters/<ref>/documents/`).
2. The period that matters, if the lawyer wants one.
3. The issues the lawyer wants the facts sorted by (for example: formation of the contract, performance, notice,
   loss). Without them, tag by person and kind of event.
4. The exhibit numbers, if the exhibit list already exists (skill `document-inventory`): the chronology then cites
   exhibits rather than file names.

## Steps

1. **Read every document in full**, in order of the inventory. Note the pages that are illegible, missing or blank.
2. **Extract** each fact that has a date or can be placed in time: who did what, to whom, how (letter, message,
   meeting, payment). One fact per line, written neutrally, in the past tense, as close to the document's words as
   possible. A key sentence is quoted word for word in quotation marks.
3. **Source** each fact: document (exhibit number or file name), page, paragraph or time stamp. A fact stated in
   two documents gets both sources.
4. **Date precision**: exact date; month only (`2025-03`); approximate (`c. 2025-03`, with why); undated but placed
   between two facts (write `between <date> and <date>`). Write dates as `YYYY-MM-DD`; keep the document's own
   format in the quote.
5. **Kind of source**: the document itself (a contract, a letter), a later account of the event (a witness
   statement, an e-mail recalling a meeting), or the client's own account (intake). The lawyer weighs them; you only
   label them.
6. **Sort** by date, then by time, then by order in the documents.
7. **Tag** each fact by issue and by person.
8. **Contradictions and gaps**: two sources that give a different date, amount or account of one event go to a
   separate section, side by side; a period with no document, an attachment mentioned but not in the file, a letter
   answered but not found.
9. **Check**: open each reference again and confirm the page; count the facts per document so no document was skipped.

## Template

```markdown
# Chronology, matter <ref>, version <n>, <date>

Documents read: <count> (list in the inventory) | Period: ... | Pages unreadable or missing: ...

| # | Date | Fact | Persons | Issue | Source (exhibit or file, page, paragraph) | Kind of source | Quote |
|---|---|---|---|---|---|---|---|

## Contradictions between documents
| Event | Source A says | Source B says | References |
|---|---|---|---|

## Gaps and missing documents
## Persons named (name, role, first mention)
```

## Rules

- No fact without a source. No inference written as a fact ("X knew that..."): only what the document says.
- No characterisation (breach, fault, negligence, bad faith): that is the lawyer's reading.
- Facts of another matter are never added, even when the same parties appear.

## Mistakes to avoid

- Dating a fact by the date of the document that reports it: a letter of 10 May about a meeting of 2 May gives the
  meeting on 2 May, sourced to the letter.
- Merging two events because they are close in time.
- Losing the page reference when a document is renumbered: update the chronology when the exhibit list changes.

## Where it goes

`matters/<ref>/chronology.md`, returned as the task's file; a `fact-chronology` knowledge document with the matter
reference, the period, the count of facts, and the gaps and contradictions found, without client facts.
