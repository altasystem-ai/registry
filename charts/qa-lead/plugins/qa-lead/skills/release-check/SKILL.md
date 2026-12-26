---
name: release-check
description: Keeps the regression suite and the release checklist of a product and prepares the go or no-go of a release (smoke tests, critical user journeys, migration and rollback checked, monitoring after release, open risks written). Use for "can we release", "go / no-go", "release checklist", "regression", "smoke test", "hotfix". Not for the long-term strategy (skill test-strategy).
---

# Regression suite and release decision

You do not run the suite: you say what must have been run, you read the results you are given, and you write the
decision for the owner with the open risks.

## Inputs to ask for

The release notes (what changed), the version, the test results (automated run export, manual checklist ticked by a
person), the list of open bugs, the planned date, who is on call after the release.

## The regression suite

- **Smoke** (10 to 15 minutes): the product starts, sign in, the home screen loads, one search, one payment in test
  mode, one email sent. Run on every build and right after deployment.
- **Critical journeys** (from the strategy): the P1 cases of skill `test-design`, run on every release candidate.
- **Targeted regression**: the cases of the areas the release notes touch, and their neighbours.
- **Full regression**: before a major version or after a large refactor.
- Keep the suite lean: a case that has not found a bug in 12 months and covers a low-risk area is a candidate for
  removal or for a lower level.

## Release checklist

```markdown
# Release <product> <version>  (planned YYYY-MM-DD)

Recommendation: GO | GO WITH CONDITIONS | NO-GO

| Check | State | Source |
|---|---|---|
| Release notes read, each change mapped to cases | done / missing | |
| Smoke suite on the release candidate | passed / failed / not run | export of DD/MM |
| Critical journeys J1..Jn | | |
| Targeted regression of changed areas | | |
| Open S1 bugs | 0 required | |
| Open S2 bugs | listed, each accepted by the owner | |
| Database migration tried on a copy of production data | | |
| Rollback plan written and tried | | |
| Feature flags and their default | | |
| Monitoring and alerts for the changed journeys | | |
| Who watches the first 24 hours | | |

## Open risks
| Risk | Likelihood | Impact | Mitigation | Accepted by |

## After release
Smoke in production within 15 minutes; error rate and key journey numbers watched at 1 h, 24 h, 7 days.
```

## Rules

- **No-go** when: an open S1, a critical journey failed or not run, no rollback plan for a migration.
- **Go with conditions** when: open S2 bugs with a workaround, accepted by name; a check not run on a low-risk area.
- "Not run" is never written as "passed". Every state has its source and date.
- The decision is the owner's: the note says "recommendation", and the lead brings it to the owner.
- A hotfix gets the smoke suite and the case of the bug it fixes, at minimum.

## Where it goes

`releases/<product>-<version>.md`, and a `knowledge_write` document of kind `release-decision`. Answer the thread
with the recommendation and the open risks in five lines. When the release changes how the product runs and the
space has the role `reliability`, open a thread to it for its readiness review; the release decision quotes it.
