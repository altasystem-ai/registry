---
name: product-spec
description: Writes a one-page product spec or PRD for a chosen problem (problem, who, success metric, scope and non-goals, user stories with acceptance criteria, open questions, risks), ready for the cto and design to work from. Use for "write a spec", "PRD", "requirements", "user stories", "acceptance criteria", "hand this to the developers". Not for discovery (discovery) or for ranking (prioritisation).
---

# A one-page spec

## Goal

A page the builders can work from without asking back what or why. It says what to obtain and why, never how to
build it.

## Inputs to ask for

- The problem file in `problems/`, or the owner's request in their own words (keep them verbatim).
- The target date and the appetite: how much time this is worth (one week, two weeks, six weeks).
- The success metric's current value, from `metrics.md` or the lead.

If there is no problem file and no evidence, say so first and offer a quick discovery round; write the spec only if
the lead confirms.

## Template (`specs/YYYY-MM-DD-<slug>.md`, and a `product-spec` document)

```markdown
# Spec: <name>
- Status: draft | proposed | accepted by the owner on <date> | shipped | dropped
- Owner's words: "<verbatim>"
- Appetite: <weeks>; target date: <date>

## Problem
<3 to 5 lines: who struggles with what, when, what it costs. Evidence: k/n interviews, m feedback lines.>

## Who
Primary: <segment, how many>. Not for: <segment>.

## Success
- Metric: <metric>, from <now> to <target> within <n> days of release
- Guardrail: <metric that must not get worse>, e.g. support tickets per week
- Event to track: <event name>, defined in metrics.md

## Scope
In: <bullets>
Non-goals: <bullets: what this does not do, on purpose>

## User stories
1. As a <who>, I want <action>, so that <outcome>.
   - Given <context>, when <action>, then <observable result>.
   - Given ..., when ..., then ...
2. ...

## Open questions
- <question> (who answers, by when)

## Risks
- <risk>: likelihood, impact, what we do about it

## Release
Who is told, rollback idea, link to the launch file when it exists.
```

## Rules

- One page. If it does not fit, the scope is too big: split it.
- 3 to 7 user stories; each has 2 to 4 acceptance criteria in Given / When / Then, each testable by a person who did
  not write it.
- At least two non-goals. The cut list is where most arguments are prevented.
- The success metric and its event are defined before the work starts (skill `product-metrics`).
- Status stays "proposed" until the owner says yes. Once accepted, open a thread to `cto` with the spec as the owner's
  request, and to `design` when screens are needed; if those roles are absent, give it to the lead.
- Answers from `cto` or `design` go into the spec, with the date; the open question is then removed.
- When the space has them, the lead also hands the accepted spec to `qa` (its review for testability) and to
  `project` (the scope of a project plan); a change after acceptance goes through the project's change request.

## Mistakes to avoid

- A solution described in pixels or tables instead of outcomes.
- "Fast", "easy", "intuitive" as criteria: say what is measured.
- No non-goals, so the scope grows during the build.
- Copying the requester's solution as the problem.
