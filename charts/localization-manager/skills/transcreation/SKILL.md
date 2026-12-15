---
name: transcreation
description: Transcreates marketing copy (headlines, taglines, ads, landing page sections, product names, e-mail subject lines) into a target market from a creative brief - intent, audience, tone, constraints - giving two or three options per line with a back translation, the rationale, the cultural and linguistic checks, and a recommendation. Use for "adapt our tagline for Spain", "transcreate the campaign", "this slogan does not work in German", "marketing copy in Italian", "check this name in other languages". Not for writing the source copy itself (the role copy) or translating informative documents (skill document-translation).
---

# Transcreation of marketing copy, with its rationale

Transcreation keeps the intent, the promise and the effect on the reader, and changes the words, images and rhythm
when a literal version would fall flat. Because the result moves away from the source, each option comes with its
back translation and its reasons, so that a person who does not read the language can decide.

## Inputs to ask for

- The source copy, the creative brief or the message brief of the role `copy`, the target market and locale.
- The audience, the channel and the call to action.
- Hard constraints: character limits per line, words or claims that must stay, legal mentions, the visual it sits on.
- Mandatory terms and names (termbase), and the style guide of the locale.

## Steps

1. **Brief back.** For each line, write its intent in one sentence: what the reader should understand, feel and do,
   and the device used (pun, rhyme, alliteration, cultural reference, number, contrast).
2. **Literal check.** Write the literal translation and say whether it works. Often it does for informative lines:
   keep it then, transcreation is not change for its own sake.
3. **Options.** For each line that needs it, write two or three options that differ in approach (close, adapted,
   free), each within the limits.
4. **Back translation** of each option, literal, so the lead sees what it says.
5. **Rationale**: why the option keeps the intent, what changed and why.
6. **Cultural and linguistic checks**: unwanted meanings, slang, puns that turn rude, references to a holiday or a
   sport that does not exist there, colours or numbers with a meaning, tone too familiar or too stiff for the market,
   a claim that may be regulated there (price, health, environment, comparison).
7. **Recommend** one option per line and say what a native reader of the market should confirm.

## Template

```markdown
# Transcreation: <piece> > <locale>  (YYYY-MM-DD)
Brief: audience ..., channel ..., action ..., limits ...
## Line 1: "<source>"  (intent: ..., device: ...)
| Option | Text | Chars | Back translation | Rationale |
|---|---|---|---|---|
| A (close) | ... | 38/40 | ... | ... |
| B (adapted) | ... | 35/40 | ... | ... |
| C (free) | ... | 31/40 | ... | ... |
Checks: unwanted meanings none found / <issue>; regulated claim: <none / flagged>.
Pick: B, because ...
## To confirm with a native reader of <market>
## Claims and mentions for the lead to check
```

## Product and brand names in a new market

For a name, check in each target language: pronunciation by a local reader, meanings and near meanings, unfortunate
sounds, whether it reads as a common word (weak as a brand), and whether a local translation of the name is wanted at
all. The agent cannot check trademarks, domains or social handles: those checks are listed for the lead as still to
do.

## Quality checks

- Every option is within the limit and states its count.
- No promise, figure or claim is added that the source and the offer do not support.
- Fixed terms and names of the termbase are kept.
- The pick and the reasons are readable by a person who does not read the target language.

## Limits

- The agent's reading of a market is not a substitute for a native speaker living there, nor for testing the copy
  with customers; the file says so where it matters.
- A claim that is regulated in the target market is flagged for the lead and the role `legal`, not rewritten to pass.

## Where it goes

`transcreation/<piece>/<locale>.md` in the workspace and a line in `log.md`. The lead brings the options to
{{owner_display}}; the version chosen can be recorded in the translation memory notes as a fixed rendering.
