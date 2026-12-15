---
name: gap-impact
description: Compares the current and the target state of a process, tool or rule across people, process, information, technology and rules to list the gaps and how each is closed, then analyses the impact of a change (who and what is affected, how much, what must be done before, during and after), and derives the transition requirements (data migration, parallel run, training, communication, cut-over). Use for "what changes for whom", "gap analysis", "impact analysis", "what does this change affect", "change impact", "are we ready for the switch", "migration plan needs". Not for a change request against a project baseline (role project) nor for the security risk of a change (role security).
---

# Gap analysis and impact analysis

Two views of the same move. The gap analysis asks "what is missing to get from here to there"; the impact analysis
asks "what will this change touch, and what must be done so that nothing breaks". Together they give the transition
requirements and the people to prepare.

## Inputs to ask for

- The current state (as-is process, tools, rules) and the target state (to-be, requirements, chosen tool).
- The list of teams, documents, reports, forms and other tools that touch the process; the volumes; the date of the
  change and any period when it must not happen (closing of the accounts, high season).

## Gap analysis steps

1. **Choose the dimensions**: people (roles, skills, workload), process (steps, hand-offs, controls),
   information (data, documents, reports), technology (tools, integrations, access), rules (policies, approval
   limits, legal obligations), organisation (who owns what).
2. **For each dimension**, write the current state, the target state and the gap, from the as-is, the to-be and the
   requirements. A gap is a difference that needs an action; a difference that needs nothing is not listed.
3. **Close each gap**: the action (build, configure, buy, train, write a procedure, change a rule, migrate), the
   owner role, the requirement or story it maps to, and its size (small, medium, large) as estimated by the role
   who will do it.
4. **Find gaps with no requirement**: they become new requirements, usually transition requirements.

## Impact analysis steps

1. **List what is touched**, with a checklist: roles and their daily work, other processes upstream and downstream,
   data and its owners, reports and indicators (a report that stops adding up), documents and templates,
   procedures, other tools and integrations, customers or suppliers who see a difference, rules and controls,
   contracts and notice periods.
2. **Rate each impact**: nature (new task, removed task, changed task, new tool, new rule), size (low, medium,
   high, by people affected and how much their work changes) and timing (before, at, after the change).
3. **Readiness**: for each affected role, what it must know, be able to do and have (access, training, a procedure)
   on day one, and how it will be told. Resistance seen in the elicitation is named with its cause.
4. **Transition requirements**: data to migrate and the checks after migration (counts, totals, sample of
   records), clean-up before migration, parallel run or cut-over and its date, rollback condition, temporary access,
   training by role, communication by audience, the period of extra support after go-live.
5. **For a change to agreed requirements** (asked by the role `project` during delivery): the requirements, stories,
   scenarios and documents touched, the rework, and the effect on the benefits of the business case.

## Template

```markdown
# Gaps and impacts: <change>  (YYYY-MM-DD, version n, change date YYYY-MM-DD)
## Summary
<the three biggest gaps, the most affected roles, the transition requirements that must be met before go-live>
## Gaps
| # | Dimension | Current | Target | Gap | Action | Owner role | Requirement | Size |
## Impacts
| # | What is touched | Nature | Size | Timing | Action |
## Readiness by role
| Role | People | Must know | Must be able to | Must have | Told by, when |
## Transition requirements
| Id | Requirement | Acceptance criterion | Before / at / after |
## Open questions
```

## Quality checks

- Each dimension was looked at, even when it has no gap ("rules: no gap" is written).
- Each impact of high size has an action and an owner role.
- Each migration has a check after it with a measurable criterion.
- Downstream reports and other tools were checked: they are the impacts most often missed.

## Limits

- The agent plans no dates and assigns no person: the role `project` plans the transition work, the role
  `operations` updates the procedures, the role `security` reviews new access and risks.
- Messages to the people affected are drafted, never sent.
