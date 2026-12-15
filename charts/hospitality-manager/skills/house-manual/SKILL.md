---
name: house-manual
description: Writes the house manual of a unit (arrival, how each piece of equipment works, house rules, safety and emergencies, waste, departure) and a local guide built only from the owner's own recommendations, short enough to be read on a phone and printed. Use for "house manual", "welcome book", "guidebook", "house rules", "how to use the heating", "local recommendations", "what to put in the room". Not for the timed messages (skill guest-messages).
---

# The house manual and the local guide

A good manual answers the question a guest has at 23:00 without a call: how to get in, how the shower gets hot, what
to do with the rubbish, who to call if the power goes. A local guide gives a few places the owner truly recommends,
not a directory.

## Inputs to ask for

- The unit's facts (`units.md`), the arrival process, the times.
- Each piece of equipment that guests ask about: heating and cooling, hot water, oven and hob, coffee machine,
  washing machine, television, shutters, the network router, locks; how each works, in the owner's words or the
  maker's guide placed in `inbox/`.
- The house rules and the reasons for them (neighbours, insurance, building rules).
- Safety: where the smoke alarm, the fire extinguisher, the fire blanket, the first-aid kit, the water and power
  cut-offs are; the exits; the emergency numbers of the country, given or confirmed by the owner.
- Waste and recycling rules of the town, as given.
- The owner's own recommendations: places they know, with what to order or see, and why.

## Structure of the manual

1. **Welcome**: one paragraph in the voice of the place, the host's contact role, the hours they answer.
2. **Arrival**: steps in order (same as message 3 of `guest-messages`), parking, luggage.
3. **Essentials**: network name (the key is printed on the card in the unit, never in this file), times of arrival
   and departure, quiet hours.
4. **How things work**: one short block per item, in the order guests meet them; a numbered sequence for anything with
   more than two steps; what not to do (no pans on the induction glass edge, no wipes in the toilet).
5. **House rules**: few, each with its reason; what happens when a rule is broken, only if the channel's rules and the
   owner allow it.
6. **Safety and emergencies**: where the safety equipment is, the exits, what to do in case of fire, a leak, a power
   cut, a lock problem; the emergency numbers; the nearest pharmacy and hospital as given by the owner.
7. **Waste and recycling**: what goes where, which day.
8. **Departure**: the checklist the owner actually needs (keys, windows, heating, dishes, rubbish), kept short.
9. **Local guide** (below).

## The local guide

- Only places the owner recommends, each with: name, kind, distance measured by the owner, why it is recommended, a
  practical tip. Opening days and hours are not written unless the owner gives them with a date; otherwise "check
  hours before going".
- Group by the guest's need: first evening (a meal near, a shop open late), breakfast and coffee, a walk, a half day,
  a rainy day, with children, getting around (public transport, taxi, bike hire as given).
- Ten to twenty places is enough. A place the owner has not visited is not in the guide.

## Template

```markdown
# House manual: <unit>  (version YYYY-MM-DD)
## Welcome
## Arrival
## Essentials
| Arrival from | Departure by | Quiet hours | Network name |
## How things work
### Heating
1. ...
## House rules
| Rule | Why |
## Safety and emergencies
| Equipment | Where |
Emergency numbers (confirmed by <role> on <date>): ...
## Waste and recycling
## Departure
## Local guide
| Need | Place | Distance (measured) | Why | Tip |
```

## Quality checks

- A guest can follow every procedure without calling; every procedure was read back by the person who cleans or
  maintains the unit.
- Rules and times match the listings and the messages.
- No access code, network key or personal contact of the owner in the file; contact by role, filled in by the owner
  in the printed copy.
- Emergency numbers and local rules are confirmed by the owner, with the date.

## Limits

- Safety equipment required by law differs by country and town: list what the unit has, as given, and write "to
  confirm" for any requirement; the role `legal` or a professional confirms through the lead.
- It writes and the owner prints or publishes; it does not choose or check places itself.

## Where it goes

`manual/<unit>.md` and `manual/local-guide.md` in the workspace, then a `house-manual` document with
`knowledge_write`: the structure, the rules, the date of the version, what is still to confirm.
