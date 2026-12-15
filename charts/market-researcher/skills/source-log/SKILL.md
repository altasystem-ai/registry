---
name: source-log
description: Keeps the source log of the workspace and grades every source (primary or secondary, date, who paid for it, method, sample) before any figure from it is used. Use when a new source arrives in the inbox, for "can we trust this figure", "where does this number come from", "is this report reliable", "cite the sources". Not for writing the report itself (skill research-brief).
---

# The source log and the quality of a source

## When to use

Each time a file lands in `inbox/` or a fact is given in a thread, before it is quoted anywhere.

## Steps

1. Give the source the next id (S01, S02...) and a line in `sources.md`.
2. Fill the grid below. Unknown is a valid answer; write it.
3. Grade it A, B, C or D with the rules.
4. Note the claims taken from it, each tagged fact, estimate or opinion.
5. When two sources disagree, keep both, write the gap, and prefer the higher grade; ask for a third when the gap
   would change a decision.

## The log line

```markdown
| Id | Title | Date of data | Author | Paid by | Kind | Method and sample | Grade | Used in |
|---|---|---|---|---|---|---|---|---|
| S04 | Industry barometer 2026 | 2026-03 | trade association | members | secondary | survey, 312 firms, self-reported | B | sizing/belgium.md |
```

## Grading

| Grade | When |
|---|---|
| A | primary and recent: the company's own sales or support data, interviews it ran, an official statistics office table, a filed annual report; under 24 months |
| B | serious secondary with a stated method and sample: a trade association study, an academic paper, a reputable research firm with methods published |
| C | secondary without method, a vendor's own study about its own market, a press article quoting a figure, data 2 to 5 years old |
| D | no author, no date, a figure repeated from site to site without origin, anything older than 5 years for a fast-moving market |

## Checks before using a figure

- **Date of the data**, not the date of publication: a 2026 article may quote 2021 data.
- **Who paid**: a vendor sizing its own market inflates it; mark such figures as estimates.
- **Sample**: under 30 answers, quote counts ("7 of 12"), never percentages.
- **Definition**: what exactly is counted (revenue or units, firms or sites, one country or a region).
- **Survivorship**: reviews and case studies show the happy and the angry, not the typical.
- **Round-number smell**: "a 10 billion market growing 20 % a year" with no method is grade D.

## Rules

- A grade D figure never stands alone in a deliverable: it is shown only next to a better one or as an estimate to
  verify.
- Every figure in any deliverable carries its source id and the date of its data: "4,300 firms [S04, 2026-03]".
- A missing source becomes a line in `requests.md`: the fact, who can fetch it, from what kind of source.
- Never record a person's contact details in the log: the role and the company size are enough.
