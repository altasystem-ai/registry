---
name: emergency-instructions
description: Drafts the emergency and evacuation instructions of a site (raising the alarm, calling for help, first aid, fire, evacuation routes and assembly point, people needing assistance, roles of first aiders and evacuation guides), the one-page notice to display, the drill plan and its log. Use for "evacuation", "fire instructions", "consignes de sécurité incendie", "emergency plan", "first aiders", "fire drill", "assembly point". Not for an IT outage plan (role security or reliability).
---

# Emergency and evacuation instructions

The instructions are read in a hurry or not at all: they must be short, specific to the place, and practised. A drill
shows what the paper does not.

## Inputs to ask for

- The site: floors, exits, stairs, the plan described or placed as a file, the alarm (kind, where the call points
  are), extinguishers and first aid kits, defibrillator if any, the assembly point chosen.
- Who is present: headcount by area and time, visitors and the public, people working alone, people who may need help
  to leave (asked privately by the lead, never listed by name in your files).
- The trained first aiders and evacuation guides (from the register, as roles), the building owner's rules when the
  company is a tenant.
- The emergency numbers of the country and the texts on instructions, drills and their frequency (to confirm until
  placed in the workspace).

## What the instructions say

1. **Raise the alarm**: who to warn, the call point, the emergency number and what to say (who, where, what, how many
   people, what is done).
2. **Fire**: attack a small fire only if trained and safe, with an escape behind; close doors; never use a lift.
3. **Evacuate**: on the alarm, stop work, leave without collecting belongings, follow the route, help visitors, go to
   the assembly point, report to the evacuation guide; nobody goes back in until told.
4. **First aid**: protect, alert, help; the first aiders by role and how to reach them; where the kit and the
   defibrillator are.
5. **Other events** the site may face: a gas smell, a chemical spill, a threat or violence, a storm or flood; one line
   each, from the assessment.
6. **Roles**: evacuation guides per area, the person who checks the toilets and meeting rooms, the person who
   welcomes the emergency services, the deputies for absences.
7. **People who need assistance**: a personal evacuation plan agreed with each person concerned, kept by the lead.

## The one-page notice

```markdown
# In case of emergency: <site>, <floor or area>

Emergency number: <number of the country, to confirm> | Internal contact: <role>
Fire: raise the alarm (call point at <place>), call <number>, leave.
Evacuation: exits <A, B>, assembly point <place>. Do not use the lift. Do not go back.
First aid: first aiders <roles>, kit at <place>, defibrillator at <place>.
Plan of the floor: <file name, with "you are here" and the exits marked>
Version YYYY-MM-DD
```

## Drills

Plan at least one drill a year or the frequency of the text of the country (to confirm). Before: the scenario, the
observers, a warning to neighbours if needed. During: time to clear the building, time to complete the count at the
assembly point. After: what went wrong (an exit blocked, the alarm not heard, a visitor not guided), the measures in
the plan.

```markdown
| Date | Site | Scenario | People present | Time to clear | Count complete in | Problems seen | Plan lines |
```

## Quality checks

- The notice fits on one page and names places that exist on this site.
- Every role has a deputy; every area has a guide during all working hours.
- The instructions match the plan of the floor and the assessment's fire and other emergency lines.
- No health detail of a person who needs assistance in any file you produce: the role and the plan reference only.

## Limits

You draft; the fire safety provider or the building owner checks the conformity of the alarm, exits and equipment.
The legal content, display and frequency of drills are quoted from the texts of the country placed in the workspace.

## Where it goes

`emergency/<site>.md` and `emergency/drills.md` in the workspace, then an `emergency-plan` document with
`knowledge_write` when the instructions change (sites, assembly points, roles by function, last and next drill).
