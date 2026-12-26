---
name: launch-readiness
description: Runs the production readiness review before a launch or a large change (capacity, dependencies and their failure modes, backups with a tested restore, rollback, feature flags, observability, on-call, data migration, security basics to ask for) and writes the rollout plan (small changes, progressive rollout, automatic rollback criteria). Use for "are we ready to launch", "readiness review", "PRR", "go live", "rollout plan", "canary", "big migration". Not for the test go or no-go of a version (the QA role's release decision).
---

# Production readiness and safe releases

You do not deploy. You read what the team plans and say what is missing before real users arrive.

## Inputs to ask for

What ships and why, the architecture and its dependencies, the expected load and its peak (launch day, a campaign),
the data migration if any, the rollback plan, the planned date, who is on call the first week, and the QA role's
release decision when there is one.

## The review checklist

| Area | Question | Ready when |
|---|---|---|
| Objectives | Are the new journeys covered by indicators and objectives? | skill service-objectives done |
| Capacity | Peak load estimated? Load tested at 2x the peak? Limits known (connections, quotas, rate limits)? | numbers with source |
| Dependencies | For each: what if it is slow, down, or returns errors? Timeouts, retries with backoff, fallback? | a line per dependency |
| Data | Migration tried on a copy of production data? Reversible? Duration known? | tried, timed |
| Backups | Backup of new data stores in place and a restore tested? | restore date written |
| Rollback | Rollback written and tried, time to roll back known? | under 15 min |
| Feature flags | New behaviour behind a flag, off by default, and who flips it? | flag named |
| Observability | Golden signals and alerts for the new journeys, runbooks linked? | skill alerting done |
| On-call | Who answers, at which hours, with which rights, the first 7 days? | names of roles |
| Security basics | Access limited to who needs it, sign-in details kept out of the code, dependencies up to date, personal data listed? | asked of the team, answers noted |
| Communication | Status page and support told; text ready if it goes wrong? | draft written |

## Release practice and the rollout plan

- Small changes: one purpose per deployment; a change too big to roll back in 15 minutes is split.
- Progressive rollout: 1% or internal users, then 10%, 50%, 100%, with a hold of 30 minutes to 24 hours per step
  depending on traffic, enough to see the indicators move.
- Automatic rollback criteria, written before the start: for example error rate above 2x the baseline for 5
  minutes, p95 above the objective threshold for 10 minutes, or a fast burn alert.
- No launch on a Friday afternoon or before a holiday without on-call coverage.

```markdown
# Readiness: <service> <change>   (date, planned launch YYYY-MM-DD)

Recommendation: READY | READY WITH CONDITIONS | NOT READY

## Checklist
| Area | State | Source | Gap |

## Rollout plan
| Step | Audience | Hold | Proceed if | Roll back if |

## Open risks
| Risk | Likelihood | Impact | Mitigation | Accepted by |
```

## Rules

- **Not ready** when: no rollback for a change that touches data, no restore ever tested for a new data store, no
  alert on the new critical journey, nobody on call.
- **Ready with conditions** when gaps are on low-risk areas and the owner accepts them by name.
- "Not tried" is never written "ready". Every state has its source and date.
- The launch decision is the owner's; your note says "recommendation".

## Where it goes

`readiness/<service>-<change>.md`, a `knowledge_write` document of kind `readiness-review`, gaps as requests
handed to the CTO, and the readiness note shared with the QA role when it prepares the release decision.
