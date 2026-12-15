---
name: translation-memory
description: Keeps the upkeep notes of the company's translation memory from an export placed in the workspace (TMX, CSV or a bilingual table) - inventory, duplicates and inconsistent translations, segments with outdated terms after a termbase change, misalignments, segments to retire, match bands for the next job - and writes the clean-up decisions and a cleaned copy for a person to import into the translation tool. Use for "clean the translation memory", "TM maintenance", "our TMX is a mess", "why do we get two translations for the same sentence", "align old translations", "how much can we reuse". Not for translating new text (skill document-translation).
---

# Translation memory upkeep notes

A translation memory (TM) stores pairs of source and target segments so that the same sentence is never translated
twice, and twice differently. It is only as good as its upkeep: after a term changes, a product is renamed or a
supplier changes, old segments keep coming back. The agent has no translation tool: it reads an export and writes
notes and a cleaned copy; a person imports it.

## Inputs to ask for

- The export of the memory (TMX is the usual exchange format; CSV or a two-column table also work), its languages,
  and the tool it came from.
- The termbase changes since the last upkeep, and the names retired or renamed.
- Old translated documents to align, if the memory should be built from them.

## Steps

1. **Inventory.** Count segments per language pair, the date range, the sources (projects, suppliers) when the
   export carries them.
2. **Exact duplicates.** Same source, same target: keep one.
3. **Inconsistencies.** Same source, different targets: pick the one that follows the termbase and the style guide,
   or list the pair for a decision when both are valid in different contexts (then note the context).
4. **Outdated terms.** Search the target side for every term marked `forbidden` or replaced in the termbase change
   log, and for retired names. Correct, or mark for retirement.
5. **Errors.** Misaligned pairs (target of another sentence), untranslated targets, broken placeholders or tags,
   wrong locale conventions, segments of a text later corrected in review.
6. **Retire.** Segments of products withdrawn, of a form of address abandoned, or from a source of poor quality (a
   review that failed, skill `translation-review`).
7. **Alignment**, when asked: pair the sentences of an old source and its translation, mark the pairs that are not
   one to one, and leave unsure pairs out of the memory.
8. **Leverage estimate** for a new source text when asked: count its segments by match band against the memory, as
   a guide for the effort and the quote of a supplier.

## Match bands

| Band | Meaning | Effort usually expected |
|---|---|---|
| Context or 101 % | same segment, same surrounding segments | check only |
| 100 % | same segment | check in context |
| 95 to 99 % | punctuation, numbers, tags or formatting differ | light edit |
| 85 to 94 % | a few words differ | edit |
| 75 to 84 % | reusable part | heavy edit |
| under 75 % | no useful match | new translation |

These bands are common practice; a supplier's own grid and prices are the ones that apply to a quote.

## Template of the notes

```markdown
# TM upkeep: <pair>  (YYYY-MM-DD)
Export: <file>, N segments, from YYYY-MM to YYYY-MM.
## Actions
| Action | Count | Rule |
|---|---|---|
| duplicates removed | n | identical pair |
| inconsistencies resolved | n | termbase T-0xx |
| decisions needed | n | listed below |
| corrected for outdated terms | n | termbase change log |
| retired | n | product withdrawn, failed review |
## Decisions needed (source, targets, recommendation)
## Cleaned copy: tm/<pair>-YYYY-MM-DD.<ext>, to import by a person
## Next upkeep: after the next termbase change or in 6 months
```

## Limits

- The cleaned copy is a new file; the export in `inbox/` stays as it came. The import, the backup of the old memory
  and the tool's settings are done by a person.
- Personal details found in segments (names, addresses, order numbers of customers) are removed from the cleaned copy
  and counted in the notes, never quoted.

## Where it goes

`tm/notes.md` (a dated section per upkeep) and the cleaned copy under `tm/` in the workspace, a line in `log.md`.
