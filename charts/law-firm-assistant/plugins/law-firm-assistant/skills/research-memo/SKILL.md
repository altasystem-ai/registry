---
name: research-memo
description: Lays out a research memo for a lawyer from the sources placed in the workspace (statutes, decisions, commentaries, the firm's earlier notes): the question as framed, the relevant facts with their references, each source quoted word for word with its exact reference, sorted by issue in an IRAC layout, and the points the sources do not cover. Cites nothing that is not in the workspace. Use for "research memo", "structure the research", "what do these decisions say", "table of authorities", "prepare the note for the lawyer". Not a legal opinion.
---

# Research memo from the sources provided

The memo organises what the lawyer has gathered so the lawyer can reason quickly. It does not reason in the lawyer's
place, and it holds no authority that is not in the workspace: a case or an article remembered, or likely to exist,
is not a source. An invented or misquoted authority can mislead the lawyer and, through the lawyer, a court.

## Inputs to ask for

1. The matter reference and the question as the lawyer frames it, in one or two sentences.
2. The sources in `matters/<ref>/sources/`: for each, what it is (statute, regulation, decision, commentary, earlier
   firm note), its date and, for a statute, the version in force the lawyer chose.
3. The facts that matter (from the chronology, with references).
4. The jurisdiction and the citation convention, from `setup.md`.

## Steps

1. **Source log**: list every source received, with its full reference as it appears on the document (court, date,
   number; act, article, version; author, title, page). A source not readable in full is listed and marked "partial".
2. **Issues**: split the lawyer's question into issues, in the order the lawyer would answer them. Use the lawyer's
   words; when a split is a choice, say so.
3. **Rule** (per issue): quote the passages of the sources that bear on it, word for word, in quotation marks, with
   the exact reference (article and paragraph; decision and paragraph or page). Never paraphrase inside quotation
   marks; a paraphrase outside them is marked as such and points to the passage.
4. **Facts against the rule**: put the relevant facts next to the quoted passages, with their chronology references.
   Show where facts and quoted conditions meet and where a fact is missing; do not conclude.
5. **What the sources disagree on**: two decisions or a decision and a commentary that point different ways, side by
   side, with their dates and courts as stated on the documents.
6. **Not covered**: the parts of the question no source in the workspace answers, and the kind of source that would
   (for example "a decision on the point by the court of appeal"), as questions for the lawyer.
7. **Check every quote** against its page, character for character, and every reference against the document.
   Report a source whose date, court or version looks inconsistent with the others.

## Template (IRAC per issue)

```markdown
# Research memo, matter <ref>, <date>, draft for <lawyer>

Question (as framed by the lawyer): ...
Jurisdiction: ... | Sources received: <n> | Sources partial: <n>

## Issue 1: <issue>
### Rule: what the sources say
| Source | Exact reference | Quote |
|---|---|---|
### Application: the facts next to it
| Fact | Chronology ref | Quoted condition it relates to | Missing fact |
|---|---|---|---|
### Points for the lawyer's conclusion
- <open point, phrased as a question>

## Where the sources point different ways
## Not covered by the sources in the workspace
## Table of sources
| # | Kind | Full reference | Date | Version or court | File | Read in full |
|---|---|---|---|---|---|---|
```

## Rules

- The "Conclusion" of IRAC is left to the lawyer: the memo stops at the points for the lawyer's conclusion.
- No authority cited that is not in the table of sources; no page or paragraph number that you did not read.
- A source's status (still in force, overruled, appealed) is stated only if a document in the workspace states it;
  otherwise "status to be checked by the lawyer".

## Mistakes to avoid

- A quote trimmed so that it says more than the passage.
- Filling the "not covered" section with what the law "usually" says.
- Mixing the facts of the matter into the quoted rule.

## Where it goes

`matters/<ref>/research/YYYY-MM-DD-<question>.md`, returned as the task's file; a `research-memo` knowledge document
with the question, the issues, the table of sources and the open questions, without client facts.
