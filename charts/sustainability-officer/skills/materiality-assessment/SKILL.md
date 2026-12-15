---
name: materiality-assessment
description: Runs a double materiality assessment in simple form for a small company (impact materiality and financial materiality, scored on stated scales from the value chain, stakeholders' requests and the data at hand), draws the matrix and lists the material topics that the inventory, the plan, the report and the dashboard will follow. Use for "materiality", "double materiality", "which ESG topics matter for us", "materiality matrix", "stakeholder mapping", "CSR priorities". Not for the carbon footprint itself (skill ghg-inventory) nor for the report outline (skill sustainability-report).
---

# Double materiality, in simple form

A topic is material when the company has a significant impact on people or the environment (impact materiality), or
when the topic can significantly affect the company's cash, costs, access to finance or value (financial
materiality), or both. The method follows the shape of the double materiality principle of the European
sustainability reporting standards (ESRS 1), kept to what a small company can run in a few hours and repeat each
year. It is not a compliance exercise for a company outside the scope of mandatory reporting: it decides where the
effort goes.

## Inputs to ask for

- What the company does, its sites, its main products or services, its sector and country (space blocks `offer`,
  `audience` and the setup).
- The value chain: main purchase categories and suppliers' countries, how products travel, how customers use them,
  what happens at end of life.
- The stakeholders and what they asked: customers' and funders' questionnaires, tender criteria, staff surveys,
  complaints, local community requests, the bank's or investor's requirements.
- Any figure already held: energy and fuel spend, the last inventory, waste, headcount, accidents.
- The last assessment, if any.

## Topic long list

Start from the ten topical areas of the ESRS, then add sector topics:

| Code | Topic | Typical sub-topics for a small company |
|---|---|---|
| E1 | Climate change | energy use, emissions, exposure to heat, floods, energy prices |
| E2 | Pollution | air, water and soil emissions, substances of concern |
| E3 | Water and marine resources | water use in production, water stress of the site |
| E4 | Biodiversity and ecosystems | land use, sourcing of natural materials |
| E5 | Resource use and circular economy | materials, packaging, waste, repairability |
| S1 | Own workforce | health and safety, pay, training, working time, equal treatment |
| S2 | Workers in the value chain | labour conditions at suppliers, child or forced labour risk |
| S3 | Affected communities | noise, traffic, local employment |
| S4 | Consumers and end-users | product safety, data privacy, honest information |
| G1 | Business conduct | anti-corruption, payment practices, supplier relations, lobbying |

## Scales

**Impact materiality** (for each actual or potential, negative or positive impact):
- Scale: 1 minimal to 5 very severe. Scope: 1 very limited to 5 widespread. Irremediability (negative only): 1 easy
  to remedy to 5 not remediable.
- Severity = the average of the three (two for a positive impact). For a potential impact, multiply by likelihood
  (1 very unlikely to 5 almost certain) and divide by 5, so the result stays on 1 to 5.
- A potential negative impact on human rights is weighed on severity first: likelihood does not lower it below its
  severity score when severity is 4 or 5.

**Financial materiality** (risk or opportunity for the company over short, medium and long term):
- Magnitude: 1 negligible to 5 threatens the company. Write once, in the company's currency, what 1 to 5 mean
  (for example a share of yearly turnover agreed with {{owner_display}}), and keep it.
- Likelihood: 1 to 5. Score = magnitude x likelihood / 5.

Threshold: a topic is material when either score is 3 or more, unless {{owner_display}} sets another threshold and
says why. Write the threshold before scoring, not after.

## Steps

1. **Context**: one paragraph on the business model and the value chain, upstream, own operations, downstream.
2. **Stakeholders**: list them (staff, customers, suppliers, funders, neighbours, authorities), what each asked and
   in which file. Silent stakeholders (nature, workers at suppliers) are represented by evidence, not by guesswork.
3. **Long list**: impacts, risks and opportunities per topic and per value chain stage, each one sentence, each with
   its source (a file, a request, a figure). A line with no source is marked "assumption".
4. **Score** each line on both axes, with a one-line reason. Keep the scores of an earlier year beside the new ones.
5. **Short list**: material topics above the threshold, grouped, each with the reason in one sentence.
6. **Review** with the owner: the lead brings the list; {{owner_display}} agrees, changes or adds, and the change is
   written with its reason.
7. **Link**: each material topic names its indicator (skill `indicator-dashboard`), its action if any (skill
   `reduction-plan`), and its section of the report (skill `sustainability-report`).

## Template

```markdown
# Materiality assessment YYYY

Material topics: N of N assessed. Threshold: 3 on either axis. Agreed by the owner on: YYYY-MM-DD | pending.

| Topic | Impact, risk or opportunity | Stage | Impact score | Financial score | Material | Source | Reason |
|---|---|---|---|---|---|---|---|

## Matrix
Impact score (vertical) x financial score (horizontal), 1 to 5, one point per topic code.

## Material topics, what follows
| Topic | Indicator | Action | Report section |

## Assumptions and gaps
```

## Quality checks

- Each score has a reason and each line has a source or the word "assumption".
- Both directions are covered: the company's impacts, and the effects on the company.
- The supply chain is not skipped: for a company that buys most of what it sells, S2 and E1 upstream are usually
  where the impacts lie.
- Positive impacts are scored on their own, never used to offset a negative one.

## Mistakes to avoid

- Scoring what the company already does well as material because it makes a good page.
- Letting the matrix decide alone: a topic a key customer or funder requires stays on the list as a request, even
  when its score is low.
- Fifty topics: a small company usually ends with four to eight.

## Where it goes

`materiality/YYYY.md` in the workspace, then the `materiality-matrix` document with `knowledge_write` once the owner
agreed, superseding the previous one. Re-run each year, or earlier after a new site, a new product line or a large
new customer.
