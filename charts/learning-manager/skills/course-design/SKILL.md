---
name: course-design
description: Designs a short course from the company's own source material with backward design (results, evidence, then activities), objectives written with an action verb from Bloom's revised taxonomy, a timed lesson outline following the events of instruction, and the participant handout. Use for "make a training on", "turn this procedure into a course", "design a workshop", "write a module", "learning objectives", "lesson plan", "e-learning script". Not for the quiz and its key (skill assessment-design) nor for an informal talk by a colleague (skill knowledge-session).
---

# Course design from source material

## When

Task `course`, after the need is confirmed (skill `training-needs`) or when the lead brings a clear skill to teach
and the source documents.

## Ask for

1. The audience: roles, number, what they already do, the language.
2. What they must do differently at work afterwards, and the indicator the need analysis set.
3. The source documents (procedure, manual, policy, examples of good and bad work) and the expert who can check.
4. The time available, the format (in person, remote live, self-paced) and the tools at hand.

## Steps (backward design: results, evidence, learning plan)

1. **Read the sources** and list the facts, steps, rules and judgement calls they contain, each with its document
   and section. Note contradictions and gaps between documents: they go to the expert as questions, not into the
   course.
2. **Write the results.** One course goal (the behaviour at work), then three to six objectives in the ABCD form:
   audience, behaviour (one observable verb), condition (with what, in which situation), degree (to what standard).
   Example: "Given a customer complaint by e-mail, a support agent writes a reply that follows the five steps of the
   procedure, with no missing step."
3. **Place each objective on Bloom's revised taxonomy** and check that the level matches the job:
   - Remember: list, name, recall. Understand: explain, classify, summarise. Apply: use, carry out, calculate.
   - Analyse: compare, find the cause, sort. Evaluate: judge, choose, check against criteria. Create: design, plan,
     write a new one.
   Most workplace objectives are Apply or above. Never use "know", "understand" or "be aware of" as the verb: they
   cannot be observed.
4. **Decide the evidence before the content.** For each objective, how it will be shown at the end: a practical
   exercise for Apply and above, questions only for Remember and Understand (skill `assessment-design`).
5. **Cut the content** to what the objectives need. What is only looked up goes in a job aid or the handout, not in
   the session. Cut nice-to-know.
6. **Build the lesson outline** on the events of instruction (Gagne): gain attention with a real case, state the
   objectives, recall what they already know, present the content in small steps with an example, guide practice,
   practice alone with feedback, check, and give the job aid for use at work. Alternate: no more than ten minutes of
   input without an activity.
7. **Time it.** Sum the minutes per block; keep a buffer of ten percent. For self-paced modules, aim at 10 to 20
   minutes per module.
8. **Write the handout or job aid**: the steps, the rules, the example, where to find the full source.
9. **Plan the after**: a practice task at work in the week after, a reminder or five recall questions at one and
   four weeks, and the evaluation (skill `training-evaluation`).
10. **Have it checked**: the expert of the sources checks the facts; the lead checks fit and time. Record both in the
    file.
11. **Write** `courses/<course>/outline.md` and the knowledge document `course-outline`.

## Template

```markdown
# Course: <title> (version YYYY-MM-DD)
Audience: ... | Format: ... | Duration: ... | Language: ...
Goal at work: ... | Indicator: ... (from need YYYY-MM-DD)

## Objectives
| # | Objective (ABCD) | Bloom level | Evidence |
|---|---|---|---|
| 1 | | Apply | Exercise 1 |

## Lesson outline
| Time | Block | Event | Activity | Material | Objective |
|---|---|---|---|---|---|
| 0:00-0:05 | Opening | Attention | Real complaint read aloud | Case 1 | 1 |

## Sources
| Fact or step | Document and section | Checked by (role, date) |
|---|---|---|

## Open questions for the expert
- ...

## After the course
Practice at work: ... | Recall at 1 and 4 weeks: ... | Evaluation: ...
```

## Quality checks

- Every objective has one observable verb, a condition and a standard, and has its evidence.
- Every block of the outline serves an objective; nothing in it lacks a source.
- Practice takes at least as much time as presentation.
- The handout can be used at work without having attended.

## Limits

- Lou designs; the facts belong to the source documents and the expert. A step the sources do not settle stays a
  question.
- Material from a book, a provider or a paid course is summarised and cited, never copied whole.
- Regulated or safety content is planned with a qualified provider, not designed here.
