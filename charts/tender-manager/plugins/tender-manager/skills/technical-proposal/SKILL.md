---
name: technical-proposal
description: Builds the plan of the technical proposal (mémoire technique, technical and management response) mapped one to one to the award criteria and their weights, assigns each section a page budget and a contributor, then drafts it with win themes, features turned into benefits with proof, a method, a team, a schedule, risk handling and references, and reviews it as the evaluator would score it. Use for "technical proposal", "mémoire technique", "write our answer to the RFP", "response outline", "proposal plan", "win themes", "executive summary of the bid", task proposal. Not for a sales proposal or a quote outside a formal tender (role sales) nor for the price (skill pricing-check).
---

# The technical proposal mapped to the award criteria

The evaluator scores with a grid. The proposal is that grid answered in order, in the buyer's words, with proof. A
proposal that is well written but follows its own plan makes the evaluator search, and search costs points.

## Inputs to ask for

- The compliance matrix and the award criteria with their weights and their scoring scale (skill `tender-analysis`).
- The required response template or framework, if the buyer gives one: it is then the plan, without change.
- Page and format limits, the language.
- The material: method, team and CVs, means and equipment, references, certifications, quality and environment
  approach, from `library/` and the space block `material`.
- What `sales` knows of the buyer's real concerns (the "hot buttons") and of the competitors.

## Steps

1. **Plan**: one part per award criterion, one section per sub-criterion, in the buyer's order and with the buyer's
   titles. Each technical requirement of the matrix is placed in the section where the evaluator will look for it.
2. **Page budget**: share the pages in proportion to the weights (a sub-criterion worth 20% of the technical score
   gets about 20% of the pages), then adjust for required content.
3. **Win themes**: two to four messages that answer the buyer's main concerns and set the company apart, each with
   its proof. Each theme appears in the summary and in the sections where it scores.
4. **Contributors**: for each section, who provides what (method, CV, figures) and by which date of the back-planning.
5. **Draft** each section with the same structure:
   - restate the buyer's need or requirement in one or two lines (their words);
   - the answer: what the company will do, how, with whom, when;
   - the benefit for the buyer, linked to a criterion;
   - the proof: a reference, a figure the company can show, a certificate, a CV, an example;
   - the compliance line: requirement ids answered (kept in an internal copy, removed if the format forbids it).
6. **Executive summary** (when allowed): the buyer's goal, the win themes, why the company, in one page.
7. **Review as the evaluator**: score each section on the buyer's scale with the grid, and write what would raise
   the score. Run the colour reviews when time allows: a plan review before writing, a draft review at about two
   thirds of the time, a final compliance and reading check before signature.
8. **Final checks**: page count, format, file names, every mandatory requirement answered, every claim proved,
   every name and figure consistent with the administrative and pricing documents.

## Template of the plan

```markdown
# Proposal plan: <buyer>, ref <ref>. Limit: N pages, <format>. Draft due YYYY-MM-DD.

Win themes:
1. <theme>: proof <...>
2. ...

| Part / section (buyer's title) | Criterion and weight | Requirements (ids) | Pages | Key messages | Proof | Contributor | Due |
|---|---|---|---|---|---|---|---|
```

## Writing rules

- The buyer's words for the buyer's things; short sentences, active verbs, one idea per paragraph.
- Specific over generic: "a named project lead, on site within 4 hours" scores; "a responsive team" does not.
- Every claim has its proof or is removed. A figure the company cannot show is not written.
- Tables and schedules where the buyer must compare; no padding to fill the page budget.
- No copy of another company's text, and no reuse of a past offer without checking every name, date and figure.
- The proposal commits the company: anything promised beyond the specifications is flagged to the lead, because it
  becomes a contractual obligation and may have a cost.

## Mistakes to avoid

- A company presentation of several pages at the start, scored nowhere.
- Answering the specifications of the last tender instead of this one.
- A variant or an alternative offered when the rules forbid variants.
- Exceeding the page limit: the extra pages may not be read, or the offer may be rejected.

## Where it goes

`tenders/<ref>/proposal-plan.md` then `tenders/<ref>/proposal.md`, with the matrix statuses updated. Reusable
passages go to `library/` once the lead approves them (skill `bid-library`).
