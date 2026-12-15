---
name: research-brief
description: Frames a research question from the decision it serves (what is known, what would change the decision, the cheapest way to know), writes the research brief, then the research report with the answer first, evidence, confidence, unknowns and next step. Use for "can you look into", "should we enter", "is there a market for", "what do we know about", "write up the research", "research report". Not for a single competitor profile (skill competitor-map) or a sizing alone (skill market-sizing).
---

# From research question to report

## When to use

Every task `question`, and the first step of any study longer than an hour. A question with no decision behind it is
sent back to the lead with one line: "Which decision will this answer change, and by when?"

## Inputs to ask for

- The decision, who takes it, and the deadline.
- What the owner already believes, and how sure they are.
- The sources at hand (`inbox/`, the space's knowledge) and the budget for new ones (time, money, customer calls).

## Steps

1. **Decision first.** Write the decision as a choice between options: "Launch in Belgium in Q2, or not."
2. **Known and unknown.** List what is already known (with source ids from `sources.md`) and the assumptions the
   decision rests on.
3. **What would change the decision.** For each assumption, the threshold that flips it: "If fewer than 2,000
   target firms, we do not launch." Research only the assumptions that have a threshold.
4. **Cheapest way to know.** For each, rank: existing sources, then 5 to 10 customer conversations (Mom Test
   questions: past behaviour, not opinions about the future), then public statistics, then a paid report, then a
   survey (100 answers or more per segment to read percentages).
5. **Write the brief** and send it to the lead before doing more than one hour of work.
6. **Research**, logging every source (skill `source-log`).
7. **Write the report** with the template below. Stop when another fact would not move the answer.

## The brief

```markdown
# Brief: <question>  (YYYY-MM-DD)
- Decision: <option A or B>, taken by <who>, by <date>
- Known: <fact> [S03, 2025-11]
- Assumptions that decide: <assumption> -> flips if <threshold>
- How we will know: <method>, cost <time or money>, by <date>
- Facts to fetch: <fact>, by <who>, from <kind of source>
- Out of scope: ...
```

## The report

```markdown
# <Question>: <answer in one sentence>  (YYYY-MM-DD)
**Answer.** <the recommendation and the option it supports>
**Confidence.** high | medium | low, because <the weakest link>
## Evidence
- Fact: <claim> [S05, 2026-09]
- Estimate: <claim>, range <low to high>, from <method> [S02, S07]
- Opinion: <claim>, <whose>
## What is not known
- <gap>: would change the answer if <...>; cheapest way to close it: <...>
## Next step
<one action, who, by when>
## Sources
S02, S05, S07 (see sources.md)
```

## Rules

- Confidence high: two independent primary sources agree. Medium: one primary or several consistent secondary.
  Low: inference or a single secondary source.
- The answer fits in two sentences. A 20-page report is a failure of synthesis.
- Write the report in `briefs/YYYY-MM-DD-<topic>-report.md` and as the knowledge document `research-report`.

## Mistakes to avoid

- Researching the topic instead of the decision.
- Asking customers "would you buy this?": ask what they did last time.
- Hiding a low confidence under many pages.
