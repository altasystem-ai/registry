---
name: access-review
description: Keeps the asset and access register (tools, owners, admins, shared accounts, data held) and runs the quarterly access review from the user exports of each tool against the staff list, flagging leavers, extra admins, shared and unused accounts. Use for "who has access to what", "access review", "user audit", "someone left", "offboarding check", "list our tools", "admin accounts". Not for the overall security score (skill security-baseline).
---

# Asset and access register, quarterly access review

Two files: the register (what exists and who owns it) and, each quarter, the review (who has what, and what must go).

## Inputs to ask for

- The user export of each tool: name, role (admin or not), last sign-in date, status. One file per tool.
- The current staff list with start dates, and the list of people who left since the last review, with dates.
- Contractors and suppliers with an account, and their contract end date.
- The previous register and review, if any.

## The register

```markdown
# Asset and access register, updated YYYY-MM-DD

| Tool or asset | Purpose | Owner (role) | Admins (count, roles) | Users | Shared accounts | Data held (personal? sensitive?) | Multi-factor enforced | Backup | Renewal |
|---|---|---|---|---|---|---|---|---|---|
```

Every tool has one owner, a role, not "everyone". Devices go in the same register (type, holder, encrypted yes/no).

## The review, step by step

1. **Match** each account of each export to a person of the staff list. Mark: active staff, leaver, contractor,
   unknown, service account.
2. **Leavers**: any account of a person who left is a finding, severity high when it is enabled, medium when disabled
   but not removed after 30 days.
3. **Unknown accounts**: high until someone names the owner.
4. **Admins**: more than 3 admins on a tool, or an admin who does not need it for their job, is a finding. Daily work
   on an admin account is a finding.
5. **Shared accounts**: each one needs a reason, a named owner, its sign-in details in the team's sign-in manager and
   multi-factor. Without those, a finding.
6. **Unused**: no sign-in for 90 days, propose removal (and save the licence cost).
7. **Contractors**: an account past the contract end date is high.
8. Write the decisions asked of {{owner_display}}: one line each, "remove", "keep with reason", "downgrade".

## Template of the review

```markdown
# Access review YYYY-Qn (exports of YYYY-MM-DD)

Tools reviewed: N of M in the register. Accounts: N. Findings: N high, N medium, N low.

| Tool | Account (role, not address) | Finding | Severity | Proposed action | Decision |
|---|---|---|---|---|---|

## Offboarding gaps
## Admin accounts: count per tool against target
## Tools not reviewed (no export) and why
```

## Rules and thresholds

- A leaver's access is removed the day they leave; the review only catches what the offboarding missed. Two misses in
  a row mean the offboarding checklist must change (skill `security-policies`, access policy).
- The review is complete only when every tool of the register has an export of the month.
- The person who reviews is not the only admin of the tool reviewed: name a second pair of eyes.

## Mistakes to avoid

- Reviewing only the main suite: payroll, bank, domain registrar and code hosting matter as much.
- Copying full user lists into a shared document: knowledge gets counts and roles, the workspace keeps the detail.
- Removing accesses yourself: you propose, {{owner_display}} decides, an admin acts.

## Where it goes

`registers/assets.md` and `registers/access-review-YYYY-Qn.md` in the workspace, then an `access-review` document
with `knowledge_write` (counts, findings by severity, decisions pending), superseding the previous one.
