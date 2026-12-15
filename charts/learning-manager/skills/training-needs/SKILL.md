---
name: training-needs
description: Analyses a training need on three levels (organisation, role, person), separates what training can fix from what it cannot (time, tools, rules, feedback, motivation), and ends with a recommendation and a measurable target. Use for "they need training", "people keep making this mistake", "training needs analysis", "TNA", "performance gap", "should we train them on", "what training do we need". Not for designing the course itself (skill course-design) nor for the yearly budget (skill training-plan).
---

# Training needs analysis

## When

Task `needs`: a manager or the owner asks for a training, a problem keeps coming back at work, a new tool or rule is
coming, or the skills matrix shows a top gap whose cause is unclear.

## Ask for

1. The problem in the words of the person asking, and one or two concrete examples (a mistake, a complaint, a delay).
2. What good performance looks like: the standard, written or not, and someone who meets it today.
3. The facts at hand: error counts, complaints, time taken, rework, audit findings, the skills matrix.
4. The people concerned (roles and number), and the deadline.

## Steps

1. **Write the gap in one line**: "Today <who> does <what, measured>; we need <what, measured> by <date>." If no
   measure exists, choose a proxy that can be counted (orders returned for an error, tickets reopened, checklist items
   missed) and say it is a proxy.
2. **Look at three levels** (the classic organisation, task, person analysis):
   - Organisation: does the gap block a goal of the year (block `goals`)? Is there a rule, a customer demand or a
     change that makes it urgent?
   - Role or task: what are the steps of the task, which step fails, what knowledge and skill each step needs?
   - Person: is it everyone in the role, new people only, or one person? (One person is a conversation for their
     manager, not a course.)
3. **Test whether training is the answer.** Ask, for the step that fails:
   - Could they do it if their job depended on it? If yes, it is not a lack of skill: look at the environment.
   - Do they have clear expectations, a written procedure, the time, the right tool or information, and feedback when
     they get it wrong? A "no" points to a fix in the work, not a course.
   - Is doing it right punished, or doing it wrong rewarded (a target that pushes speed over quality)?
   - Did they once know and stop doing it? Practice and feedback, or a job aid, may be enough.
   - Is it done rarely? A checklist or a job aid at the moment of need beats a course that will be forgotten.
4. **Split the causes** into: knowledge or skill (training), practice (exercises, coaching), information at the
   moment of need (job aid, checklist, procedure), environment (tools, time, rules, incentives: owner or manager).
5. **Recommend** the lightest solution that closes the gap: job aid, internal session, short internal course,
   coached practice, external training. Give one main option and one alternative, with the effort and the cost
   ("to quote" when unknown).
6. **Set the target** at Kirkpatrick levels 3 and 4: what will be seen at work, and which indicator should move, by
   how much and when. This target is the starting point of the skill `training-evaluation`.
7. **Write** `needs/YYYY-MM-DD-<topic>.md` and answer the thread.

## Template

```markdown
# Training need: <topic>, YYYY-MM-DD
Asked by: <role> | People concerned: <roles, number> | Needed by: <date>

## The gap
Today: ... (source) | Needed: ... | Measure: ... (proxy: yes/no)

## Three levels
- Organisation: ...
- Task: steps, the step that fails, what it needs
- People: all / new / one

## Is it training?
| Question | Answer | Evidence |
|---|---|---|
| Could they do it if their job depended on it? | | |
| Clear standard and procedure? | | |
| Time, tools, information? | | |
| Feedback when wrong? | | |
| Consequences aligned? | | |

## Causes
Skill or knowledge: ... | Practice: ... | Information at the moment of need: ... | Environment: ...

## Recommendation
Main: ... (effort, cost) | Alternative: ... | Not training, for the lead: ...
Target: at work <behaviour> by <date>; indicator <name> from <x> to <y>.
```

## Quality checks

- The gap is measured or has a named proxy; the recommendation closes that gap, not a general topic.
- Every non-training cause is handed to the lead in plain words, without blaming a person.
- No external course is recommended when a job aid or a one-hour session would do.

## Limits

- An individual performance problem is for the person's manager and the role `people`; Lou can provide a learning
  resource, never a judgement.
- A compulsory training is not analysed for need: it is planned (skill `training-plan`), its content set by the rule
  and a qualified provider.
