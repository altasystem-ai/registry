---
name: sop-writing
description: Writes a standard operating procedure for a recurring task (purpose, trigger, owner, numbered steps of one action each, checks, what to do when it fails, time, review date) and has it tested by someone who has never done it. Use for "write the procedure", "document how we do", "checklist for", "onboarding steps", "SOP". Not for mapping or redesigning a whole process (skill process-improvement) nor for a one-off project (skill project-plan).
---

# A standard operating procedure

## When to use

A task is done more than once a month, by more than one person, or by one person the company cannot afford to lose.
If it is done once a year, a short checklist is enough; if it is still changing every week, map the process first.

## Ask for

1. The task and its result ("an invoice sent", "a new client account ready").
2. Who does it today, how often, how long it takes.
3. One real run: notes, a list of clicks, a transcript of the person explaining it. Never write from memory alone.
4. The tools it touches, by role ("the accounting tool"), and where things go wrong.

## Steps

1. Write the purpose and the trigger first: if you cannot say what starts the task and what "done" looks like, stop
   and ask.
2. Cut the run into steps of **one action each**, starting with a verb ("Open", "Check", "Send"). More than 15 steps:
   split into two procedures or into sections.
3. After any step where a mistake is costly, add a **check**: what the person must see before going on.
4. For each known failure, write the "if ... then ..." and who to call. When the task carries a risk for people (a
   machine, a product, a load, driving), ask the role `safety`, when the space has it, for the safety steps.
5. Time it: the duration of the real run, not the ideal one.
6. Set a review date: 6 months, or 3 months for a task that changes often.
7. **Test**: the lead gives it to someone who has never done the task. Every question they ask is a missing line.
   Status stays `draft` until that test passes.

## Template

```markdown
# <Verb + object>, procedure

- Status: draft | tested | retired       - Version: 1.0
- Owner: <role>                           - Review date: YYYY-MM-DD
- Trigger: <what starts it>               - Frequency: <per day / week / event>
- Time it takes: <minutes>                - Tools: <by role>

## Purpose
One or two lines: why the task exists, what goes wrong without it.

## Before you start
- What must be ready (access, documents, information).

## Steps
1. <One action.>
2. <One action.>
   - Check: <what must be seen before step 3>.

## When it fails
| Symptom | Do this | Ask |
|---|---|---|

## Done when
- <The observable result.>

## Changes
| Date | Version | What changed | Why |
```

## Rules

- A step a newcomer cannot do without asking is two steps or a missing step.
- No sign-in detail in a procedure: write "the access, from <role>".
- One owner per procedure, a role rather than a name when the role exists.
- A screenshot is described in words; the file names the place, not a private link.

## Mistakes to avoid

- Writing the ideal process instead of the real one.
- "As usual", "if needed", "check everything": vague words that the tester cannot follow.
- No review date: in a year the procedure describes a tool that is gone.

## Where it goes

A procedure captured by the role `knowledge` from a recording arrives as a draft: it is tested and owned here like
any other. When the space has the role `quality`, a tested procedure is entered in its document register.

`procedures/<slug>.md` in the workspace. Once tested, `knowledge_write` with kind `procedure`, the procedure as body.
