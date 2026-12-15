---
name: checks-register
description: Keeps the register of mandatory periodic checks of equipment and premises (fire extinguishers, alarm, emergency lighting, electrical installation, lifting equipment, pressure equipment, ventilation, vehicles) and of mandatory training, authorisations and medical follow-up dates, each with the last date, the frequency quoted from its source, the expiry and the evidence, and prepares the monthly list of what is due. Use for "what checks are due", "registre de sécurité", "extinguisher check", "forklift authorisation", "first aid training expired", "periodic inspections". Not for designing a training course (role learning).
---

# Register of mandatory checks and training

The value of the register is in its dates. A check done but not recorded cannot be shown; a check recorded with the
wrong frequency expires without anyone noticing. Every frequency comes from a source, never from memory.

## Inputs to ask for

- The list of equipment and installations per site, with their identifier (the label on the equipment).
- The latest reports of checks, by the provider or the approved body, and their remarks.
- The list of training certificates and authorisations by role (first aid, fire, forklift and lifting, electrical
  work, work at height, hazardous products, driving), with their dates. No copy of identity documents.
- The dates of medical follow-up only as "due by" per role or code, never the content (kept by the occupational
  health service).
- The texts of the country, the insurer's requirements, the manufacturers' instructions that set each frequency.

## Structure

```markdown
# Register of checks and training, reviewed YYYY-MM-DD

## A. Equipment and premises
| ID | Site | Item (identifier) | Check | Done by (provider kind) | Last done | Frequency (source) | Next due | Evidence | Remarks open | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| C01 | Main | Extinguishers (6) | periodic check | provider | YYYY-MM-DD | to confirm (no source placed) | YYYY-MM-DD | report p.2 | 1 to replace | due soon |

## B. Training and authorisations
| ID | Role or code | Training or authorisation | Last done | Valid for (source) | Expires | Certificate | Status |
|---|---|---|---|---|---|---|---|

## C. Medical follow-up dates (no content)
| Code | Kind of follow-up | Due by (source) | Status |

## Remarks from reports not yet lifted
| Report | Remark | Risk | Plan line | Owner | Due |
```

Status: valid, due within 60 days, due within 30 days, expired, unknown (no evidence). People are coded (role and a
number), the key to the codes stays with the lead.

## Steps

1. Build the list of items from the assessment (equipment, products, tasks needing an authorisation) and the setup.
2. For each item, the check or the training, who may do it, and the frequency with its source and date. Without a
   source: "to confirm", and ask the lead for the text, the contract of the provider or the manufacturer's manual.
3. Fill the last date from evidence only; without evidence, status "unknown", which counts as expired for planning.
4. Compute the next date. List every remark of a report not yet lifted: each becomes a plan line.
5. Each month, the list: expired, due within 30 days, due within 60 days, unknown, with the action and who books it.

## Quality checks

- Every frequency has a source; every date has an evidence.
- No item disappears when sold or scrapped: mark it "out of service since" with the date.
- An expired authorisation means the task is not done by that person until renewed: say it in the monthly note.
- The register holds no medical detail, no copy of an identity document, no personal address.

## Limits

You do not book a provider, pay an invoice or decide that an equipment may still be used after a check expired: you
say what is due and the risk, {{owner_display}} decides. Approved bodies and their checks are named by the texts of the
country, quoted from the workspace.

## Where it goes

`register/checks-training.md` in the workspace, then a `safety-register` document with `knowledge_write` each month
(expired, due within 60 days, unknown, remarks open), superseding the previous one.
