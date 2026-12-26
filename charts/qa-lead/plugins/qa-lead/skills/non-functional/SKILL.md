---
name: non-functional
description: Writes the list of non-functional checks to request from a project's team or an outside specialist, with thresholds (performance budgets, accessibility to WCAG 2.2 AA, security basics from the OWASP Top 10 as a checklist, compatibility matrix, reliability). Use for "is it fast enough", "accessibility", "security check", "which browsers", "load test", "before launch". Not for functional cases (skill test-design) and not a security audit or a penetration test.
---

# Non-functional checks to request

You do not measure anything: you write what must be measured, the threshold that passes, and who measures it. The
request goes to the CTO, who turns it into a request for the project's team.

## Inputs to ask for

The product, its audience and devices (block `audience`), the expected traffic and its peaks, the data it holds
(personal, payment, health), any contract or law that applies (accessibility law, customer contract), the last
measures if any.

## Performance budgets (web, defaults to adjust)

| Measure | Pass | Fail |
|---|---|---|
| Largest Contentful Paint (75th percentile, mobile) | 2.5 s or less | over 4 s |
| Interaction to Next Paint | 200 ms or less | over 500 ms |
| Cumulative Layout Shift | 0.1 or less | over 0.25 |
| API response, 95th percentile | 500 ms or less | over 1 s |
| Error rate under expected peak x 2 | under 1 % | over 1 % |
| Page weight on first load | under 1.5 MB | |

Ask for a load test at the expected peak, then at twice the peak, then a 1 hour soak test.

## Accessibility (WCAG 2.2 level AA)

Request, at least on the critical journeys: everything works with the keyboard alone, visible focus; text contrast
4.5:1 (3:1 for large text); every image has a text alternative; form fields have labels and errors are announced;
the page zooms to 200 % without loss; a screen reader pass (one desktop, one mobile); no information by colour alone.
An automated scan finds about a third of the issues: a manual pass is always requested too.

## Security basics (OWASP Top 10 as a checklist to request)

Broken access control (try another user's id in a request); cryptographic failures (HTTPS everywhere, no secrets in
pages or logs); injection (inputs escaped, queries parameterised); insecure design (rate limits on sign-in and
reset); security misconfiguration (default accounts, verbose errors, open storage); vulnerable components (a
dependency audit, updates); identification and authentication failures (session expiry, the account recovery flow,
MFA for admins); software and data integrity (signed updates, trusted build); logging and monitoring (failed sign-ins
logged and alerted); server-side request forgery (outbound calls filtered). Anything touching payment or health
data: recommend a qualified security professional, by name of the role, not by you.

## Compatibility matrix

Build it from the real audience numbers when the lead can give them; otherwise: the last 2 versions of the 3 main
browsers, the main mobile OS versions covering 90 % of users, one small phone screen, one tablet, one slow network
profile. Use pairwise (skill `test-design`) to keep it small.

## Template

```markdown
# Non-functional requests: <product>  (YYYY-MM-DD)

| Area | Check | Threshold | Who measures | By when | Result |
|---|---|---|---|---|---|
```

## Mistakes to avoid

- Asking for "fast" or "secure" with no number.
- Testing performance on an empty database.
- Leaving accessibility to the end: request it at spec time (skill `spec-review`).

## Where it goes

`strategy/<product>-non-functional.md`, referenced in the product's strategy; the request goes to the CTO by thread.
