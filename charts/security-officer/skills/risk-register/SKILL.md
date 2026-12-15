---
name: risk-register
description: Builds and keeps the information security risk register (asset, threat, likelihood and impact from 1 to 5, score, treatment reduce, transfer, accept or avoid, owner, date) and prepares the quarterly risk review. Use for "risk register", "risk assessment", "what are our biggest risks", "should we accept this risk", "risk review", "cyber insurance". Not for a single supplier (skill supplier-review) nor for an incident in progress (skill incident-response).
---

# The risk register

One line per risk, scored the same way every time, each with an owner and a date. The method follows the usual
shape of ISO 27005 and NIST risk assessment, kept to what a small company can maintain.

## Inputs to ask for

- The asset and access register (skill `access-review`) or, without it, the list of tools and the data each holds.
- What the company sells and to whom (space blocks `offer` and `audience`): it decides what an outage or a leak costs.
- Past incidents and near misses, the last baseline, and any insurance policy in place.

## Scales

Likelihood (over the next 12 months): 1 rare, 2 unlikely, 3 possible, 4 likely, 5 almost certain.
Impact: 1 negligible (hours of work), 2 minor (a day, a few hundred in cost), 3 moderate (a week, a customer upset,
personal data of a few people), 4 major (a month, a lost customer, a notifiable breach), 5 severe (the company's
survival, a regulator's sanction).

Score = likelihood x impact. 1 to 5 low, 6 to 11 medium, 12 to 19 high, 20 to 25 critical. Write the impact scale in
the company's currency once, with {{owner_display}}'s agreement, and keep it.

## Steps

1. **Assets**: start from the tools and data that matter most (mail, file storage, finance, customer data, the site).
2. **Threats**: for each, the usual small company threats first: phishing and account takeover, ransomware, a lost or
   stolen device, a leaver keeping access, a supplier breach, a human error (wrong recipient, public link), an outage
   of a critical supplier, payment fraud by a false invoice or a changed bank account.
3. **Score** the inherent risk, then list the controls in place (with evidence), then score the residual risk.
4. **Treat** each risk above the accepted level (default: residual 12 and above): reduce (a control), transfer
   (insurance, contract), avoid (stop the activity), or accept (signed off by {{owner_display}}, with a review date).
5. **Own**: every risk has an owner (a role) and a review date, at most 12 months away, 3 months for high and
   critical.

## Template

```markdown
# Risk register, reviewed YYYY-MM-DD

| ID | Asset | Threat | Inherent L x I | Controls in place (evidence) | Residual L x I | Level | Treatment | Action | Owner | Review |
|---|---|---|---|---|---|---|---|---|---|---|
| R01 | Mail | Account takeover by phishing | 4 x 4 = 16 | Multi-factor for 8 of 10 people | 3 x 4 = 12 | high | reduce | multi-factor for all, by YYYY-MM-DD | Ops | YYYY-MM-DD |

## Top five residual risks
## Accepted risks (who accepted, when, until when)
## Changes since last review
```

## Rules

- Acceptance is a decision of {{owner_display}}, never yours: the line reads "accept, proposed" until the lead
  brings back the answer.
- Insurance transfers money, not the risk to customers or the data: pair it with a control.
- Re-score after every incident and every new tool holding personal data.

## Mistakes to avoid

- Fifty risks nobody reads: 10 to 25 lines for a small company.
- Scoring without the controls' evidence: an untested backup does not lower the impact of ransomware.
- Vague threats ("hackers"): name the path (a phishing mail, a reused sign-in, a public link).

## Where it goes

`registers/risks.md` in the workspace, then a `risk-register` document with `knowledge_write` (the top five, the
accepted risks, the actions due), superseding the previous one.
