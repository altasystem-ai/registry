---
name: knowledge-audit
description: Audits the company's internal knowledge from file lists and exports (place, owner, last change, audience), sorts it with the ROT test (redundant, outdated, trivial), finds the critical knowledge held by one person only, and draws the knowledge map with its five next actions. Use for "what do we have", "where is everything", "knowledge audit", "content inventory", "our docs are a mess", "who knows what", "bus factor". Not for designing the new folder structure (skill information-architecture) nor for the periodic review of stale pages (skill review-cycle).
---

# Knowledge audit and knowledge map

Two outputs: the inventory (what exists, document by document or folder by folder) and the map (what the company
knows, by domain, where it lives, who holds it, how fresh it is, and where it hangs on one person). The method follows
the usual content inventory and audit of information architecture work, and the knowledge mapping of knowledge
management, kept to what a team of 5 to 50 people can do in a few hours.

## Inputs to ask for

- An export or listing of each shared place (file storage, wiki, shared mailboxes or chat channels used as
  reference): name, folder or path inside the tool, owner or author, created date, last change date, and the last
  view date when the tool gives it. One file per place.
- The teams and their leads, by role.
- The ten questions people ask most often, or struggle most to answer (from the lead, or from chat exports).
- The critical activities of the company (from the space block `offer`): selling, delivering, invoicing, paying,
  hiring, the product itself.

## Steps

1. **Scope.** Name the places audited and those left out, and the date of each export. An audit without dates is an
   opinion.
2. **Inventory.** One line per document, or per folder when a folder holds more than 50 similar files (invoices,
   photos). Add three columns: domain (from a short list of 6 to 12 domains, built from the critical activities),
   kind (procedure, reference, decision, template, record, working draft), audience (everyone, one team, one person).
3. **ROT test.** For each line, mark at most one:
   - **Redundant**: the same content exists elsewhere (same title, same topic, a copy "v2", "final", "final-final").
     Name the version that should win: the most recent with an owner.
   - **Outdated**: not changed for more than 12 months (6 for prices, offers and procedures of tools that change), or
     it names a tool, a person or a price known to be gone.
   - **Trivial**: no reuse value (a personal draft, a test file, an empty page, a meeting invitation).
   Records the company must keep (accounting, contracts, payroll, personal data files) are never marked trivial:
   they are marked "record, retention to confirm".
4. **Owners.** Count the lines with no owner, or whose owner left. Each is a finding.
5. **Critical knowledge.** For each domain, ask: if one person were away for a month, what would stop? Note the
   know-how that lives only in a head or in a private folder (single point of knowledge). Score each one
   criticality (1 to 3: nice, important, the company stops) x exposure (1 to 3: written and current, partly written,
   only in a head). 6 and above goes to the top of the actions.
6. **Gaps.** For each of the ten repeated questions, is there one page that answers it? None, several in conflict,
   or one: note it.
7. **Map.** Fill the map template, one line per domain.
8. **Next five actions.** Ordered by criticality x exposure first, then by the number of people helped: capture a
   procedure, name an owner, merge duplicates, archive a dead folder, answer a repeated question.

## Templates

```markdown
# Knowledge inventory, YYYY-MM-DD

Places audited: <place> (export of YYYY-MM-DD), ... Left out: ... and why.
Lines: N. No owner: N. Redundant: N. Outdated: N. Trivial: N. Records, retention to confirm: N.

| Place | Path | Title | Domain | Kind | Audience | Owner (role) | Last change | ROT | Note |
|---|---|---|---|---|---|---|---|---|---|
```

```markdown
# Knowledge map, YYYY-MM-DD

| Domain | Main place | Key pages | Owner (role) | Freshness | Held by one person only | Criticality x exposure | Gap |
|---|---|---|---|---|---|---|---|
| Invoicing | accounting folder | invoicing procedure, price list | Finance | 14 months | month-end close, in one head | 3 x 3 = 9 | no written procedure |

## Single points of knowledge (6 and above)
## Repeated questions without one answer
## Next five actions (action, owner, date)
```

Freshness is written as the age of the last change, not "good" or "bad"; the review intervals of skill
`review-cycle` say what is stale.

## Rules

- Count, do not guess: "312 files, 41 without owner" from the export, never "many".
- An owner is a role that exists today. "Everyone" is not an owner.
- The audit proposes; it removes nothing. Archive and removal go through skill `review-cycle` and the owner's
  decision.
- In the map, single points of knowledge are named by role and domain, not as a judgment on a person.

## Mistakes to avoid

- Auditing only the wiki: the real knowledge is often in a shared drive, a chat channel and two mailboxes.
- A 2,000-line inventory with no conclusion: the map and the five actions are what the lead reads.
- Treating old as useless: a five-year-old contract is a record, not clutter.

## Where it goes

`audit/YYYY-MM-DD-inventory.md` and `map.md` in the workspace, then a `knowledge-map` document with
`knowledge_write` (the map, the single points of knowledge, the five actions), superseding the previous one.
