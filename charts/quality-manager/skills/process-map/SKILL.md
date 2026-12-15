---
name: process-map
description: Draws the process map of a small company (management, core and support processes and their hand-offs) and writes one process sheet per process in the turtle form of the process approach (purpose, inputs and suppliers, outputs and customers, owner, resources, methods, risks and opportunities, indicators with formula and target). Use for "map our processes", "process approach", "process sheet", "who owns what", "which indicators", "fiche processus", "cartographie". Not for writing the steps of one task (role operations, procedures) nor for removing waste from a workflow (role operations, process improvement).
---

# Process map and process sheets

The process approach is the spine of ISO 9001 (clause 4.4): the company is a set of processes that turn inputs into
outputs for a customer, each with an owner, a way to know it works, and its risks. The map shows them on one page;
each sheet says what one process must deliver and how it is steered. This skill describes and steers; streamlining a
flow and writing step-by-step procedures belong to the role `operations`.

## Inputs to ask for

- What is sold and to whom (space blocks `offer` and `audience`), and the main customer requirements.
- An organisation chart or the list of roles, and who does what today.
- Existing procedures, forms, checklists and the figures already followed (sales, delays, returns, complaints).
- The certification aimed at, if any (`qms-setup`): it decides the level of detail.

## The map

1. **Name the core processes** from the customer's point of view, from need to satisfaction. For a small company
   usually 3 to 6: for example "win the order", "design", "buy", "produce or deliver the service", "deliver and
   invoice", "after-sales". A verb and an object each.
2. **Name the management processes**: set the direction and the objectives, review the system (management review,
   audits, improvement).
3. **Name the support processes**: people and skills, purchasing and suppliers, equipment and measuring tools,
   information and documents, finance.
4. **Draw the hand-offs**: which output of one process is the input of the next. Customer requirements enter on the
   left, customer satisfaction leaves on the right.
5. **Check**: every activity of the company sits in exactly one process; every process has one owner (a role); the
   whole map fits on one page and has 8 to 15 boxes.

```markdown
# Process map, version N, YYYY-MM-DD

Management: Set direction and objectives | Review and improve
Core: Customer requirements -> Win the order -> Buy -> Produce / deliver -> Deliver and invoice -> After-sales -> Customer satisfaction
Support: People and skills | Equipment and measurement | Documents and information | Suppliers

| Process | Type | Owner (role) | Main input (from) | Main output (to) | Sheet |
|---|---|---|---|---|---|
```

## The process sheet (turtle)

```markdown
# Process sheet: <verb + object>, version N, YYYY-MM-DD

- **Purpose:** one sentence, what the customer of the process gets.
- **Owner:** the role that answers for its results and may change it.
- **Starts with / ends with:** the trigger and the last output.
- **Inputs (from whom):** ...
- **Outputs (to whom):** ...
- **Main activities:** 4 to 8 verbs, each pointing to its procedure if one exists.
- **Resources:** people and skills, equipment, tools, budget.
- **Documents and records:** references in the document register.
- **Risks and opportunities:** the 2 to 4 that matter, each with its action (clause 6.1).
- **Interactions:** the processes before and after.

## Indicators
| Indicator | Formula | Source | Frequency | Target | Owner | Last value (date) |
|---|---|---|---|---|---|---|
```

## Indicators that steer

- Two or three per process, no more: at least one on the output for the customer (on-time delivery, first-time
  right, complaints per 100 orders) and one on efficiency or risk when it is useful.
- Each has a formula, a data source that exists, a frequency and a target set by {{owner_display}}. An indicator
  without a source is written "source to create" and not reported.
- Link the targets to the quality objectives (clause 6.2): measurable, monitored, communicated, dated.
- Prefer rates to counts, and always show the trend over at least six points before saying "better" or "worse".

## Quality checks

- The purpose can be read by a newcomer and says what the customer of the process gets.
- Every input has a supplier and every output a customer, internal or external.
- No process owned by "everybody"; no role owning more than it can steer.
- Risks are named paths ("an order taken without checking stock"), not categories ("operational risk").

## Mistakes to avoid

- Copying the organisation chart: a process crosses departments; a department is not a process.
- Twenty processes for ten people; or one process called "production" that holds everything.
- Indicators nobody computes. Better one real figure than five planned ones.

## Where it goes

`processes/map.md` and `processes/<process>.md`, registered in `documents/register.md`, then a `process-map`
document with `knowledge_write` (the map, the owners, the indicators with their last value), superseding the
previous one. Points the owner of a process must confirm are listed at the end of its sheet.
