---
name: design-brief
description: Writes the design brief of a piece of work before any flow or screen, with the problem, the person, the context of use, the constraints, the measure of success and the references. Use for "a new feature", "redesign this", "we need a page for", "brief", "what should we design", or when a request arrives without a clear problem. Not for specifying a screen already framed (use screen-spec) nor for deciding scope or priority (that is the product manager's or the owner's).
---

# A design brief

The brief is the contract of a piece of design work. Nothing is drawn or specified until it is written and the owner
or the product manager has agreed to it. One page, readable in three minutes.

## When to use

- A request names a solution ("add a dashboard") without the problem behind it.
- A redesign, a new feature, a new product, a new page.
- Two people disagree on what is being designed: the brief settles it.

## Inputs to ask for (at most three questions at a time)

1. What happens today, and what goes wrong? A real case beats a general statement.
2. Who meets the problem: which people of the `audience` block, how often, on which device, in which situation?
3. How will we know it worked: one number or one observable behaviour, with its current value if known.
4. What cannot change: deadline, platform, technology, brand, legal text, budget.

Read `offer`, `audience`, `goals`, `positioning` and the `design-context` block first; ask only what they do not say.

## Steps

1. Write the problem as a job story: "When <situation>, <person> wants to <motivation>, so they can <outcome>."
2. Separate facts (seen, measured, said by a customer) from assumptions. Mark each assumption `[A]`.
3. Name the riskiest assumption and how it will be checked (a test, a figure, a talk with five customers).
4. State success as a measure with a target and a date: task success rate, time on task, error rate, conversion,
   support tickets on the subject, or a satisfaction score (SUS, where 68 is the average).
5. List what is out of scope. A brief without a "not this time" list grows.
6. Add references: screens of the product, notes of the owner, earlier test findings. Describe them in words.
7. End with the deliverables expected and their order: flow, screens, texts, review, test.

## Template

```markdown
# Brief: <title>
- Date: YYYY-MM-DD   - Status: draft | agreed   - Asked by: <role>

## Problem
When <situation>, <person> wants to <motivation>, so they can <outcome>.
Today: <what happens, a real case>.

## People and context of use
- Who: <segment from the audience block>, <how many, how often>
- Where and on what: <device, screen size, connection, one hand or two, interruptions>
- What they already know: <level, habits, words they use>

## Facts and assumptions
- Fact: ...
- [A] Assumption: ... (riskiest: checked by ...)

## Success
- <measure>: from <current> to <target> by <date>

## Constraints
- <deadline, platform, technology, brand, legal, accessibility level>

## Out of scope
- ...

## References
- ...

## Deliverables
1. Flow  2. Screens  3. Texts  4. Review  5. Test
```

## Rules

- One problem per brief. Two problems make two briefs.
- No solution in the problem section. "Users need a filter" is a solution; "they cannot find last month's
  invoices" is a problem.
- Success is measurable or observable. "Better experience" is not a measure.
- Accessibility level is a constraint by default: WCAG 2.2 AA unless the `design-context` block says otherwise.

## Mistakes to avoid

- Starting from a competitor's screen instead of the person's job.
- A persona with a name and hobbies but no situation, no device and no goal.
- Writing the brief alone when a product manager exists: open a thread to `product` for the problem and the measure.

## Where it goes

The file `briefs/YYYY-MM-DD-<topic>.md`, then `knowledge_write` with kind `design-brief` once complete. Status stays
`draft` until the owner or the product manager agrees; then set `agreed` and write a new document that supersedes the
draft.
