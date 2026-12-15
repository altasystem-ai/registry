---
name: joiner-leaver
description: Writes and keeps the arrival, move and departure checklists for accounts, licences, devices and files (joiners, movers, leavers), with the role kits that say which tools each role gets, then prepares the checklist of one person with each step, who does it and its date, and closes it with a dated line. Use for "someone starts Monday", "new hire setup", "onboarding IT", "someone is leaving", "offboarding", "change of role", "get the laptop back", "close the accounts". Not for the quarterly access review (role security) nor for the human side of onboarding (role people).
---

# Arrival, move and departure checklists

Three events, one standard checklist each, and a role kit per role. Each person's arrival or departure is a copy of
the standard, ticked with dates, then closed. A step without a date is not done.

## Inputs to ask for

- The event (arrival, move, departure), the role, the team, the manager (role), the date and, for a departure, the
  last working day and the kind of departure (planned, immediate).
- The role kit (below); if missing for this role, draft it and ask the manager to confirm.
- The device inventory (skill `device-inventory`) and the software register (skill `software-register`).
- The security rules given by the role `security` (sign-in, devices, removal delays), if the space has it.

## The role kit

```markdown
# Role kit: <role>, confirmed by <manager role> on YYYY-MM-DD

| Tool | Access level (user, editor, admin) | Groups and shared folders | Licence plan | Why the role needs it |
|---|---|---|---|---|
Device: <standard configuration of skill it-purchase>. Phone: yes or no. Other: <badge, keys, printer>.
```

Least privilege: the kit gives what the role needs to work, nothing "just in case". Admin rights are never in a kit;
they are asked one by one, with a reason, to the owner of the tool.

## Arrival, step by step (start 5 working days before the first day)

1. D-5: confirm the role kit with the manager; check a seat is free or approve one more (cost in the thread).
2. D-5: pick the device from the spares or order it (skill `it-purchase`); record the tag against the person.
3. D-3: a person with the rights creates the main account in the suite and the accounts of the kit, using the
   company sign-on where the tool allows it; adds the person to the groups, not to individual shares.
4. D-2: the device is prepared to the standard: updates, encryption on, management console enrolled, standard apps.
5. D-1: the first sign-in method is handed over in person or by a separate channel agreed with the security role.
6. Day 1: the person signs in, enrols multi-factor and the sign-in manager (skill `sign-in-rollout`), and reads the
   short welcome how-to (skill `helpdesk-kb`): where files live, how to ask for help, how backups work.
7. Day 5: check that every tool of the kit opens; tick the checklist; record the seats in the register.

## Move (change of role or team)

Apply the new role kit, then remove what the old one gave and the new one does not. The removal is the step most
often forgotten: it is written first in the checklist, not last.

## Departure, step by step

1. As soon as the date is known: list the accounts, licences, devices, shared files and anything owned by the person
   (documents, calendars, shared drives, admin rights, domains, subscriptions paid on a personal card).
2. Before the last day: the manager names who takes over the files, the mailbox and the shared items; ownership is
   moved before the account is closed.
3. Last day, at the end of the day (immediately for an immediate departure): a person with the rights disables the
   main account, ends active sessions, removes the person from shared accounts and changes the sign-in of any shared
   account the person knew (the security role is told), and removes the device from the person.
4. Same day: devices returned and checked against the inventory, with their tag; a missing device is a finding for the
   role `security`.
5. Within 7 days: licences removed or reassigned in each tool; mail kept or redirected for the period the owner set.
6. Within 30 days: the account is deleted or archived according to the retention the owner set; the device is wiped
   and reassigned or retired (skill `device-inventory`).
7. Close the checklist: every step dated, the open points named.

## Template of one checklist

```markdown
# <Arrival | Move | Departure>: <role>, <team>, date YYYY-MM-DD

| Step | Tool or item | Who does it (role) | Due | Done on | Note |
|---|---|---|---|---|---|

Devices: <tags>. Seats added or removed: <count per tool>. Open points: <list or "none">.
Closed on YYYY-MM-DD by <role>.
```

## Rules and thresholds

- A departure is closed only when every account of the kit and every tool of the register has been checked, not only
  the main suite: payroll, bank, domain, code hosting, social accounts and the tools paid on a card are the usual gaps.
- Two departures in a row with the same missed step mean the standard checklist changes; say so to the security role.
- A checklist names roles and first names in the workspace only; knowledge gets counts and dates.

## Mistakes to avoid

- Closing the main account before moving ownership of files: some tools delete what the account owned.
- Writing any first sign-in detail or recovery code in the checklist: it says "handed over on YYYY-MM-DD", nothing more.
- Treating a move as an arrival only: the old access stays and piles up.

## Where it goes

`people/checklists.md` (standards and role kits) and `people/YYYY-MM-DD-<role>-<event>.md` in the workspace. The
seats added or removed update `software/register.md`; the device moves update `inventory/devices.md`.
