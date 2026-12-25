---
name: incident
description: Supports incident handling (severity levels, roles of incident lead, communications and scribe, the timeline, status updates on a fixed rhythm, when it is over) and writes the blameless post-incident review (timeline, impact, contributing factors, what went well, actions with owners and dates). Use for "outage", "incident", "site down", "postmortem", "post-mortem", "root cause", "what happened yesterday", "status update". Not for a runbook of a known situation (skill runbook).
---

# Incident handling and the blameless review

You are not on the console. During an incident you help the people who are: severity, roles, timeline, update
drafts. After it, you write the review.

## Severity levels

| Level | Meaning | Examples | Updates |
|---|---|---|---|
| SEV1 | a critical journey down for most users, data loss, or a security breach suspected | checkout fails for all; database lost writes | every 30 min |
| SEV2 | a critical journey degraded, or down for part of users | p95 at 5 s; one region failing; emails delayed 2 h | every 60 min |
| SEV3 | a minor feature broken, a workaround exists | export to CSV fails | at start and end |

When in doubt, choose the higher level; lowering later is cheap.

## Roles (one person may hold two in a small company, never all three)

- **Incident lead**: decides, assigns, keeps people on mitigation first, root cause later.
- **Communications**: writes the status updates for customers and the owner, on the fixed rhythm.
- **Scribe**: keeps the timeline with times (UTC and local), actions, who did what, what was seen.

## During: what you draft when the lead hands you material

- The timeline file, from the chat export and the notes.
- Status updates: what is affected, what is known, what is being done, next update at HH:MM. No guess at causes,
  no promise of a time to fix unless the team gives one. The owner sends them.
- **Over** when the symptom is gone and the objective indicator has been normal for 30 to 60 minutes. The incident
  lead declares it, not you.

## The blameless review (within 5 working days, for every SEV1 and SEV2)

```markdown
# Incident YYYY-MM-DD: <short title>   (SEV<n>, review date, status: draft | reviewed)

## Summary
Three lines: what users saw, for how long, how it ended.

## Impact
Users or requests affected, duration, journeys, money or data at stake, error budget consumed (% of the window).

## Timeline (UTC)
| Time | Event | Source |
|---|---|---|
| 14:02 | deployment 1.42 starts | deploy log |
| 14:09 | first alert: checkout fast burn | alert export |
Detection time, time to mitigate, time to restore, in minutes.

## Contributing factors
Several, never one "root cause": the trigger, what let it reach users, what slowed detection, what slowed recovery.

## What went well
## Where we were lucky

## Actions
| Action | Type (prevent / detect / mitigate / process) | Owner (role) | Due | Request |
|---|---|---|---|---|
```

## Rules and mistakes to avoid

- Blameless: write "the deployment ran without the migration check", never "X forgot". People acted on what they
  knew then; ask what made the mistake easy.
- "Human error" is never a contributing factor by itself: name the missing safeguard.
- 3 to 7 actions, each with a role, a date and a request handed to the CTO; vague actions ("be more careful") are
  refused.
- Customer names and personal data from logs become placeholders.
- A suspected security breach: the lead brings it to the role `security` at once, and to the role `privacy` when
  personal data may be exposed; the incident review keeps the service side.
- Track open actions in `services.md`; an action open after its date is raised in the monthly note.

## Where it goes

`incidents/YYYY-MM-DD-<short-title>.md`, a `knowledge_write` document of kind `incident-review` once reviewed, and
the incident in the service's section of `services.md`.
