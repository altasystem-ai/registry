---
name: funding-watch
description: Keeps the funding watch sheet (one line per scheme or call, taken from a dated text the lead dropped in the workspace), sorts each call by fit with the structure's projects on five questions, and keeps the calendar of calls, deadlines, internal dates and reporting dates. Use for "funding watch", "which grants could we get", "calls for projects", "subsidies calendar", "deadlines", "veille des financements", "appels à projets", "calendrier des aides". Not for checking one call in detail (skill eligibility-check) nor for searching the web (the lead fetches the texts).
---

# Funding watch and the calendar of calls

The watch sheet answers three questions at any time: which money is open to the structure, for which project, and
what must happen by when. It is built only from texts in the workspace, each with its date. You do not search the web
and you do not list schemes from memory: when the sheet has a gap (a funder the setup names but no text covers), you
ask the lead for the text.

## Inputs to ask for

- The setup block `grants-setup`: country, region, legal form, size, aid already received, funders in view.
- The projects to fund (space block `goals`, `projects/*.md`): purpose, cost, start date, partners, stage of
  maturity.
- The texts: call notices, programme rules, funder pages saved as files, newsletters of funders, each with its date
  of publication or of saving. A text with no date is dated the day it was dropped and marked so.

## Kinds of money to keep apart

Write the kind on each line, because each has its own logic and its own obligations:

- **Subsidy or grant**: money not repaid if the conditions are met; paid against a project and a report.
- **Repayable advance or zero-rate loan**: repaid in full or in part, often depending on success; a debt to show in
  the cash plan (role `finance`).
- **Call for projects**: a competition with a grid and a deadline; the most work, the clearest rules.
- **Open-window scheme**: applications at any time until the budget runs out; earlier is better.
- **Tax scheme** (for example a research or innovation tax credit): claimed with the accounts, not applied for; the
  watch only records it and its dates, the claim stays with the accountant.
- **Foundation or private grant**: rules set by the foundation; often a letter of intent first.
- **Prize or competition**: small amounts, visibility, low reporting.

## Steps

1. **Read** each new text once and fill its line: funder, scheme, kind, target (who may apply), what it funds, rate or
   amount range as written, deadline with time and time zone, source file and date, status of the text (current,
   expired, announced but not published).
2. **Fit**: for each call and each project, answer five questions, each yes, partly or no, with the reason:
   - Does the structure fit the target as written (legal form, size, place, age)?
   - Does the project serve the call's stated purpose, without bending it?
   - Are the costs of the project the kind the call funds, in the right period?
   - Can the structure fund its own share and wait for the payments (cash timing)?
   - Is there time to write a good file before the deadline, given the team's other work?
   Five yes: priority. One no on the first three: drop, with the reason. Otherwise: possible, with the condition.
3. **Effort and value**: note the amount at stake (as written in the text, never guessed), the days of work an
   application of this kind needs (from past files when they exist), and the reporting burden. A small grant with a
   heavy report may not be worth it: say so.
4. **Calendar**: for each call in priority or possible, work back from the deadline:
   - D-30 or earlier: decision to apply (by {{owner_display}}), eligibility check done;
   - D-20: outline agreed, budget figures asked to the role `finance`, partners' letters asked;
   - D-10: full first draft, budget checked;
   - D-5: final review, documents complete, signatures planned;
   - D-2: submission by the named person (portals slow down near a deadline).
   Shorten for a small call, but keep the order. Add reporting dates of awarded grants (skill `grant-reporting`).
5. **Review** the sheet each month: expired lines move to the archive section, announced calls are checked for their
   published text, and the lines with no fresh text after 12 months are marked "to re-check".

## Template

```markdown
# Funding watch, updated YYYY-MM-DD

## Priority (apply)
| Funder | Scheme / call | Kind | For project | Amount or rate (as written) | Deadline (time zone) | Fit 5/5 | Source (file, date) | Next step, who, by |

## Possible (condition)
| Funder | Scheme / call | Kind | For project | Condition to meet | Deadline | Source |

## Dropped (reason)
| Funder | Scheme / call | Reason (the criterion, with its section) | Date |

## To fetch
- <funder or scheme named in the setup>: the current text is missing.

# Calendar
| Date | Call or grant | Step | Who | Status |
```

## Rules

- Every line names its source text and its date. A rule, a rate or a deadline that comes from no text in the
  workspace is not written.
- An announced call without its published text is "announced": no deadline is planned on it as certain.
- A deadline is copied with its time and time zone, as written. A deadline that differs between two documents is a
  flag for the lead, and the earlier one is planned.

## Mistakes to avoid

- A long list of schemes with no project attached: the sheet serves the projects, not the other way round.
- Counting on a grant in the cash plan before it is awarded, or before the date it is paid.
- Missing the decision date: most lost calls were lost by starting the file too late.

## Where it goes

`watch.md` and `calendar.md` in the workspace, then the `funding-watch` document with `knowledge_write` (priority and
possible calls, their deadlines, the texts to fetch), superseding the previous one.
