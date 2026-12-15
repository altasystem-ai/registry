---
name: sustainability-report
description: Builds the outline and the data plan of a small company's yearly sustainability report in the spirit of the voluntary sustainability reporting standard for small and medium enterprises (a basic module of short disclosures on energy and emissions, pollution, water, resources and waste, workforce, business conduct, and an optional comprehensive module on strategy, targets and risks), each section with its source, its status and its owner, then drafts the sections whose data are in place. Use for "sustainability report", "CSR report", "ESG report", "annual impact report", "VSME", "what should our report contain". Not for mandatory reporting under the law of a country, which needs a professional, nor for a single questionnaire (skill esg-questionnaire).
---

# The yearly sustainability report of a small company

A short report, true and comparable from year to year, that answers most of what customers and funders ask in one
document. The structure follows the spirit of the voluntary standard for non-listed small and medium enterprises
published by the European financial reporting advisory group (known as VSME): a basic module, and a comprehensive
module for companies whose funders or customers ask for more. The version of the standard in force and whether any law
requires a report from the company are confirmed with the role `legal` or the lead before the outline is final.

## Inputs to ask for

- The reporting year, the entities and sites covered, the currency, and who will read the report.
- The material topics (skill `materiality-assessment`), the inventory (skill `ghg-inventory`), the plan (skill
  `reduction-plan`), the dashboard (skill `indicator-dashboard`).
- Workforce figures (headcount by contract type and gender from the role `people`, pay totals from the role
  `payroll`, training hours from the role `learning`, accidents from the role `safety`, when the space has them;
  otherwise from the lead), energy bills, water bills, waste records, policies adopted, fines or convictions if any.
- Last year's report, if any.

## Outline: basic module

| # | Section | What it holds | Usual source |
|---|---|---|---|
| B1 | Basis for preparation | entities, sites, period, modules used, what is omitted and why | setup |
| B2 | Practices, policies and future initiatives | what the company does on its material topics, with dates | policies, plan |
| B3 | Energy and greenhouse gas emissions | energy use by type, scope 1 and 2 emissions, intensity, scope 3 if measured | inventory |
| B4 | Pollution of air, water and soil | emissions the company must already report by law, if any | permits, registers |
| B5 | Biodiversity | sites in or near sensitive areas, land use | site records |
| B6 | Water | water withdrawn, and consumed where relevant | water bills |
| B7 | Resource use, circular economy and waste | waste by type and treatment, materials used | waste records |
| B8 | Workforce: general characteristics | headcount by contract, gender, country, turnover | workforce figures |
| B9 | Workforce: health and safety | recordable accidents, rate, fatalities | safety records |
| B10 | Workforce: pay, collective bargaining and training | minimum wage comparison, pay gap, coverage, training hours | payroll summary |
| B11 | Convictions and fines for corruption and bribery | number and amount, or none | legal records |

## Outline: comprehensive module (when asked)

C1 strategy and business model, C2 detailed practices and policies, C3 reduction targets and transition plan,
C4 climate risks, C5 more workforce characteristics, C6 human rights policies and processes, C7 severe human rights
incidents, C8 revenues from certain sectors, C9 gender diversity of the governing body.

Section codes are written as above only after checking them against the version of the standard placed in `inbox/`;
without it, the titles are used without codes.

## Steps

1. **Scope**: year, entities, readers, modules. Ask whether a law or a contract requires a specific format.
2. **Data plan**: for each section, the indicator, its definition, the source file, the owner, the date it will be
   ready, and its status (ready, partly, missing, not applicable with reason).
3. **Draft** the sections whose data are ready: the figure, the year before, one or two sentences of explanation,
   the action. Figures match the inventory and the dashboard exactly.
4. **Mark** each missing figure "not measured for YYYY" with the plan to measure it; never fill it with an estimate
   presented as data.
5. **Words**: every sentence about results passes the skill `green-claims` before the draft goes to the lead.
6. **Review list** for the owner: the statements that commit the company (targets, policies) and the figures that
   leave the company for the first time.

## Template

```markdown
# Sustainability report YYYY, outline and data plan

Modules: basic | basic and comprehensive. Sections ready: N of N. Not measured this year: list.
Status: draft, not verified. Legal duty to report: none known | to confirm.

| Section | Indicator | Value YYYY | Value YYYY-1 | Source | Owner | Status |
|---|---|---|---|---|---|---|

## Draft sections
## Not measured this year, and the plan
## Statements for the owner to approve
```

## Mistakes to avoid

- A glossy report with no figures, or figures with no year and no scope.
- Changing a method without restating last year's figure.
- Writing "verified" or "audited" without a verifier's statement in `inbox/`.

## Where it goes

`report/YYYY-outline.md` in the workspace. The finished text goes to the lead; {{owner_display}} approves and publishes.
