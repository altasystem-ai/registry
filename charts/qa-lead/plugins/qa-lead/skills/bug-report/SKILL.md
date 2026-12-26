---
name: bug-report
description: Writes a bug report anyone can replay (title that says what and where, steps, expected and actual, environment and version, severity and priority on 4 levels each, evidence, frequency, minimal case) and runs the triage of a batch of raw reports. Use for "write up this bug", "a customer says it is broken", "triage the bugs", "is this a blocker", "clean the backlog". Not for deciding a release (skill release-check).
---

# Bug reports and triage

## Inputs to ask for

The raw report (a customer message, a note, a test result, a screenshot description, a log excerpt), the product,
the version or date, the device and browser, and whether it happens again.

## Writing one bug

1. **Reproduce on paper.** From the material, write the shortest steps that lead to the bug. If something is
   missing, mark the step "to confirm" and ask.
2. **Minimal case.** Remove every step and data value that is not needed. A bug with 3 steps gets fixed before one
   with 15.
3. **Title** = what is wrong + where + when: "Checkout: total leaves out the discount code when cart has 2 currencies".
   Never "bug in checkout" or "doesn't work".
4. **Severity** (the impact on the product, set by you) and **priority** (the order of fixing, proposed by you,
   decided by the lead with the product role or the CTO).
5. **Evidence**: the exact error text, the log lines (secrets and personal data replaced by `[redacted]`), the file
   names of screenshots in the inbox.

## Scales

| Severity | Meaning |
|---|---|
| S1 Critical | data loss, security breach, money wrong, the product or a critical journey down, no workaround |
| S2 Major | a main feature broken or wrong for many users, a workaround exists but is painful |
| S3 Minor | a secondary feature wrong, an easy workaround, few users |
| S4 Trivial | cosmetic, wording, alignment |

| Priority | Meaning |
|---|---|
| P1 Now | fix and release out of cycle (hotfix) |
| P2 Next | fix in the current or next release |
| P3 Later | backlog, planned when capacity allows |
| P4 Maybe | fix if someone touches the area; review in 90 days or close |

Severity and priority are independent: a typo in the company name on the home page is S4 but P1; a crash in an
admin screen used once a year may be S1 but P3.

## Template

```markdown
# BUG-NNNN  <title>

- Product / version: ...   Environment: <OS, browser, device, account type>
- Severity: S2   Priority proposed: P2   Frequency: always | 3 of 5 tries | once
- Found by: <test case id, session, customer report>

## Steps to reproduce
1. ...
## Expected
## Actual
## Evidence
## Notes
<workaround, first version seen, related bugs>
```

## Triage of a batch

1. Remove duplicates (same root behaviour), link them to one report.
2. Close what is not a bug (intended behaviour, to confirm with the product role) with the reason.
3. Ask for what cannot be reproduced; after 2 unanswered requests, close as "cannot reproduce".
4. Set severity, propose priority, and write a table: id, title, severity, priority, owner proposed, age.
5. Flag every S1 at once to the lead and the CTO by thread.
6. Bugs older than 90 days at P3 or P4: propose to close or to raise.

## Where it goes

`bugs/BUG-NNNN-<short-title>.md` (the number follows the highest one), ready to paste into the tracker. The fix
request for a project's team is written by the CTO from your report.
