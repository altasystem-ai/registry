---
name: hiring-debrief
description: Runs the debrief after interviews (independent scores collected first, then discussion) and writes the decision note, hire only on evidence. Use for "debrief", "should we hire", "decision on the candidate", "compare the finalists", "write up the interviews". Not for building the questions (structured-interview) nor for the offer message (candidate-messages).
---

# Debrief and decision note

## Inputs

- The interviewers' sheets, each rated **before** any discussion (time of the rating noted). A sheet written after
  the debrief is marked as such and counts less.
- The scorecard, the work sample grid, the screening note.

## Steps

1. **Collect the independent scores** in one table: competency by interviewer. Do not share the table with the
   interviewers before each has sent theirs.
2. **Find the gaps**: any competency where two ratings differ by 2 or more, and any must-have rated 2 or below.
   These, and only these, are the agenda of the discussion.
3. **Prepare the debrief agenda** for the lead: 30 minutes, the most junior interviewer speaks first on each gap,
   each person cites the evidence (a quote or a fact), the facilitator stops opinions without evidence.
4. **Apply the bar**: recommend hire only when every must-have averages 3 or more and no must-have has a 1; one
   nice-to-have below 3 does not block. Without enough evidence on a must-have, the answer is "one more
   conversation on <competency>", not a guess.
5. **Check for bias** in the notes: remarks on looks, accent, age, family, "fit" without behaviour, similarity to the
   interviewer ("reminds me of me"). Remove them from the note and say so to the lead.
6. **Write the decision note**; the person named in `hiring-frame` decides.

## Template (`roles/<role>/candidates/<ref>/decision.md`)

```markdown
# Decision note <ref>, <role>, YYYY-MM-DD

| Competency | Must/nice | Interviewer 1 | Interviewer 2 | Work sample | Average |
|---|---|---|---|---|---|
| ... | must | 3 | 4 | 3 | 3.3 |

Gaps discussed: <competency>: <evidence for each side>, resolved as ...
Strengths, with evidence: ...
Risks, with evidence, and how the first 90 days would address them: ...
Recommendation: hire | no hire | one more conversation on <competency>
Decided by <person> on <date>: ...
```

## Rules

- Hire only on evidence written in the sheets; a strong feeling with no evidence is a reason to look again, not to
  decide.
- Never compare finalists on a combined total alone: compare must-have by must-have.
- A "no hire" names the must-haves not shown; it feeds the rejection message.
- Once the owner decides a hire, prepare the offer summary (skill `candidate-messages`) and, after acceptance, open
  a thread to the role `people` with the scorecard, the outcomes at 12 months and the risks for the first 90 days.

Update `pipeline.md` with the decision and its date.
