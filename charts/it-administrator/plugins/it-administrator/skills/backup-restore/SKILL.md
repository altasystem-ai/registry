---
name: backup-restore
description: Writes the backup plan of the company's own data (shared files, mail and suite data, laptops, accounting and other tools that hold data, the network box settings) against the 3-2-1 rule, with the restore point and restore time aimed at for each, then sets the restore test schedule and keeps the restore test log from the results people report. Use for "are we backed up", "backup plan", "3-2-1", "test a restore", "what if the laptop is stolen", "is our cloud data backed up", "ransomware recovery of files". Not for the recovery of production software and servers (role reliability) nor for the security score (role security).
---

# Backup plan and restore test log

A backup that was never restored is a hope, not a backup. The plan says what is copied, where, how often and how fast
it comes back; the log proves it, one dated test at a time.

## Inputs to ask for

- The list of places where company data lives: suite (mail, calendar, documents), shared file storage, laptops,
  accounting and payroll tools, sales and project tools, the website, a local server or network storage if any.
- How each is backed up today: tool, destination, frequency, retention, who receives the reports.
- The backup reports or screenshots of the last month, and the date and result of the last restore.
- How long the company can work without each kind of data, and how much work it can afford to redo (ask the owner).

## The rule

**3-2-1**: at least 3 copies of the data (the original and 2 backups), on 2 different kinds of storage, with 1 copy
away from the office. Current practice adds **1 copy offline or immutable** (cannot be changed or deleted for a set
period, so ransomware cannot reach it) and **0 errors** on the last verified restore: 3-2-1-1-0.

Two words to fix with the owner for each kind of data:

- **Restore point aimed at (RPO)**: how much recent work may be lost. A nightly backup means up to one day.
- **Restore time aimed at (RTO)**: how long until people can work again with the data.

Note for tools hosted by a vendor (suite, accounting, sales): the vendor keeps the service running, but under most
terms a deletion, an overwrite or ransomware synced from a laptop is the customer's problem. The plan says, for each
tool, whether a separate backup exists, and if not, that the risk is accepted by the owner with a date.

## The plan

```markdown
# Backup plan, updated YYYY-MM-DD

| Data | Where it lives | Owner (role) | Copy 1 (tool, place, frequency, retention) | Copy 2 (tool, place, frequency, retention) | Offsite | Offline or immutable | RPO aimed | RTO aimed | Last restore test | Result | Gap |
|---|---|---|---|---|---|---|---|---|---|---|---|
```

Typical starting point for a small company, to adapt: shared files and suite data backed up daily by a separate tool
to another provider, retention 30 days of daily and 12 monthly copies; laptops hold no file that is not synced or
backed up; accounting data exported monthly to the backup storage; the network box settings exported after each change.

## Restore test schedule

| Test | Frequency | Pass when |
|---|---|---|
| Restore one file from last week | monthly | the file opens and is the right version |
| Restore a full folder or mailbox to another place | quarterly | complete, within the RTO aimed |
| Rebuild one laptop from scratch and restore its user's files | yearly, or at each new standard configuration | the person can work within the RTO aimed |
| Restore a tool's export into a test space | yearly for each critical tool | the data is readable and complete |

Each kind of data is tested at least once a year. The person who runs the test is not always the same.

## The restore test log

```markdown
| Date | Data tested | Copy used | What was restored | Time taken | Result (pass, partial, fail) | Problem found | Action, owner, due | Tested by (role) |
|---|---|---|---|---|---|---|---|---|
```

You never write "pass" yourself: the result comes from the person who ran the test, with its date.

## The review, step by step

1. List every place data lives; a place with no line in the plan is a gap.
2. For each line, check 3 copies, 2 kinds of storage, 1 offsite, 1 offline or immutable.
3. Compare the frequency to the RPO aimed and the last test's time to the RTO aimed.
4. Read the reports of the last month: a failed or missing report not followed by a success is a finding.
5. List the tests overdue against the schedule.
6. Rank the gaps by the damage if the data were lost today; the first three go into the thread with their cost.

## Mistakes to avoid

- Taking sync for backup: a deleted or encrypted file is synced too.
- Keeping the only backup reachable from the same accounts as the data.
- Forgetting the backup of the backup tool's own settings and the way to sign in to it when the office is lost.
- Reporting "backups OK" from reports alone, with no restore in the last twelve months.

## Where it goes

`backup/plan.md` and `backup/restore-log.md` in the workspace, then a `backup-status` document with `knowledge_write`
(coverage per kind of data, last test and result, gaps and the decisions asked), superseding the previous one. The
role `security` reads it for its baseline.
