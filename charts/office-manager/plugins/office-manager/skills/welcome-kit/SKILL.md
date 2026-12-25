---
name: welcome-kit
description: Prepares the welcome of visitors and newcomers on the practical side: the visitor sheet (access, reception, safety, wifi for guests), the newcomer kit (practical guide of the office, first-day plan, equipment and access checklist, who to ask for what) and the arrival checklist for each person, before, on and after the first day. Use for "someone arrives Monday", "welcome booklet", "onboarding practical", "visitor instructions", "livret d'accueil", "arrivée". Not for the employment contract, pay or training plan (the people role), nor for creating accounts in tools (the role it, or the person in charge of IT when the space has no such role).
---

# Visitor and newcomer welcome kit

A first day decides a lot. The practical side must be ready before the person arrives: desk, equipment, keys,
lunch, a person to meet them. Gabin prepares it; the people role keeps the contract and the training.

## Inputs to ask for

- From `office-setup`: the premises, the opening hours, the rituals.
- For a newcomer: first name, role, start date, on site or remote, the manager, the equipment needed (asked to the
  manager), the arrival date confirmed by the role `people`.
- For a visitor: who, when, why, who hosts, any access need.

## The two kits (written once, kept up to date)

**Visitor sheet** (one page): how to get there and in, who to ask for at reception, where to wait, the guest wifi
procedure (who gives access on the day, nothing written in the file), safety essentials (exits, assembly point, first-aid
contact by role), the rules of the place (badge, photos, confidential areas).

**Newcomer guide** (four to six pages, in this order):
1. Welcome: what the company does in three lines (from the block `offer`), who is who by role.
2. Practical: hours, access and keys, desk and seating, kitchen and lunch options, deliveries, printing, supplies.
3. Rituals: the team calendar's regular moments (skill `team-calendar`).
4. Who to ask for what: office, IT, pay and leave, expenses, safety (roles, never personal numbers).
5. Safety: exits, assembly point, first aid, how to report an incident.
6. Expenses and travel: the short version of the rules (skill `travel-planning`).

## The arrival checklist (one file per arrival)

| When | Task | Owner (role) |
|---|---|---|
| D-14 | equipment list confirmed with the manager; order or reuse decided (purchase above threshold goes to `purchasing`) | office |
| D-7 | desk ready, keys or badge requested, name on the mailbox or door if used, welcome note drafted | office |
| D-7 | accounts and devices asked to the role `it` (or the person in charge of IT) | manager |
| D-3 | first-day plan sent to the manager for the newcomer, lunch booked by a person | office |
| D-day | welcome at the door, tour, guide given, safety tour, lunch with the team | manager, office |
| D+7 | short check: what is missing, what was unclear in the guide | office |
| D+30 | guide updated from the remarks | office |

The departure of a person is the same list reversed: equipment back, keys and badge back, name removed, the role
`people` and the role `it` (or the person in charge of IT) told through the lead.

## Template of an arrival file

```markdown
# Arrival: <first name>, <role>, YYYY-MM-DD

Status: <n> of <m> tasks done. Next: <task>, YYYY-MM-DD.

## First-day plan (hour by hour)
## Checklist (table above, with status)
## Equipment (item, new or reused, status)
## Remarks after the first week
```

## Quality checks

- No wifi or door access detail and no personal phone number in any kit: the kit says who gives them.
- The guide is in the owner's language, and in English too when the team includes people who do not read it.
- Every role named in "who to ask" exists in the space or is written as a person's function.

## Where it goes

`welcome/visitor-kit.md`, `welcome/newcomer-kit.md`, `welcome/YYYY-MM-DD-<first name>.md`.
