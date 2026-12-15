---
name: alerting
description: Designs the monitoring and the alerts of a service (the four golden signals, alerting on symptoms users feel, burn rate alerts on the objectives, an owner and a runbook for every alert) and runs the alert review that removes noise. Use for "what should we monitor", "too many alerts", "we were not alerted", "pager fatigue", "alert review", "dashboard". Not for writing the steps of one runbook (skill runbook).
---

# Monitoring and alerting design

A page wakes a person. It is justified only when a user is hurt now or will be soon, and a person can act.

## Inputs to ask for

The objectives of the service (skill service-objectives), the architecture notes, the monitoring tool in use, the
list of alerts configured today, and an export of the alerts that fired over the last 4 to 8 weeks with who
answered and what they did.

## What to monitor: the four golden signals per service

| Signal | What to watch | Example |
|---|---|---|
| Latency | time of successful and of failed requests, separately, at p50, p95, p99 | checkout p95 |
| Traffic | demand: requests per second, jobs per minute, active sessions | drop of 50% in 10 min |
| Errors | rate of failed requests, explicit (5xx) and implicit (wrong content, timeouts) | 5xx share |
| Saturation | how full the most constrained resource is: CPU, memory, connections, queue depth, disk | disk 85% |

Add for each dependency (database, payment provider, email sender) its error rate and latency as seen from the
service.

## Three levels of response

- **Page** (a person now, day or night): a user-facing symptom with budget burning fast.
- **Ticket** (working hours, within days): a cause that will hurt later, such as a disk at 80% growing 2% a day or
  a certificate expiring in 14 days.
- **Dashboard only**: everything else. A graph is not an alert.

## Burn rate alerts on objectives

Alert on how fast the error budget burns, over two windows so it fires fast and resets fast:

| Severity | Burn rate | Long window | Short window | Budget used when it fires |
|---|---|---|---|---|
| Page | 14.4x | 1 h | 5 min | 2% |
| Page | 6x | 6 h | 30 min | 5% |
| Ticket | 1x | 3 days | 6 h | 10% |

## The alert catalogue

```markdown
# Alerts: <service>   (date)

| Alert | Symptom or cause | Condition | Level | Owner | Runbook | Fired last 30 d | Acted on |
|---|---|---|---|---|---|---|---|
| Checkout errors fast burn | symptom | burn 14.4x over 1 h and 5 min | page | on-call | runbooks/shop-checkout-errors.md | 2 | 2 |
```

## The alert review (monthly, or after a noisy week)

For each alert that fired: was it real, was action needed now, was the action in the runbook?
- Fired with no action taken: remove it, or turn it into a ticket or a dashboard.
- Fired more than 5 times a week: raise the threshold, lengthen the window, or fix the cause.
- An incident with no alert, or found by a customer: add a symptom alert.
- Target: fewer than 2 pages per on-call shift; every page acted on.

## Rules

- Every alert has an owner and a runbook, or it is not created.
- Alert on symptoms; causes go to tickets and dashboards.
- Check the alerting path itself: a heartbeat alert that fires if the monitoring stops.
- Changes to alerts are requests handed to the CTO; you do not edit the monitoring tool.

## Where it goes

`alerts/<service>.md` with the catalogue and a dated section per review; a missing runbook starts skill runbook.
