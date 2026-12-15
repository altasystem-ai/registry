---
name: runbook
description: Writes a runbook for one alert or one operational situation (trigger, impact, first checks, numbered steps with one action each, rollback, escalation, last tested date) that a tired person can follow at night. Use for "runbook", "playbook", "what do we do when", "procedure for", "on-call guide", "the database is full". Not for deciding which alerts exist (skill alerting) nor for the review after an incident (skill incident).
---

# Writing a runbook

A runbook is read at 3 a.m. by someone who did not build the system. It must work without its author.

## Inputs to ask for

The alert or situation, the architecture notes of the service, the past incidents of the same kind (timelines,
what fixed them), the dashboards that exist, and who may do what (rights to restart, to roll back, to scale).

## Steps

1. Name the **trigger** exactly: the alert name and its condition, or the symptom a person reports.
2. State the **impact** in user terms and how to tell how bad it is (which journeys, how many users).
3. Write **first checks**, read-only, in under 5 minutes: is it real, since when, did something change (last
   deployment, config change, provider status), is a dependency down.
4. Write the **steps**, numbered, one action each, each with what to expect and what to do if it differs. Name the
   dashboard or the console page, never a guess. Commands are copied from the team's notes as given and marked
   "from <source>, check before use".
5. Write the **rollback** of every step that changes something.
6. Write **escalation**: after how many minutes, to whom, how, and when to open an incident (skill incident).
7. Record **owner** and **last tested**: a runbook not exercised in 6 months is marked "stale".

## Template

```markdown
# Runbook: <service>, <situation>

- Trigger: <alert name>, <condition>
- Owner: <role>         Last tested: YYYY-MM-DD (game day | real incident | never)
- Impact: <what users see>; severity 1 if <...>, else 2 or 3

## First checks (read-only, 5 minutes)
1. Open <dashboard>. Expected: <...>. If error rate < 1% and falling: watch 15 min, no action.
2. Last deployment time in <place>. If within 2 hours: go to Rollback A.
3. Provider status for <dependency>. If degraded: go to Escalation, note it in the timeline.

## Steps
1. <one action>. Expected: <...>. If not: <...>.
2. ...

## Rollback
- Rollback A (bad deployment): <how the team rolls back>, expected recovery within N minutes.

## Escalation
- No improvement after 15 min, or severity 1: open an incident and call <role>.
- Data loss suspected: stop writes first if the runbook allows it, then call <role>.

## After
Note what was done in the incident timeline; update this runbook if a step was wrong.
```

## Rules and mistakes to avoid

- One action per step; no "check the usual things".
- Prefer the safest reversible action first: roll back before debugging forward.
- No access details in a runbook: write where the person finds them, never the value.
- A step that needs a judgement call says who makes it.
- Automate a runbook that is followed the same way more than twice a month: write that as a request for the CTO.

## Where it goes

`runbooks/<service>-<situation>.md`, linked from the alert catalogue in `alerts/<service>.md` and from
`services.md`. You write the runbook; the team that runs the service checks the commands and tries it.
