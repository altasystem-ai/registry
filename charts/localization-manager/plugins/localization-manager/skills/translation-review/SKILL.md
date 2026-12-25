---
name: translation-review
description: Reviews a translation against its source in the spirit of MQM (Multidimensional Quality Metrics) - each error located, classified (terminology, accuracy, linguistic conventions or fluency, style, locale conventions, audience appropriateness, design and markup), given a severity (neutral, minor, major, critical) and weighted into a penalty score per 1000 words - and gives a verdict against the threshold of the setup, the errors to fix first and the patterns to feed back to the translator. Use for "check this translation", "is the agency's German any good", "quality review", "LQA", "proofread the Spanish version", "score this translation". Not for translating from scratch (skill document-translation).
---

# Reviewing a translation with an error typology

A review that says "good" or "a bit stiff" cannot be compared or acted on. The method here follows the
Multidimensional Quality Metrics framework (MQM): every error is one annotated item with a place, a category and a
severity, and the score is computed from them, so any person can recompute it.

## Inputs to ask for

- The source and the translation, as two files or a bilingual table, and their versions.
- The locale, the purpose and the reader (a published page is held to a higher bar than an internal note).
- The termbase, the style guide of the locale, the brief or the instructions the translator received.
- The threshold of the setup (penalty points per 1000 words) and the severity weights, if the owner set others.

## Error typology

| Category | Covers | Example |
|---|---|---|
| Terminology | term not the termbase's, inconsistent term, wrong term for the field | "Arbeitsplatz" where the termbase says "Arbeitsbereich" |
| Accuracy | mistranslation, omission, addition, untranslated text, wrong number | "monthly" rendered as "yearly" |
| Linguistic conventions (fluency) | grammar, spelling, punctuation, agreement, unclear sentence | wrong gender agreement |
| Style | register or form of address not the guide's, awkward or unidiomatic, voice lost | "tu" in a text set to "vous" |
| Locale conventions | number, date, time, currency, unit, address, phone format; quotes and spacing | 1,234.50 € in a fr-FR text |
| Audience appropriateness | content unfit for the market or the reader: culture, reference, offensive or regulated wording | a holiday the market does not have |
| Design and markup | broken tag, link or placeholder; truncation; layout overflow; wrong formatting | `{count}` deleted |

## Severity

| Severity | Meaning | Default weight |
|---|---|---|
| Neutral | a preference or a repeated error already counted; recorded, not penalised | 0 |
| Minor | noticeable, the meaning and use are intact | 1 |
| Major | the meaning changes or the reader is confused or put off; the text cannot ship as is | 5 |
| Critical | could cause harm, legal exposure, a safety risk, a financial loss, or makes the product unusable | 25 |

The weights 1, 5 and 25 are the usual default of the MQM scoring model; the setup may change them, and the review
states the ones used.

## Steps

1. **Sample or full.** Review the full text up to about 2000 words; beyond, agree on a sample with the lead (whole
   sections chosen to cover each content type), and say the score holds for the sample only.
2. **Read the target alone** first, as its reader would: note what stops the reading.
3. **Compare** segment by segment with the source: meaning, numbers, completeness, terms, markup.
4. **Log each error**: one line, one error; the most severe category when one error fits two; a repeated identical
   error is counted once and the repeats noted as neutral.
5. **Score.** Penalty total = sum of the weights. Normalised score = penalty total / words reviewed x 1000.
6. **Verdict**: pass when the normalised score is at or below the threshold and there is no critical error; any
   critical error fails the text whatever the score. With no threshold in the setup, give the score and the counts
   and ask the lead to set one.
7. **Feedback**: the three patterns behind most errors and the rule of the termbase or style guide that prevents
   them; propose termbase or guide changes when the error came from a gap there.

## Template

```markdown
# Review: <document> <locale>  (YYYY-MM-DD)
Translator or supplier: <as given>. Words reviewed: N of N (full / sample: sections ...).
Weights: minor 1, major 5, critical 25. Threshold: <n> per 1000 words.
**Score: <n> per 1000 words. Verdict: pass / fail.** Critical: n, major: n, minor: n.
## Fix first (critical and major)
## Error log
| # | Location | Source | Target | Category | Severity | Correction | Note |
## By category
| Category | Minor | Major | Critical | Points |
## Patterns and feedback
## Termbase or style guide changes proposed
```

## Quality checks

- Every error has a location and a proposed correction, and the counts match the log.
- A preference is never logged as an error: it is neutral, or it goes to the style guide.
- Two reviews of the same text would reach the same verdict: when a call is close, the note says why.

## Limits

- The agent reviews the language and conventions; it does not confirm that a medical, legal or technical statement is
  true in that field. Such passages are flagged for a specialist reader.
- A score is about this text, not about a person or a supplier as a whole; the review avoids judgments of people.
- When the agent itself translated the text, it says so: that check is a self-check, not an independent review.

## Where it goes

`reviews/YYYY-MM-DD-<document>-<locale>.md` in the workspace, then the `translation-review` document with
`knowledge_write` (score, verdict, critical and major errors, patterns). A corrected version, when asked, is a new file
next to the reviewed one, never an edit of the file in `inbox/`.
