---
name: security-policies
description: Writes short security policies people read (acceptable use, access, incident, backup, supplier: one page each) and the team's awareness material (a phishing reminder, a 15-minute onboarding briefing). Use for "write a security policy", "acceptable use policy", "we need policies for a customer", "onboarding security", "phishing reminder", "train the team". Not for the incident plan itself (skill incident-response) nor for the framework's full control list (skill framework-readiness).
---

# One-page policies and team awareness

A policy is a promise the company can keep. One page, plain words, rules a person can follow on a Monday morning.

## Inputs to ask for

- Which policy, who reads it (everyone, admins, contractors), and why now (a customer, a framework, an incident).
- The baseline and the registers: the policy describes what is true or what is decided, never a wish.
- Existing policies, to replace rather than add.

## The five core policies and what each must say

| Policy | Must say |
|---|---|
| Acceptable use | company devices and accounts are for work; locked screen; no company data in personal tools; report a lost device or a strange mail within the hour, to whom |
| Access | one person, one account; multi-factor everywhere; the sign-in manager; admins named and limited; joiner, mover, leaver steps; quarterly review |
| Incident | what counts as an incident, how to report it (one channel, one person and a backup), "report first, never fix alone", who decides |
| Backup | what is backed up, how often, 3-2-1, retention, who restores, restore test every 6 months |
| Supplier | review before a supplier gets personal or customer data; the contract points; yearly re-check of critical suppliers |

## Template of a policy

```markdown
# <Name> policy

Version N, approved by <role> on YYYY-MM-DD. Next review: YYYY-MM-DD. Applies to: <who>.

## Why (two lines)
## The rules (5 to 10, each one sentence, each one checkable)
1. ...
## Who to ask, who to tell
## Exceptions (who may grant one, and how it is recorded)
```

## Awareness material

**Phishing reminder** (half a page, monthly or after a wave): the signs (urgency, a changed bank account, a sign-in
page reached from a link, an unexpected attachment), the one rule (check by another channel, on a known number), and
how to report in one click. One real example, anonymised.

**Onboarding briefing, 15 minutes**: 3 min why it matters here (one real case); 5 min the setup on day one
(multi-factor, sign-in manager, device encryption, updates on); 4 min the five rules of the acceptable use policy;
3 min how to report, and that reporting a mistake is never punished. End with a checklist the newcomer ticks.

## Rules

- 300 to 500 words per policy. A rule with "should" is rewritten with "does" or removed.
- Every rule is something the access review, the baseline or an incident can check.
- A policy for a framework maps each rule to the control it covers, in a last line, not in the text.
- Approved by {{owner_display}}: the version line stays "draft" until the lead brings the approval.

## Mistakes to avoid

- A downloaded 20-page template: nobody reads it, and an auditor checks the company against it.
- A rule the company does not follow: it turns a gap into a broken promise.
- Blame in awareness texts: people report less.

## Where it goes

`policies/<name>.md` and `awareness/YYYY-MM-DD-<topic>.md` in the workspace. Approved policies feed the answer library
(skill `security-questionnaire`).
