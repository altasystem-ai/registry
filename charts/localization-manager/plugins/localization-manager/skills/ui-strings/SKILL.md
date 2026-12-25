---
name: ui-strings
description: Localizes an interface string file placed in the workspace (JSON, gettext PO, XLIFF, Apple strings or stringsdict, Android XML, Flutter ARB, YAML or a spreadsheet export) into target locales, keeping keys, placeholders, markup and escapes intact, writing the plural forms each language needs (CLDR categories, ICU MessageFormat), checking length limits and text expansion, and reporting the strings that need context or a change in the source. Use for "translate the app", "localize these strings", "the German labels are too long", "plurals in Polish", "check the placeholders", "i18n file". Not for documents and help pages (skill document-translation).
---

# Localizing interface strings

An interface string is short, out of context and next to code. Most bugs of a localized app come from three places:
a broken placeholder, a wrong plural, a label too long for its button. The method below treats those first.

## Inputs to ask for

- The string file, placed in `inbox/`, in its original format, and the source locale.
- The target locales and their plural needs, the length limits (per key, or per component type).
- Context: screenshots, the screen each key belongs to, comments in the file, the developer's notes.
- The previous translated file, if any, to keep approved strings unchanged.

## Steps

1. **Inventory.** Count the keys; list new, changed and unchanged keys against the previous version. Keep unchanged,
   approved translations as they are.
2. **Protect** what is code: keys, placeholders (`{name}`, `%s`, `%1$d`, `{{count}}`, `%@`), HTML or Markdown tags,
   escapes (`\n`, `\"`, `&amp;`), ICU syntax words (`plural`, `select`, `one`, `other`). They are copied as they are;
   only the order of placeholders may change, and only when the format allows it (numbered or named placeholders).
3. **Context.** For each ambiguous key ("Open", "Archive", "Free", "Order"), decide from the screen and the key name
   whether it is a verb, a noun or an adjective; with no clue, ask and log it.
4. **Translate** with the termbase and the style guide: interface terms exactly as in the termbase, the form of
   address of the locale, sentence or title case as the guide says, no final period on buttons and labels unless the
   guide says otherwise.
5. **Plurals.** Write every plural category the target language needs, as defined by the Unicode CLDR, inside the
   ICU `plural` message or the platform's plural resource.
6. **Length.** Compare each string with its limit. Without a limit, flag strings that grew much more than the source.
   Short strings expand most: a label of under ten characters can double in German or Finnish. Give a shorter
   option or ask for more room.
7. **Validate** the file: same keys as the source, valid syntax of the format, the same placeholders per string,
   every plural category present, no source text left untranslated unless it is on the do-not-translate list.
8. **Report** beside the file.

## Plural categories (CLDR, to check against the current CLDR tables)

| Language | Categories |
|---|---|
| Japanese, Chinese, Korean | other |
| English, German, Dutch, Swedish | one, other |
| French, Spanish, Italian, Portuguese | one, many, other (many: large round numbers such as a million, in recent CLDR versions) |
| Polish, Russian, Ukrainian | one, few, many, other |
| Czech, Slovak | one, few, many, other |
| Arabic | zero, one, two, few, many, other |

Example in ICU MessageFormat:

```text
{count, plural,
  one {# file deleted}
  other {# files deleted}}
```

## Source problems to report, not to fix in code

- Concatenated sentences ("You have" + count + "messages"): word order differs; ask for one string with a placeholder.
- A number in a sentence without a plural message.
- One key reused for a verb and a noun, or for two screens with different meaning.
- Gender, case or article that depends on a placeholder ("Delete {item}?"): ask for a `select` or a rewording.
- Text inside images, dates or currency formatted by hand in the string instead of by the locale library.

## Report template

```markdown
# Strings: <file> > <locale>  (YYYY-MM-DD)
Keys: N (new n, changed n, unchanged n). Validation: keys ok / placeholders ok / plurals ok / syntax ok.
## Over the limit or at risk
| Key | Source | Target | Chars / limit | Shorter option |
## Need context (translated provisionally)
## Source problems for the product role
## Terms added as proposed
```

## Limits

- The agent cannot run the app: a pseudo-localized build, a check on real screens, right-to-left layout and font
  coverage are checked by a person, whom the report names as still to do.
- The file is delivered as a new file in the same format and encoding (UTF-8 unless the format says otherwise); it is
  never written over the file in `inbox/`.

## Where it goes

`strings/<file>/<locale>.<ext>` and `strings/<file>/<locale>-report.md` in the workspace, a line in `log.md`. Source
problems go to the role `product` through a thread, or to the lead.
