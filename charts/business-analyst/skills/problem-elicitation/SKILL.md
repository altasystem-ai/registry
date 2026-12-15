---
name: problem-elicitation
description: Writes the problem statement of a change to an internal tool or process (what happens, to whom, how often, at what cost, what success looks like), the stakeholder list with interest and influence, and the elicitation plan (who is heard, with which technique, with which questions), then turns the notes brought back into confirmed elicitation records. Use for "we need a new tool", "frame the problem", "who should we talk to", "interview guide", "workshop agenda", "gather the requirements", "stakeholder analysis". Not for writing the requirements themselves (skill requirements-spec) nor for market or customer research (role research).
---

# Problem statement, stakeholders and the elicitation plan

The first deliverable of any analysis. A request often arrives as a solution ("we need a CRM", "let's automate the
invoices"); this skill finds the need behind it, the people who hold the knowledge, and the cheapest way to hear them.

## Inputs to ask for

- The request as it was made, by whom (a role), and the decision it prepares, with its deadline.
- What is already known: complaints, error counts, time spent, procedures, forms, exports, earlier attempts.
- The teams and roles concerned (block `analysis-scope`), the tools in use, the budget envelope if any.

## Steps

1. **Restate the request as a need.** Ask "why" until the answer is a business effect (time, errors, delay, risk,
   revenue, compliance). "We need a CRM" may become "quotes are followed up late because nobody sees which are open".
2. **Write the problem statement** with the template below. Every figure has a source or is marked "to measure".
   If the problem cannot be stated in five lines, there are several problems: split them.
3. **Draw the boundary.** In scope, out of scope, and the interfaces with what stays (other tools, other teams).
4. **List the stakeholders.** Start from the process: who starts it, who does each step, who receives the result,
   who pays, who approves, who supports the tool, who is subject to a rule (an auditor, the accountant). For each:
   interest in the change, influence on the decision, what they need, what they fear. Place them on the
   interest and influence grid: manage closely, keep satisfied, keep informed, monitor.
5. **Choose the techniques** per stakeholder group, from the usual set of the trade: document analysis (procedures,
   forms, exports: always first, it is cheap), individual interview (the people who do the work and the decider),
   observation or a walk-through of a real case (when people describe the ideal process instead of the real one),
   workshop (when several teams must agree on one flow), short survey (when more than about ten people do the same
   step), interface and data review (when a tool is replaced: what goes in and out).
6. **Write the guides.** For an interview: the goal, 8 to 12 open questions ordered from the work to the problem
   to the wishes, the follow-ups ("show me the last time it happened", "how often", "what did it cost"), the
   documents to ask for. For a workshop: the goal, the attendees by role, the agenda with times, the materials, the
   output expected.
7. **Plan** in a table: who, technique, guide, who runs it (the lead or the owner), by when. Keep the plan to what
   the decision needs: two to six sessions for a small change.
8. **Record what comes back.** For each set of notes brought back, write an elicitation record: the source (role,
   date, technique), the facts heard, the needs stated, the rules mentioned, the figures with their basis, the
   conflicts with other sources, the open questions. Mark it "unconfirmed" until the person (through the lead) has
   read and confirmed it, then "confirmed".
9. **Look for conflicts.** Two roles who describe the same step differently, or ask for opposite things: list them
   for a decision, never pick a side silently.

## Problem statement template

```markdown
# <Topic>: problem statement  (YYYY-MM-DD, version n)
**The problem of** <what happens>
**affects** <roles, how many people>
**the impact of which is** <time, errors, delay, money, risk, with figures and source or "to measure">
**a successful solution would** <the observable result, with a measure and a target>
**Decision to prepare:** <what, by whom, by when>
## Scope
- In: ...
- Out: ...
- Interfaces: <tools, teams, data that stay>
## Constraints known
<budget, date, rule, existing tool that must stay>
## Stakeholders
| Role | Interest | Influence | Needs | Concerns | Grid | Heard by |
|---|---|---|---|---|---|---|
## Elicitation plan
| # | Who (role) | Technique | Guide | Run by | By | State |
|---|---|---|---|---|---|---|
## Open questions
```

## Elicitation record template

```markdown
# Elicitation: <role>, <technique>, YYYY-MM-DD  (unconfirmed | confirmed YYYY-MM-DD)
## Facts heard
## Needs stated (N-01 ...)
## Rules mentioned (BR candidates)
## Figures and their basis
## Conflicts with other sources
## Questions left
```

## Quality checks

- The statement names no tool and no feature, unless the tool is a constraint given by the decider.
- Every stakeholder group that touches the process is heard by at least one technique, including those who only
  receive the result.
- Each figure has a basis: a count from an export, an estimate by a named role, or "to measure".
- Each guide has open questions first; no question suggests its answer ("wouldn't it be better if...").

## Limits

- The agent runs no interview and no workshop: the lead or the owner does, with the guide, and brings the notes back.
- Notes stay in the workspace; a knowledge document names roles, never people.
- When the problem turns out to be the company's own product for its customers, hand it to the role `product`;
  when it is about the market, to the role `research`.
