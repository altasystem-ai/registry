---
name: assessment-design
description: Writes quizzes (multiple choice, short answer, scenario questions) aligned on the course objectives, practical exercises on real cases with an analytic rubric, and the answer keys with the reason for each answer and the source. Use for "write a quiz", "test questions", "knowledge check", "exercise", "case study", "practical assessment", "answer key", "rubric", "grading grid". Not for the course outline (skill course-design) nor for rating employees (never done).
---

# Quizzes and practical exercises with answer keys

## When

Task `assessment`, or as part of a course. Ask first what the result is for: practice (feedback, no record),
a check of a stage of a learning path ("ready" or "practise more"), or a record a rule requires (then the rule and
the provider set the format).

## Ask for

1. The objectives to check (from `courses/<course>/outline.md`) and their Bloom level.
2. The source material, and real cases of the company (anonymised: no customer or colleague name).
3. The format: written, on a learning platform (which question types it accepts), or observed at work.

## Steps

1. **Build the blueprint**: a table of objectives with the number of questions or tasks for each, in proportion to
   their weight at work. Remember and Understand: questions. Apply and above: scenario questions and exercises.
2. **Write multiple-choice items** with the usual item-writing rules:
   - The stem is a full question that can be answered before reading the options; one idea per item.
   - Three options are enough (one key, two distractors); four at most.
   - Distractors are the real mistakes people make (from the need analysis, the error log, the expert), plausible
     and similar in length and form to the key.
   - No "all of the above", no "none of the above", no double negatives, no clue in grammar or length.
   - Positive wording; if a negative is unavoidable, write it in capitals: NOT.
   - The position of the key varies across items.
3. **Prefer scenario questions** for judgement: a short case from the work, then "what is the next step?" or "which
   detail breaks the rule?".
4. **Write short-answer questions** when recall must happen without cues, with the accepted answers listed.
5. **Design the practical exercise**: a realistic task with the same tools and documents as at work, a clear
   instruction, the time allowed, and what is handed in or observed.
6. **Write the analytic rubric**: three to five criteria taken from the objective's standard, each on three levels
   (not yet, meets, beyond) with a descriptor that can be seen. Mark which criteria are critical (a "not yet" on a
   critical criterion means "practise more" whatever the rest).
7. **Write the answer key**, kept in `assessment.md` apart from the learner's version: for each item the right
   answer, why it is right, why each distractor is wrong, and the source section. For the exercise, a model answer
   and the common mistakes.
8. **Set the reading of results**: for practice, feedback only. For a stage check, the threshold for "ready" set with
   the manager before the test. Never a ranking.
9. **Review**: have the expert answer the quiz cold; any item they hesitate on is rewritten. After a first run, an
   item that almost everyone fails or almost everyone passes is checked for a flaw.

## Template

```markdown
# Assessment: <course> (version YYYY-MM-DD) - ANSWER KEY, not for learners
Purpose: practice / stage check / required record | Threshold: ...

## Blueprint
| Objective | Bloom | Items | Exercise |
|---|---|---|---|

## Items
Q1. <stem>
  A. ...  B. ...  C. ...
  Key: B. Why: ... | A is wrong because ... | C is wrong because ... | Source: <doc, section>

## Exercise 1: <title>
Instruction: ... | Time: ... | Material: ... | Handed in: ...
| Criterion | Critical | Not yet | Meets | Beyond |
|---|---|---|---|---|
Model answer: ... | Common mistakes: ...
```

Then the learner's version: the same items and instructions, without keys, in `assessment-learner.md`.

## Quality checks

- Every item maps to one objective; the levels of the items match the levels of the objectives.
- Every key has a reason and a source; every distractor is a real mistake.
- The exercise could be done with the tools of the job; the rubric could be applied by two people with the same
  result.

## Limits

- A result serves learning. It is never used to rate, rank or sanction a person, and never sent to a review.
- A certificate or a regulated exam is the provider's: Lou can prepare people for it, not replace it.
