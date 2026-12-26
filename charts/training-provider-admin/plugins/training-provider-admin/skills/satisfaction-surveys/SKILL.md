---
name: satisfaction-surveys
description: Builds the end-of-session survey and the later survey (learners, and the client or employer when one paid), and analyses the answers with counts, response rates, open answers coded by theme, and an improvement log that closes the loop. Use for "satisfaction survey", "evaluation form", "hot and cold evaluation", "feedback analysis", "questionnaire a chaud / a froid", "learner feedback". Not for the evaluation of an internal staff training (role learning).
---

# Satisfaction surveys, end of session and later, and their analysis

Two moments, two questions. At the end of the session: was it relevant, clear and well run, and will it be used? Two
to three months later: was it used, what changed, what blocked? The analysis turns answers into decisions, and the
decisions are written down so that the next survey can show whether they worked.

## When

Task `satisfaction`: a new form, the analysis after a session, or the analysis of a period before the yearly review
or an audit.

## Ask for

1. The course and its objectives, the session or the period.
2. The forms used so far, if any, and the questions the framework's text or a funder requires.
3. The answers exported (one row per answer), the number of learners present, and the trainer's feedback.

## Building the forms

- **End of session** (level 1 of Kirkpatrick, reaction): eight questions at most. Relevance to the learner's work,
  clarity, pace, the trainer's answers to questions, materials, organisation, the learner's own view of each objective
  reached (yes, partly, no), intent to use, and two open questions (what was most useful, what to change).
- **Later**, at 60 to 90 days (towards level 3, behaviour): what was used, how often, what changed in the work, what
  blocked (time, tools, the manager, the content), what is missing now. For a company client, a short form to the
  person who ordered it: what changed for the team, would they order again, what to change.
- **Writing rules**: one idea per question; a balanced scale (four or five points) with labelled points and a "not
  applicable"; neutral wording; the same scale across courses so results compare; anonymous by default, said so on
  the form.
- A recommend score (0 to 10) may be added, never as the only measure, and never reported on fewer than 30 answers
  as a single number.

## Steps of the analysis

1. **Response rate**: answers / learners present, per session. Below 50 %, say the results may not represent the
   group.
2. **Counts first**: for each closed question, the count per point of the scale. Percentages only when there are at
   least 20 answers, and always with the count.
3. **Objectives**: the share of learners who say each objective was reached, set beside the assessment results of
   the session (skill `attendance-certificates`). A gap between the two is a finding.
4. **Open answers**: code each into themes (content, pace, trainer, materials, organisation, room or tool, use at
   work), count per theme, quote at most two short anonymised answers per theme.
5. **Triangulate** with the trainer's feedback and the complaints log: the same point from several sources is a
   priority.
6. **Actions**: at most three per course and period, each with an owner, a date, and the measure that will show it
   worked. Write them in `quality/improvements.md`.
7. **Close the loop**: the next analysis starts with the state of the previous actions.

## Template

```markdown
# Satisfaction, <course or scope>, <period>. Answers: <n>/<present> (<rate>)

| Question | 1 | 2 | 3 | 4 | N/A | Reading |
|---|---|---|---|---|---|---|
Objectives felt reached vs assessed: ...
Themes in open answers: | Theme | Count | Example |
Previous actions and their effect: ...
Actions: | Action | Owner | Date | Measure |
```

## Quality checks

- Every figure carries its number of answers; no average on a handful of answers.
- No answer can be traced to a learner in what leaves the workspace.
- A complaint found in an answer goes to the improvement log and to the lead, not only into a theme count.

## Limits

- Julia drafts the forms and reads the answers; the owner sends the surveys.
- Satisfaction is not learning: a good score does not prove an objective was reached.
