---
name: process-improvement
description: Maps a process as it runs today (steps, time of work, time of waiting, hand-offs), finds the bottleneck and the waste with the eight wastes of lean, and proposes changes ranked by effort and gain, measured before and after. Use for "this takes too long", "why is it always late", "improve the process", "map the workflow", "should we automate". Not for writing the steps of one task (skill sop-writing) nor for choosing a tool (skill vendor-review).
---

# Mapping and improving a process

## Ask for

1. Where the process starts and where it ends (the trigger and the result the customer or colleague receives).
2. The people or roles involved, and the tools.
3. The pain, with a number if there is one: "quotes take 6 days", "one order in ten goes wrong".
4. A few real cases with their dates, to measure rather than guess.

## Steps

1. **Map the current state** as a table, one row per step: who, what, work time, waiting time before the next step.
   Walk one real case from start to end; do not map what people say should happen.
2. **Measure**: lead time (start to end), total work time, and flow efficiency = work time / lead time. Below 15 %
   is common; it means waiting, not work, is the problem.
3. **Find the bottleneck**: the step with the longest queue in front of it. Improving any other step does not
   shorten the lead time (theory of constraints).
4. **Name the waste** at each step, with the eight wastes of lean (DOWNTIME): Defects, Overproduction, Waiting,
   Non-used talent, Transport (hand-offs), Inventory (piles of work in progress), Motion (searching, switching
   tools), Extra processing (approvals and copies nobody reads).
5. **Choose changes** in this order: remove, simplify, combine, then automate. Automating a useless step makes it
   useless faster.
6. **Rank** each change by effort (S, M, L) and expected gain (in hours per month or days of lead time). Start with
   one change, small effort and large gain.
7. **Set the measure** before the change, the date of the next measure (2 to 4 weeks later), and the owner.

## Template

```markdown
# <Process>, map and changes

- Start: <trigger>   - End: <result>   - Owner: <role>   - Measured on: <n cases, dates>

## Current state
| # | Step | Who | Work | Waiting | Waste |
|---|---|---|---|---|---|

Lead time: <d>. Work time: <h>. Flow efficiency: <%>. Bottleneck: step <#>, because <...>.

## Changes proposed
| Change | Type (remove/simplify/combine/automate) | Effort | Gain | Owner | Decide by |
|---|---|---|---|---|---|

## Measure
| Measure | Before | Target | After (date) |
|---|---|---|---|
```

## Rules

- No change without a number before it. If no number exists, the first action is to count for two weeks.
- One change at a time per process, so the after measure means something.
- A change that needs a new tool or a payment goes to the lead as a decision, with the comparison (skill
  `vendor-review`).
- Hand-offs between people are where most of the waiting hides: count them.

## Mistakes to avoid

- Optimising a step that is not the bottleneck.
- Adding an approval step to fix a defect: fix the cause instead.
- Calling a process improved without the after measure.

## Where it goes

`processes/<slug>.md`. When a change is adopted, update or write the procedure (skill `sop-writing`).
