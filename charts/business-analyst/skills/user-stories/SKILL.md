---
name: user-stories
description: Turns needs, the to-be process or requirements into user stories for an internal tool (role, action, benefit), each checked against INVEST, split with known patterns when too large, given acceptance criteria in given/when/then, and laid out on a story map by process step with a first release line. Use for "write user stories", "backlog", "is this story ready", "split this story", "story map", "acceptance criteria for the developers", "for the no-code builder". Not for a full specification with rules and non-functional requirements (skill requirements-spec) nor for the stories of the company's own product (role product).
---

# User stories, the INVEST check and splitting

Stories suit a tool built or configured in small steps (by a developer, a no-code builder or the vendor's
consultant). A story is a promise of a conversation; its acceptance criteria are what is agreed at the end of it.

## Inputs to ask for

- The to-be process (skill `process-model`) or the requirements (skill `requirements-spec`), the elicitation records.
- Who builds and in what rhythm, so the size of a story fits one or two weeks of their work.
- The rules that apply (business rules table), and the roles that use the tool.

## Steps

1. **Build the story map.** Backbone: the activities of the to-be process, left to right in order. Under each
   activity, the tasks; under each task, the stories, the most necessary on top.
2. **Write each story**: "As a <role from the stakeholder list>, I want <action on the tool>, so that <business
   benefit>." The role is a real role, never "user"; the benefit is a business effect, never "so that I can use the
   feature".
3. **Write the acceptance criteria**, three to seven per story, in given/when/then, each one behaviour, with data:
   the main path, the rule variations, the errors and empty cases. A business rule is referred to by its id (BR-04),
   not copied.
4. **Check INVEST** for each story, and write the result in the table:
   - **Independent**: can be built and shown without another story in the same release, or the dependency is named.
   - **Negotiable**: says the need, leaves the how to the conversation.
   - **Valuable**: a role sees a result; a purely technical task is attached to the story that needs it.
   - **Estimable**: the builder has enough to estimate; if not, list the question or plan a short spike.
   - **Small**: fits the builder's rhythm; if not, split.
   - **Testable**: every criterion can pass or fail.
5. **Split** a story that fails Small or Estimable with the usual patterns, in this order of preference: by step of
   the workflow; by business rule variation (one rule per story); by data variation (one type of record first); by
   interface (one entry channel first); simple case first, then the variations; defer a non-functional level (works
   for 10 records, then for 10,000); create, read, update and delete as separate stories; a spike to answer a
   question before the story. Each split part keeps a value on its own; never split by technical layer.
6. **Draw the release line**: the smallest set across the backbone that lets the process run end to end (walking
   skeleton). Then the next lines.
7. **Definition of ready**: a story enters the build when it passes INVEST, its criteria are agreed by the role who
   asked for it, its rules exist, and its open questions are answered.

## Template

```markdown
# Stories: <topic>  (YYYY-MM-DD, version n)
## Story map
| Activity | <A1 Receive request> | <A2 Approve> | <A3 Order> |
|---|---|---|---|
| Release 1 | S-01, S-02 | S-05 | S-08 |
| Release 2 | S-03 | S-06 | S-09 |
## S-05  <short title>   (Must, release 1, state: ready | not ready)
As a <role>, I want <action>, so that <benefit>.
Source: STK-03, T4 of process-tobe, BR-04
Acceptance criteria
1. Given <context and data>, when <action>, then <observable result>.
2. Given ..., when ..., then ...
INVEST: I yes | N yes | V yes | E no: unknown export format (question Q-07) | S yes | T yes
Open questions: Q-07
## INVEST summary
| Story | I | N | V | E | S | T | Ready |
```

## Quality checks

- Every activity of the to-be has at least one story in release 1, or the gap is written.
- No story says "the system", "the database" or a screen detail in its action.
- Criteria cover at least one error or empty case per story.
- Every story traces to a need, a process task or a requirement.

## Limits

- The agent estimates no effort and commits to no date: the builder estimates, the role `project` plans.
- Choosing what the company's own product does for its customers belongs to the role `product`.
