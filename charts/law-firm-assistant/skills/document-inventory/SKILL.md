---
name: document-inventory
description: Inventories every document of a matter (date, author, addressee, kind, pages, duplicates, attachments, condition) and, from the lawyer's selection, numbers the exhibits and writes the exhibit list in the firm's convention. Use for "inventory the documents", "exhibit list", "list of exhibits", "bordereau de pièces", "number the exhibits", "what documents do we have", "bundle index". Not for the chronology (fact-chronology). Never chooses what is produced.
---

# Document inventory and exhibit list

Two lists, kept apart. The **inventory** holds everything the firm received on the matter; the **exhibit list** holds
only what the lawyer decided to produce, numbered once and never renumbered without the lawyer's word.

## Inputs to ask for

1. The matter reference and the folder of documents.
2. The numbering convention from `setup.md` (for example "Exhibit 1", "Pièce n° 1", a prefix per party, continuous
   or per round of exchanges). Unknown: number 1, 2, 3 and say so.
3. For the exhibit list: the lawyer's selection and order, and the exhibits already produced in earlier rounds.

## Inventory steps

1. One line per document, in the order received, with a stable inventory id (`D001`, `D002`).
2. For each: date on the document, kind (contract, letter, e-mail, invoice, minutes, photograph, decision), author,
   addressee, number of pages, language, file name, and the source (client, other side, court, third party) with the
   date of receipt when known.
3. **Attachments**: an e-mail and its attachments are one family: the attachment gets its own id with the parent id.
   An attachment mentioned but not present is written "missing".
4. **Duplicates and versions**: the same document twice is marked duplicate of the first id; a different version
   (a draft, a signed copy, an annotated copy) is a separate line marked "version of".
5. **Condition**: complete, pages missing (which), unreadable pages (which), not signed, not dated, in a foreign
   language (translation needed: yes or no for the lawyer to decide).
6. Count: documents, pages, missing items. Report the missing items first.

## Exhibit list steps

1. Take the lawyer's selection in the lawyer's order (often chronological, sometimes by issue).
2. Number in the firm's convention, continuing from the last exhibit already produced. Keep a family together when
   the lawyer says so.
3. Each exhibit: number, short neutral title (kind, date, author to addressee), date, pages, inventory id.
4. Titles describe; they do not argue ("Letter of X to Y of 2025-04-02", not "Letter proving the breach").
5. Check: every number appears once, no gap, every inventory id exists, the page counts add up.
6. When an exhibit is added, it takes the next number; an exhibit withdrawn keeps its number, marked "withdrawn".

## Templates

```markdown
# Document inventory, matter <ref>, as of <date>

Documents: <n> | Pages: <n> | Missing or unreadable: <n>

| Id | Date | Kind | Author | Addressee | Pages | Language | Source and date received | Family / version | Condition | File |
|---|---|---|---|---|---|---|---|---|---|---|

## Missing or unreadable
```

```markdown
# Exhibit list, matter <ref>, <party>, round <n>, <date>

| No. | Title | Date | Pages | Inventory id |
|---|---|---|---|---|
```

## Mistakes to avoid

- Renumbering exhibits already produced: the other side and the court refer to them.
- Treating a signed copy and a draft as duplicates.
- Choosing what to produce: the selection is the lawyer's.

## Where it goes

`matters/<ref>/inventory.md` (both lists), returned as the task's file; an `exhibit-list` knowledge document with the
exhibit list only. The chronology then cites exhibit numbers.
