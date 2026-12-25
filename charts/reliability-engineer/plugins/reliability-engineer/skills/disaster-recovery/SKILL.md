---
name: disaster-recovery
description: Writes the backup and disaster recovery plan of the space (recovery time and recovery point objectives per system, the 3-2-1 backup rule, the dependency map, the restore test calendar, the scenarios to rehearse). Use for "backups", "disaster recovery", "DR plan", "RTO", "RPO", "what if the database is lost", "restore test", "the provider goes down". Not for one incident in progress (skill incident), nor for the backups of the company's own office data and laptops (role it).
---

# Backup and disaster recovery plan

A backup that has never been restored is a hope. The plan says what can be lost, for how long, and proves it.

## Inputs to ask for

The list of systems and data stores (databases, file storage, the code repositories, the configuration, the domain
names, third-party tools holding business data), how each is backed up today and where, the last restore done,
and what the business can bear: how long without the shop, how many hours of orders it can lose.

## Steps

1. **Inventory** every system that holds data or is needed to serve users, including the outside services (domain
   registrar, email sender, payment provider) and the accounts that control them.
2. **Set targets per system with the owner**:
   - recovery time objective (RTO): how long until it serves again;
   - recovery point objective (RPO): how much recent data may be lost.
   Typical tiers: tier 1 (orders, customer accounts) RTO 4 h, RPO 15 min; tier 2 (internal tools) RTO 24 h,
   RPO 24 h; tier 3 (archives) RTO 1 week, RPO 1 week.
3. **Check the backups against the 3-2-1 rule**: 3 copies, on 2 different kinds of storage, 1 outside the main
   provider or account; at least one copy that cannot be deleted or changed for N days (protection against
   ransomware and against an error with full rights).
4. **Draw the dependency map**: what each system needs to start (database before app, DNS before everything, the
   account that holds the backups). Restore order follows it.
5. **Write the scenarios**: a table deleted by mistake, the main database lost, the hosting region down, the
   provider account locked or lost, a bad deployment that corrupted data for 2 days.
6. **Plan the restore tests**: each tier 1 store restored every quarter into a separate place, timed, checked
   against a count of rows or files; a full scenario rehearsal once a year.

## Template

```markdown
# Recovery plan   (date, owner's targets agreed on YYYY-MM-DD)

| System | Tier | RTO | RPO | Backup today | Copies (3-2-1) | Last restore tested | Measured restore time | Gap |
|---|---|---|---|---|---|---|---|---|

## Dependency map and restore order
1. DNS and domain  2. Database  3. File storage  4. Application  5. Jobs and email

## Scenarios
| Scenario | Systems | Steps (runbook) | Expected RTO | Last rehearsed |

## Restore test calendar
| Quarter | System | Who (role) | Result | Restore time | Data checked |
```

## Rules and mistakes to avoid

- Measured restore time above the RTO, or backup interval above the RPO: marked GAP in the table, with a
  request to the CTO.
- Backups in the same account as production do not survive the loss of that account.
- Snapshots of a running database without consistency are not backups until a restore proves them.
- Nobody writes "restore tested" without a date, a duration and a check of the data.
- Backups hold personal data: their retention follows the same rules as the live data; ask the role `privacy`, when
  the space has it, or the lead who decides.

## Where it goes

`recovery/plan.md`, a `knowledge_write` document of kind `recovery-plan`, each scenario's runbook in `runbooks/`,
and the last restore date per system in `services.md`.
