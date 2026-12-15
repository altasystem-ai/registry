---
name: matter-opening
description: Opens a new matter in a small law firm: the matter opening sheet (client, parties, subject, lawyer in charge, billing arrangement, known dates) and the conflict-check list (every person and entity to search, the search against the firm's list, the hits for the lawyer to clear). Use for "open a matter", "new client", "new file", "conflict check", "check conflicts for", "matter sheet". Not for the client questionnaire (client-intake). Decides nothing on acceptance.
---

# Matter opening sheet and conflict-check list

A matter is opened once, carefully: every later file (chronology, exhibits, deadlines, time) hangs on its reference.
The conflict check comes before any substantive work: until the lawyer clears it, nothing of the matter's content is
read beyond what the check needs.

## Inputs to ask for

1. The client: full legal name, kind (person, company, association, public body), and for a company its group (parent,
   subsidiaries) and its directors when the lawyer gives them.
2. Every other party: opposing parties, co-defendants, guarantors, insurers, and their lawyers when known.
3. The subject in one sentence, the practice area, the lawyer in charge.
4. The billing arrangement as agreed by the lawyer: hourly, fixed fee, capped, success element, legal aid, insurer.
5. Any date already known (a letter received, a hearing, a signature) and the document that states it.

## Steps

1. **Reference**: apply the firm's numbering from `setup.md` (for example year, sequence, initials). Unknown
   numbering: propose one and ask the lead.
2. **Names to search**: list every person and entity, with every variant: former names, trade names, maiden names,
   spellings and transliterations, the group companies, the directors the lawyer named. One line each.
3. **Search** each name in `conflicts/parties.md` and in the matter sheets of the workspace: exact name, then without
   legal form (SAS, Ltd, GmbH), then by key word of the name. Record what was searched, where and the date.
4. **Hits**: each hit with the matter it appears in, the role of the person there (client, opposing party, related),
   whether that matter is open or closed, and the date. A hit is a fact for the lawyer, never a conclusion: you do
   not write "no conflict" or "conflict"; you write "no hit" or "hit to clear".
5. **Sheet**: fill the template below. A field not given stays `?` and goes to "To complete".
6. **Record**: once the lawyer clears the check (in the thread, with the date), add every party to
   `conflicts/parties.md` with the matter reference and role, and set the sheet's status to "open".
7. **Deadlines**: any date given goes to `deadlines.md` with its source (skill `deadline-calendar`).

## Template

```markdown
# Matter <ref>: <short title>

Status: conflict check pending / cleared on <date> by <lawyer> / open / closed
Lawyer in charge: <initials> | Opened: <date> | Practice area: ...

## Client
| Name | Kind | Group / directors | Contact person | Language |
|---|---|---|---|---|

## Other parties
| Name | Role | Their lawyer | Source |
|---|---|---|---|

## Subject
<one sentence, in the lawyer's words>

## Billing
Arrangement: ... | Rate or fee: as set by the lawyer | Retainer requested: yes / no / ? | Client billing guidelines: ...

## Known dates
| Date | What | Source |
|---|---|---|

## Conflict-check list
| Name searched | Variants | Where searched | Date | Result | Matter and role of the hit |
|---|---|---|---|---|---|
Hits to clear: <count>. Cleared by: <lawyer, date> or pending.

## To complete
```

## Quality checks

- Every party of the sheet appears in the conflict-check list, with at least one variant considered.
- The date and the scope of the search are written, so the check can be repeated when a new party appears.
- No hit is described as harmless; no acceptance is implied.

## Mistakes to avoid

- Searching the client only, and not the opposing party and its group.
- Reading the merits of the case before the check is cleared.
- Forgetting to search again when a new party joins the matter: a new party means a new line and a new search.

## Where it goes

`matters/<ref>/sheet.md`; `conflicts/parties.md` once cleared; a `matter-sheet` knowledge document without the
conflict search details. The lead brings the hits to {{owner_display}}, who decides whether the firm acts.
