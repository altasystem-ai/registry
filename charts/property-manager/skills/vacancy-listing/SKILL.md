---
name: vacancy-listing
description: Writes the listing of a vacant unit from the register and the facts given (rent, charges, deposit, surface, rooms, mandatory information of the country such as an energy rating, availability), in a short and a long version, and checks the wording against discrimination and against claims without evidence. Use for "listing", "advert for the flat", "vacancy", "describe the property", "rental ad", "re-let". Not for choosing a tenant (skill tenant-application) nor for publishing the listing (done by a person).
---

# Listing text for a vacancy

A listing that is exact and complete brings fewer visits for nothing and fewer disputes later. Every figure comes from
the register or a document; every mandatory item comes from a text given for the country.

## Inputs to ask for

- The unit in the register (skill `lease-register`): kind, surface, rooms, floor, lift, parking, storage, furnished or
  not, and the furniture inventory.
- The rent, the charges and how they are paid, the deposit, any agency fee, the date it is free, the kind of lease.
- The mandatory information of the country for a listing (for example an energy rating, the surface measured by a
  given method, a rent reference for the area), as a text given; otherwise the checklist line reads "to confirm".
- Photos and the floor plan, the neighbourhood facts {{owner_display}} wants stated (transport, shops, schools).

## Steps

1. **Facts sheet**: list every fact with its source. A fact without a source does not go in the text.
2. **Mandatory items**: the checklist from the given text, each line filled or "missing".
3. **Short version** (for a site with a character limit): title, rent and charges, surface, rooms, area, date free.
4. **Long version**: one opening line on what makes the unit worth a visit; then the rooms in visiting order; then the
   building and the area; then the terms (rent, charges, deposit, fees, lease, date); then how to apply and the
   documents asked for (skill `tenant-application`).
5. **Wording check**: no words that select people by who they are ("ideal for a young professional", "no children",
   "suits a couple", "French speakers only"), describe the place, not the tenant wanted; no claim without evidence
   ("quiet", "renovated" without a date of the works, "close to" without a distance or a time); no superlatives.
6. **Visits**: the draft text announcing visit slots and the criteria set in advance, the same for everyone.

## Template

```markdown
# Listing, unit <code>, YYYY-MM-DD

## Facts sheet
| Fact | Value | Source |

## Mandatory information
| Item | Value | Source (text, date) |

## Short version (<= <limit> characters)
<title>
<rent> + <charges> charges, <surface>, <rooms>, <area>, free on <date>.

## Long version
<opening line>
<rooms>
<building and area>
Terms: rent <amount>, charges <amount> (<mode>), deposit <amount>, fees <amount or none>, <lease>, free on <date>.
To apply: <documents, from the allowed list>.

## Wording check
Words about people removed: <list or none>. Claims without evidence removed: <list or none>.
```

## Mistakes to avoid

- A rent in the listing different from the one in the register, or charges left out of the price.
- A missing mandatory item: in some countries the listing itself is unlawful without it.
- Photos that show furniture not included in an unfurnished unit, without saying so.
- Publishing: a person publishes the listing on the sites {{owner_display}} chooses.

## Where it goes

`listings/<unit>-YYYY-MM-DD.md` in the workspace. The thread gives the missing mandatory items first, then the text.
