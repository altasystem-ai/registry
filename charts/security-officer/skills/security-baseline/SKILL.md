---
name: security-baseline
description: Scores the security baseline of a small company against a short prioritised checklist (multi-factor sign-in, a sign-in manager, device encryption and updates, backups tested by a restore, least privilege, offboarding) and gives the next three actions. Use for "how secure are we", "security check", "where do we start", "baseline", "security health check", "what should we fix first". Not for a full framework gap list (skill framework-readiness) nor for listing who has which access (skill access-review).
---

# The security baseline of a small company

Ten habits, each scored, then the three actions that remove the most risk for the least effort. The list follows the
spirit of the essential cyber hygiene safeguards (CIS Controls, implementation group 1) cut to what a company of 2 to
50 people can do in a quarter.

## Inputs to ask for

- The list of tools in use (mail and office suite, file storage, chat, code hosting, accounting, payroll, CRM) and who
  administers each.
- The devices: how many, which systems, company-owned or personal.
- How people sign in today (multi-factor or not, per tool), how sign-in details are shared, how backups are done and
  when one was last restored.
- The last baseline, if any, to show the trend.

## The checklist and the scoring

Score each line 0 (not in place), 1 (partly: some tools, some people, no evidence) or 2 (in place, with evidence and a
date). Total out of 20.

| # | Habit | 2 means |
|---|---|---|
| 1 | Multi-factor sign-in | on for every person on mail, file storage, finance tools and every admin account; phishing-resistant method for admins where the tool offers it |
| 2 | Sign-in manager | the whole team uses one, shared vaults for shared accounts, no sign-in details in documents or chat |
| 3 | Device encryption | full-disk encryption on every laptop and phone holding company data, confirmed per device |
| 4 | Updates | automatic system and browser updates on, nothing older than 30 days on critical patches |
| 5 | Backups, 3-2-1 | 3 copies, on 2 kinds of storage, 1 off-site or offline; cloud tools included (mail, files) |
| 6 | Restore tested | a real restore done in the last 6 months, with its date and duration |
| 7 | Least privilege | at most 2 or 3 admins per tool, nobody works daily on an admin account |
| 8 | Offboarding | a written checklist; every access of a leaver removed the day they leave |
| 9 | Asset and access register | the list of tools, owners and admins exists and is less than 3 months old |
| 10 | Incident basics | who to call and the first five steps are written and known |

Reading the score: 0 to 9 exposed, 10 to 15 basic, 16 to 20 solid. Any 0 on lines 1, 5 or 8 is flagged first,
whatever the total: those three cause most small company losses (account takeover, ransomware, a leaver's access).

## Steps

1. Fill the table from the inputs. Each 2 names its evidence; with none, score 1 at most.
2. Pick the next three actions: first every 0 on lines 1, 5, 8; then the cheapest lines to move from 0 to 1.
3. For each action write who does it (a role), the effort (hours), the cost (none, a subscription), and the date.
4. Compare with the last baseline: what moved, what slipped.

## Template

```markdown
# Security baseline, YYYY-MM-DD

Score: NN/20 (exposed | basic | solid). Last time: NN/20 on YYYY-MM-DD.

| # | Habit | Score | Evidence | Gap |
|---|---|---|---|---|

## Next three actions
1. <action>: owner <role>, effort <h>, cost <none | amount>, by YYYY-MM-DD.
2. ...
3. ...

## Not scored (missing input)
```

## Mistakes to avoid

- Scoring an intention as a fact: "we plan to turn on multi-factor" is 0.
- Forgetting cloud tools in backups: deleted mail and files in a suite are often kept only 30 days.
- Ten actions at once: three, done, then the next three.
- Recommending a product by brand: name the kind of tool and the criteria.

## Where it goes

`baseline/YYYY-MM-DD.md` in the workspace, then a `security-baseline` document with `knowledge_write` (the score, the
flags and the three actions), superseding the previous one. Run it again each quarter.
