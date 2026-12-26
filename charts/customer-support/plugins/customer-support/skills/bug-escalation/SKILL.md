---
name: bug-escalation
description: Turns customers' reports of a fault into a reproducible bug or incident report for the product side, with severity, affected customers, steps, expected and actual result, and a holding reply. Use for "this looks like a bug", "several customers report", "it is down", "escalate this", "write it up for product". Not for a feature request (note it as feedback in the weekly review) nor for a how-to question (skill reply-draft).
---

# Escalating a bug or an incident

A report the product side can act on without asking support again. One report per fault:
`bugs/YYYY-MM-DD-<topic>.md`, and a knowledge document of kind `bug-report`.

## Bug or incident

- **Bug**: the product does not do what it should, for some customers, and they can mostly keep working.
- **Incident**: a failure hitting many customers now (cannot sign in, cannot pay, data missing, very slow). Three
  reports of the same failure within a day make an incident. An incident goes to the lead at once, before the
  report is complete: a two-line thread first, the full report within the hour.

## Severity

| Level | Meaning |
|---|---|
| S1 | data loss, security, payments failing, or the product unusable for all |
| S2 | a main feature broken with no way round it |
| S3 | broken with a way round it, or a minor feature broken |
| S4 | cosmetic, wording, layout |

## Inputs to ask for

- Every customer report (case references), with what they did, what they saw, when.
- The environment: plan, device, operating system, browser or app version, account region.
- Screenshots or error messages as given (an error text copied exactly).

## Steps

1. Gather the reports; count customers, not messages.
2. Find the shortest path that reproduces it, from the customers' words. Mark each step as confirmed by a customer
   or inferred.
3. Separate facts from guesses: the report says "Cause: unknown" unless the product side said otherwise.
4. Search `bugs/` and `knowledge.search` for the same fault: add to an open report instead of writing a second one.
5. Write the report, then the holding reply for the affected customers (skill `reply-draft`).
6. Open a thread to the role `product` when present, else to the lead.

## Template

```markdown
# <Short title: what fails, where>   Severity: S2   Type: bug | incident

- First reported: YYYY-MM-DD HH:MM   Last report: ...
- Customers affected: 4 (C-0142, C-0150, C-0151, C-0160); plans: Pro, Team
- Environment: <app version, OS, browser>

## Steps to reproduce
1. ... (confirmed by C-0142)
2. ...

## Expected
## Actual
<Exact error text.>

## Way round it
<What customers can do meanwhile, or "none known".>

## Impact
<What customers cannot do; money or data at stake; churn signals.>

## What support told customers
<The holding reply, its date. No fix date promised.>
```

## Rules

- No customer's personal data beyond the case reference. No sign-in details or payment detail, even if a customer
  sent one.
- Never promise a fix or a date to a customer; the holding reply says the team is looking and when support will write
  again.
- When the product side marks it fixed, draft the follow-up to every affected customer listed.

## Result

The report file, the knowledge document (kind `bug-report`), the holding reply drafts, the cases set to `waiting on
product` in `queue.md`, and the thread opened.
