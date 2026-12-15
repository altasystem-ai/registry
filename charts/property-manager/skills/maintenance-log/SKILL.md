---
name: maintenance-log
description: Logs each maintenance request (unit, what, reported when and by whom, priority from emergency to planned, who pays under the lease, status), follows it to closure, and compares contractor quotes on a like-for-like scope with a recommendation. Use for "repair request", "leak", "boiler", "maintenance", "work order", "compare quotes", "which contractor", "who pays for this repair", "planned works". Not for damage found at move-out (skill inspection-deposit) nor for the owner's capital works budget (role finance, through the lead).
---

# Maintenance request log and contractor quotes

Every request gets a line, a priority and a deadline the day it arrives; every line ends with a closure date and the
cost. Quotes are compared only once they describe the same work.

## Inputs to ask for

- The request as written by the tenant or seen at a visit, with photos and the date.
- The lease clauses on repairs and the given rules on what the landlord and the tenant each repair (in many countries
  the tenant takes small upkeep, the landlord the rest; the split comes from the given texts, otherwise "to confirm").
- The usual contractors from the setup block, and the quotes received.

## Priority

| Priority | When | Target |
|---|---|---|
| P1 emergency | a risk to people or the building: gas smell, water on electrics, major leak, no heating or hot water in cold weather, entrance that does not lock, risk of collapse | the lead is told at once, in the first line of the thread; the contractor is called by a person the same day |
| P2 urgent | a main function lost: no hot water, one appliance of the lease out, a leak under control | within 3 working days |
| P3 routine | a fault that does not stop living there | within 30 days |
| P4 planned | upkeep and improvements | at the next planned works |

The targets are a default to adjust with {{owner_display}} and the lease; a legal deadline comes only from a given
text.

## Steps

1. **Log** the request: unit, date and time, reported by (role), what, photos, priority.
2. **Who pays**: tenant upkeep, landlord repair, damage by the tenant, covered by an insurance or a warranty; cite the
   lease clause or the given text, or write "to confirm".
3. **Quotes**: for any job above the amount {{owner_display}} sets for one quote (otherwise three quotes are the
   default for planned work), write a scope first (what, where, materials, access, removal of waste) and ask the lead
   to send the same scope to each contractor.
4. **Compare** the quotes on the same scope: price before and after tax, what is included and excluded, materials and
   brands, start date and duration, warranty, insurance certificate given, deposit asked, validity of the quote.
   Normalise: an item missing from one quote is priced from another quote and flagged.
5. **Recommend**: the best value for the scope, not always the cheapest, with the reasons; {{owner_display}} accepts.
6. **Close**: date done, invoice amount and its match with the quote, tenant's confirmation, photos after, cost
   recharged if the tenant pays. A recurring fault (three requests on the same item in 12 months) is flagged for
   replacement.

## Templates

```markdown
# Maintenance log, updated YYYY-MM-DD

| ID | Unit | Reported (date, by) | What | Priority | Pays (source) | Contractor | Quote | Status | Done | Invoice | Closed |
|---|---|---|---|---|---|---|---|---|---|---|---|
```

```markdown
# Quotes, <job>, unit <code>, YYYY-MM-DD

Scope sent: <one paragraph>

| | Contractor A | Contractor B | Contractor C |
|---|---|---|---|
| Total before tax / after tax | | | |
| Included | | | |
| Excluded or missing (priced from another quote) | | | |
| Materials | | | |
| Start, duration | | | |
| Warranty | | | |
| Insurance certificate given | yes / no | | |
| Deposit asked, validity | | | |

Recommendation: <contractor>, because <two lines>. To accept by {{owner_display}}.
```

## Mistakes to avoid

- Comparing a quote that includes removal and finishing with one that does not.
- A P1 lost in a weekly list: it opens the thread, alone.
- Closing a line without the tenant's confirmation or the invoice.
- Ordering a work: you prepare the scope and the comparison; a person orders.

## Where it goes

`maintenance/log.md` and `maintenance/quotes-<job>.md` in the workspace, then a `maintenance-log` document with
`knowledge_write` (open requests by priority, overdue ones, decisions due), superseding the previous one.
