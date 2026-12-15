---
name: service-objectives
description: Chooses the service level indicators of a service per user journey, sets the objectives, the window and the error budget, and writes the error budget policy (what happens when the budget is spent). Use for "SLO", "SLI", "uptime target", "how reliable should we be", "error budget", "99.9", "are we reliable enough". Not for designing the alerts themselves (skill alerting) nor for a contract with a customer (that wording is the owner's and a lawyer's).
---

# Service level objectives and error budgets

An objective says how reliable a user journey must be, measured the way a user feels it. Below it, users suffer;
far above it, the team spends effort nobody notices.

## Inputs to ask for

The service and its 2 to 5 most important user journeys (sign in, search, checkout, the API call customers pay
for), a monitoring export of the last 30 days (request counts, errors, latency percentiles), what the business
promises customers today, and the incidents of the last quarter.

## Steps

1. **List the journeys** and rank them by what a failure costs: money taken, data lost, people locked out first.
2. **Choose 2 to 4 indicators per journey**, each a ratio of good events to valid events:
   - availability: requests answered without a server error / valid requests;
   - latency: requests answered under a threshold (for example 500 ms at p95, 2 s at p99) / valid requests;
   - correctness or freshness: results right, or data updated within N minutes / all;
   - for a batch job: runs finished on time / scheduled runs.
   Measure as close to the user as the exports allow (load balancer or synthetic check over server logs).
3. **Set the objective from the past, not from a wish.** Start at or slightly below what the last 30 days achieved.
   Each extra nine costs about ten times more. Typical first values: 99.5% for an internal tool, 99.9% for a paid
   journey, 99.95% only with on-call around the clock.
4. **Pick the window**: 28 or 30 days rolling for operations; a calendar quarter for the report.
5. **Compute the error budget**: 1 minus the objective, over the window. 99.9% over 30 days is 43 minutes of full
   outage or 0.1% of requests; 99.5% is 3 h 36 min; 99.95% is 21 minutes.
6. **Write the error budget policy**, agreed by the owner and the CTO before it is needed.

## Template

```markdown
# Objectives: <service>   (date, sources: <exports and their windows>)

| Journey | Indicator (good / valid) | Measured at | Last 30 days | Objective | Window | Budget |
|---|---|---|---|---|---|---|
| Checkout | non-5xx answers / all | load balancer | 99.93% | 99.9% | 30 d rolling | 43 min |
| Checkout | answered < 1 s / all | load balancer | 97.8% | 95% | 30 d rolling | 5% slow |

## Error budget policy
- Budget above 50%: ship normally.
- Budget below 25%: risky changes need a readiness check (skill launch-readiness).
- Budget spent: only fixes and reliability work until the budget is back above 0 over the window; exceptions by
  the owner, written down.
- One incident eating more than 20% of the budget: a blameless review (skill incident).

## Not measured yet
<what the exports cannot show, and the request to the CTO to measure it>
```

## Rules and mistakes to avoid

- Never 100%: no dependency offers it, and it forbids every change.
- An internal objective is stricter than any promise made to customers, so a breach is seen before a penalty.
- Averages hide pain: use percentiles or "share of requests under X", never mean latency.
- Too many indicators means none is watched: at most 4 per journey, at most 10 per service.
- An objective nobody reviews is decoration: review it every quarter against incidents and customer complaints.

## Where it goes

`objectives/<service>.md`, a `knowledge_write` document of kind `service-objectives`, and the objectives in the
service's section of `services.md`. Measurement that is missing becomes a request handed to the CTO.
