---
name: responsible-purchasing
description: Writes the supplier code of conduct (labour and human rights, health and safety, environment, business ethics, how it is checked) and the responsible purchasing grid (risk map of purchase categories by sustainability risk and spend, the criteria and weights to add to supplier checks and offer comparisons, the evidence accepted), following the spirit of ISO 20400 and the international labour and due diligence texts. Use for "supplier code of conduct", "responsible purchasing", "sustainable procurement", "supplier CSR criteria", "ethical sourcing", "supplier risk map", "our customer wants our suppliers to sign a code". Not for running a request for quotation, a supplier check or a scorecard, which belong to the purchasing role.
---

# Supplier code of conduct and responsible purchasing grid

Two documents. The code says what the company expects of its suppliers. The grid says which purchases carry which
risk, and how the purchasing role weighs sustainability when it checks a supplier or compares offers. The method
follows the shape of ISO 20400 (sustainable procurement guidance), the ILO Declaration on Fundamental Principles and
Rights at Work, the UN Guiding Principles on Business and Human Rights and the OECD due diligence guidance, kept to
what a small company can ask and check.

## Inputs to ask for

- The purchase ledger by category and supplier for the last year, with spend and supplier country (the role
  `purchasing`, through a thread when the space has it).
- The material topics (skill `materiality-assessment`) and the inventory's purchase lines (skill `ghg-inventory`).
- What customers require of the company's own suppliers (codes received, contract clauses, questionnaires).
- Any existing code, purchasing policy or contract template.

## The code of conduct

Short (two pages at most), in plain words, in the languages of the main suppliers.

1. **Scope**: who it applies to (suppliers and their subcontractors working for the company), how it is accepted
   (signature, clause in the order terms).
2. **Labour and human rights**: no forced or compulsory labour, no child labour, freedom of association and
   collective bargaining, no discrimination, a safe and healthy workplace (the five areas of the ILO fundamental
   principles), working hours and wages at least as required by local law, no withholding of identity papers or
   recruitment fees charged to workers.
3. **Environment**: compliance with environmental law and permits, knowledge of the supplier's own energy use and
   emissions where relevant, waste and chemicals handled properly, willingness to share footprint data on request.
4. **Business ethics**: no corruption or bribery, no conflict of interest kept hidden, fair competition, data
   protection, accurate records.
5. **Checks**: self-assessment questionnaire, documents on request, an audit only when the risk justifies it and with
   notice, a corrective action plan with dates before ending a relationship (except for severe breaches, which are
   named).
6. **Raising concerns**: how a worker or the supplier can report a breach, and protection from retaliation.

The code is a draft for {{owner_display}}; the role `legal` reviews it before it goes into contracts.

## The grid

1. **Risk map of categories**: each purchase category scored 1 to 3 on labour and human rights risk, environmental
   risk and ethics risk, from the nature of the product and the country of production as stated in sources the lead
   placed in `inbox/` (no country risk score from memory). Plot the highest risk against yearly spend.
2. **Priorities**: high risk and high spend first; high risk and low spend next (often small suppliers of sensitive
   items: textiles, electronics, raw materials, cleaning and security services, construction).
3. **Criteria per tier**:

| Tier | Ask before choosing | Check during the relationship |
|---|---|---|
| High risk | signed code, self-assessment, certificates as stated (with scope and expiry), footprint data, origin of materials | yearly self-assessment, documents, an audit if a warning sign appears |
| Medium risk | signed code, self-assessment | review every two years |
| Low risk | code accepted in the order terms | none, unless a warning sign appears |

4. **Weight in offer comparison**: a sustainability criterion with a weight {{owner_display}} agrees, scored on stated
   evidence (0 none, 1 commitment, 2 policy and data, 3 measured results with a plan). The purchasing role adds it to
   its comparison; this skill does not compare offers.
5. **Warning signs and response**: refusal to sign, inconsistent documents, a serious allegation in the press saved in
   `inbox/`: open a thread to the lead and to the role `purchasing`; the response (ask, improve, suspend, end) is
   decided by {{owner_display}}.

## Template of the grid

```markdown
# Responsible purchasing grid, YYYY-MM-DD

Categories mapped: N. High risk: N (N % of spend). Suppliers in high risk categories with a signed code: N of N.

| Category | Spend | Main countries | Labour 1-3 | Environment 1-3 | Ethics 1-3 | Tier | Source | What to ask |
|---|---|---|---|---|---|---|---|---|

## Criterion for offer comparison: weight N %, scale 0-3
## Accepted evidence
## Open warning signs
```

## Mistakes to avoid

- A long code no supplier reads, or a code with no way to check it.
- Asking a two-person supplier for the same proof as a large manufacturer.
- Treating a certificate logo as evidence: ask for the certificate, its scope and its expiry.
- Ending a relationship at the first gap: improvement with a date first, unless the breach is severe.

## Where it goes

`purchasing/code-of-conduct.md` and `purchasing/grid.md` in the workspace; both are handed to the role `purchasing`
through a thread, and the share of spend covered by the code goes to the dashboard (skill `indicator-dashboard`).
