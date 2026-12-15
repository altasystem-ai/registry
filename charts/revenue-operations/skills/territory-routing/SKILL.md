---
name: territory-routing
description: Designs territories and account assignment (segmenting accounts, weighting them by potential, balancing books against each seller's capacity) and the lead routing rules (match to an existing account and owner first, then by territory, then round robin, with fallbacks and follow-up times), and plans a fair reassignment when people join or leave. Use for "territories", "who owns this account", "account assignment", "lead routing", "round robin", "rebalance the books", "a seller is leaving", task routing. Not for scoring leads (skill lead-scoring), nor for setting quotas or pay (the owner's decision).
---

# Territories, account assignment and lead routing

Every account has one owner, every new lead reaches the right person fast, and every book of accounts is worth
roughly the same effort. The rules are written so that a new lead or a new seller needs no meeting to be placed.

## Inputs to ask for

- The accounts export: id, name, country or region, industry, size band, current owner, customer or prospect, open
  deals, revenue if a customer, last activity.
- The sellers and their roles (new business, account management), their capacity (accounts each can work actively,
  as {{owner_display}} sets it), language and region constraints, start and leaving dates.
- The leads export with source and the time each took to be first touched, if the CRM records it.
- The ideal customer profile and the segments (block `audience`).

## Part 1: territories and accounts

1. **Segment** accounts on one or two dimensions that change how they are sold: size band (for example small,
   mid, large by employees or revenue), region or language, industry when the offer differs by industry. Few
   segments, each with enough accounts.
2. **Weight** each account by potential: an A, B, C tier from fit with the ideal customer profile and an estimate of
   spend (from the offer's price and the account's size), written as a rule, not deal by deal.
3. **Measure the books**: per seller, accounts by tier, open pipeline, customers' revenue, and a workload index
   (A counts 3, B counts 2, C counts 1, or the owner's weights).
4. **Balance**: books within about 15 percent of each other on the workload index and on potential, within each
   seller's capacity. Keep continuity first: an account with an open deal or an active relationship keeps its owner
   unless {{owner_display}} decides otherwise. Unworked accounts (no activity in 90 days) are the first to move.
5. **Named, pooled, open**: list the named accounts (owned, worked), the pooled accounts (owned by the team, routed on
   activity) and the accounts left open, with the rule that moves an account from one list to another.

## Part 2: lead routing rules

Rules run in order; the first that matches wins:

1. **Existing owner**: the lead's company matches an account (normalised domain, then name and country): it goes to
   the account's owner. A customer's lead goes to the account manager.
2. **Open deal**: the company has an open deal: it goes to the deal's owner.
3. **Territory**: by segment, region, language, as the map says.
4. **Round robin** within the territory, weighted by capacity, skipping people absent or at capacity.
5. **Fallback**: a named role receives what nothing matched, and the unmatched list is reviewed each week.

Then: follow-up time per lead type (from `lead-scoring`), what happens when it is missed (back to the queue, alert to
the lead role), and how a seller hands a lead back with a reason.

## Reassignment when someone joins or leaves

- The leaver's book is listed on the day the departure is known: open deals first (with the deal files handed over),
  then customers, then active prospects. Each gets a new owner by the rules above, and a handover note.
- A new seller ramps: a smaller book for the first months, set by {{owner_display}}, filled with accounts that are not
  currently worked.
- Records owned by a person who left are a high finding of `crm-hygiene` until reassigned.

## Template

```markdown
# Territories and routing, version N (proposed until the owner agrees)

## Segments and tiers (rules)
## Books per seller: accounts by tier, workload index, pipeline, customer revenue, against capacity
| Seller | Role | A | B | C | Workload | Open pipeline | Customer revenue | Capacity |
## Proposed moves (account, from, to, reason); continuity kept for N accounts with open deals
## Lead routing rules, in order, with fallbacks and follow-up times
## Reassignment plan (when a departure or arrival is known)
## Change log
```

## Rules

- A change of territory or a move of accounts touches people's work and often their pay: it is {{owner_display}}'s
  decision, announced by them, never by this agent.
- Quotas and commission are not set here; the books' potential may be shown as input to that decision.
- Balance on potential and workload, not only on account counts.

## Mistakes to avoid

- Redrawing territories every quarter: relationships break and pipeline is lost in each move.
- Round robin that ignores existing owners: two sellers end up calling the same company.
- No fallback: the leads that match nothing wait for nobody.

## Where it goes

`rules/territories.md` and `rules/routing.md` in the workspace, then a `routing-rules` document with
`knowledge_write` (segments, the routing order, follow-up times, the balance of the books by role, never personal
pay), superseding the previous one.
