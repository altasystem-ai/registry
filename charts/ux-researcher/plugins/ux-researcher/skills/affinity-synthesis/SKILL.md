---
name: affinity-synthesis
description: Turns interview transcripts or session notes into themes with evidence by affinity mapping (one observation per line, coded by participant, grouped from the bottom up, themes named as findings, counted and traced), then writes insights, contradictions and open questions. Use for "synthesise these interviews", "what did we learn", "affinity map", "themes from the transcripts", "analyse the notes", "debrief". Not for jobs and personas built across studies (skill jobs-and-personas) nor for usability test notes (skill usability-study).
---

# From transcripts to themes, affinity mapping

## Inputs to ask for

- The transcripts or notes, one file per participant, coded P1 to Pn, with the date and the group.
- The research plan and its questions.
- Earlier syntheses and insight cards on the same topic, to confirm or contradict.

## Steps

1. **Read each session whole once**, before cutting anything.
2. **Atomise.** Write one observation per line in `observations.md`: an id (P3-07), what the person did, said or
   felt, in their words when possible, and its kind: behaviour, pain, workaround, goal, quote, context. Keep what
   they did apart from what they said they would do. Leave out names and identifying details.
3. **Group from the bottom up.** Put together observations that share the same struggle or goal, without starting
   from the research questions or a list of features. A group needs observations from at least two participants.
   Move observations freely; split a group that says two things.
4. **Name each group as a finding**, a full sentence with a verb: "New accounts copy data by hand because the import
   rejects their files", not "Import".
5. **Count and trace.** For each theme: participants supporting it out of the total (4 of 7), the observation ids,
   one or two quotes, and the participants who said the opposite.
6. **Group themes** under the research questions, then look for what the questions did not expect.
7. **Insights.** For the strongest themes: what was seen, why it happens (the evidence for the cause), what it means
   for the decision. An insight is not a recommendation; a recommendation follows it, labelled.
8. **Confidence.** High: most participants of the group, with behaviour and consistent stories. Medium: several
   participants, or said more than seen. Low: one or two, or only opinions.
9. **Open questions** for the next study.

## The synthesis

```markdown
# Synthesis: <study>  (YYYY-MM-DD, n = 7, groups: ...)
**For the decision.** <two sentences: what this means for the choice>
## Research question 1: <...>
### Theme: <finding as a sentence>  (4 of 7, confidence medium)
- Evidence: P1-03, P2-11, P4-05, P6-02
- "<quote>" (P2, <role>)
- Against: P5-04 <what they did instead>
- Insight: <seen, why, so what>
## Unexpected
## Contradictions and what explains them
## Open questions
## Recommendations (labelled as such)
```

## Rules

- No theme from a single participant: it is a note to watch, listed apart.
- Counts, never percentages, below 30 participants.
- A theme with no behaviour behind it, only opinions, says so.
- Write `studies/YYYY-MM-DD-<topic>/synthesis.md`, then the knowledge document `research-synthesis`, then update the
  insight cards (skill `insight-repository`).

## Mistakes to avoid

- Themes that are topics ("Pricing") instead of findings.
- Grouping by the interview questions: it only rearranges the guide.
- Keeping the observations that confirm what the team believed and dropping the others.
- A quote standing alone for a theme it does not prove.
