---
name: information-architecture
description: Designs the structure of the company's shared space (top level by team or by activity, three levels at most), the naming rules for folders, files and pages, the minimal metadata, and a step-by-step move plan, then tests it on the ten documents people search for most. Use for "reorganise the drive", "folder structure", "naming convention", "how should we name files", "nobody finds anything", "wiki structure", "where should this go". Not for listing what exists (skill knowledge-audit) nor for the public documentation of the product (the technical writer).
---

# Structure and naming rules of the shared space

A structure people can guess and names people can search. The method uses the classic tools of information
architecture (organisation scheme, labelling, findability test) at the scale of a small company: one page of rules,
not a taxonomy project.

## Inputs to ask for

- The current folder tree or page tree, exported as text, with counts per folder if possible.
- The tool or tools used, and what each is for (files, wiki, chat). One kind of content, one home.
- The teams, and the ten documents people search for most (from the lead or the audit).
- What goes wrong today: lost files, duplicates, private folders, long names, version chaos.
- The knowledge map (skill `knowledge-audit`), if it exists.

## Steps

1. **Choose the organisation scheme of the top level.** One of:
   - **by activity** (sell, deliver, finance, people, product, company): stable when teams change; the default for a
     small company;
   - **by team**: clear when teams are stable and rarely share documents;
   - **by client or project**, only under an activity, never at the top.
   Write why in one line. 5 to 9 top-level folders, plus one `Archive` and one `Inbox` for files waiting to be filed.
2. **Depth.** Three levels at most before the file. A deeper need becomes a naming rule or a metadata field.
3. **Labels.** Each folder name is a plain noun from the company's glossary (skill `glossary`), the same in every
   place: if it is "Clients" in the drive, it is "Clients" in the wiki. No personal folders in the shared tree; a
   person's drafts stay in their own space.
4. **Naming rules.** Write the pattern and three real examples for each kind of document. Default patterns:
   - dated records: `YYYY-MM-DD <subject> <kind>` (dates in ISO 8601, so files sort by date);
   - living documents: `<subject> <kind>` with no date and no "v2" or "final" in the name; the version lives in the
     page's change table or the tool's history;
   - client or project documents: `<client or project code> <subject> <kind>`;
   - no special characters that break in other systems (slash, colon, question mark, quotes), no leading spaces, at
     most about 60 characters;
   - one language for names, stated in the rules.
5. **Metadata.** At most four fields on every living page: owner (role), last reviewed date, review interval, status
   (draft, current, archived). Where the tool has no fields, a header line at the top of the page.
6. **Findability test.** For each of the ten most searched documents, write the path a newcomer would try first. If
   the path is not where the document lands in the new structure, change the structure or the label, not the
   newcomer. Ask the lead to run it with two people from different teams; count the right first tries (for example
   8 of 10).
7. **Move plan.** Ordered steps, by top-level folder: what moves where, what is renamed, what goes to `Archive`, who
   does it, when, and how links and shared access are checked after. Records under a retention rule move as they are,
   never renamed in a way that loses their date.

## Template of the rules

```markdown
# Structure and naming rules, version 1.0, YYYY-MM-DD

Owner: <role>. Review: every 6 months.

## Top level (by activity, because ...)
| Folder | What goes in | What does not | Owner (role) |
|---|---|---|---|

## Naming
| Kind of document | Pattern | Examples |
|---|---|---|
| Meeting notes | YYYY-MM-DD <team> meeting notes | 2026-03-04 sales meeting notes |

## Metadata on every living page
Owner, last reviewed, review interval, status.

## Where does it go? (five questions to ask)
## Changes
| Date | Version | What changed | Why |
```

## Template of the move plan

```markdown
# Move plan, YYYY-MM-DD

| Step | From | To | Rename | Archive | Done by (role) | Date | Check after |
|---|---|---|---|---|---|---|---|

Decisions asked of the owner:
Findability test: N of 10 right first tries (before), N of 10 (after).
```

## Rules

- The rules fit on one page. A rule nobody remembers is removed.
- One kind of content has one home; other places link to it.
- The structure is changed by its owner, through a new version of the rules, never folder by folder in silence.
- You move nothing: the plan is carried out by a person the lead names, after {{owner_display}} agrees.

## Mistakes to avoid

- Mirroring the organisation chart of the day: it changes faster than the activities.
- A "Misc" or "Other" folder: it becomes the biggest one in a year.
- Moving everything in one day without the test: links break and people stop trusting the space.
- Dates written the local way (04/03/26): they sort wrongly and mean different days in different countries.

## Where it goes

`structure/naming-rules.md` and `structure/YYYY-MM-DD-move-plan.md` in the workspace, then a `naming-rules` document
with `knowledge_write` (the top level, the naming patterns, the metadata), superseding the previous one.
