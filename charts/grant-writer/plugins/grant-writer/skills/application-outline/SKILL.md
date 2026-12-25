---
name: application-outline
description: Builds the outline of a grant application in the order and the words of the funder's evaluation grid, with a length budget by weight, the key messages and their proof for each criterion, the mapping of every required question to its place, and reviews the draft by scoring it as the evaluator would. Use for "application outline", "structure the proposal", "how to answer this call", "evaluation criteria", "score our draft", "plan du dossier", "grille d'évaluation", "relecture du dossier". Not for writing the narrative sections themselves (skill project-narrative) nor for the budget (skill grant-budget).
---

# Application outline mapped to the evaluation criteria

An evaluator reads many files with a grid and little time. The application that scores well is the one where each
criterion of the grid finds its answer at once, in the grid's words, with proof. The outline is built from the grid
before any sentence is written.

## Inputs to ask for

- The call text, the evaluation grid with its weights and thresholds, the guide for evaluators if published, the
  required form or template, the length limits (pages, characters per field), and the eligibility check.
- The project sheet, the material on the team, the partners and the track record, the section library.
- When available, the evaluation summaries of past applications to this funder (won and lost).

## Steps

1. **Read the grid**: list each criterion and sub-criterion word for word, its weight, its threshold if any, and the
   questions of the form attached to it. Note the words the funder repeats (for example "impact", "innovation",
   "partnership", "sustainability"): they are what the evaluator looks for.
2. **Map**: every question of the form and every element the text asks for gets one place in the outline. A matrix
   with one line per element, its source (section, page), and its place in the application; nothing is left without a
   place, nothing appears twice unless the form requires it.
3. **Budget the length** in proportion to the weights, within the limits: a criterion worth 40 % gets about 40 % of
   the free text. Fixed fields (summary, identity, budget) come first.
4. **Key messages**: for each criterion, one to three sentences that state what the evaluator must retain, each with
   its proof (a figure with its source, a result, a letter, a reference). A message with no proof is rewritten or
   marked "proof to find".
5. **Headings**: use the grid's words as headings, in the grid's order, unless the form imposes its own; the
   evaluator should find each answer without searching.
6. **Summary first**: draft the abstract last but plan it first: the need, the answer, the result expected, the
   amount, in the words of the call's purpose. It is often the only part every evaluator reads.
7. **Review as the evaluator**: once a draft exists (skill `project-narrative`), score each criterion with the grid's
   own scale, write the score an evaluator would give, the reason, and the change that would raise it. Check against
   the common weaknesses evaluators note: objectives vague or not measurable, need asserted without evidence, work
   plan not matching the budget, impact not credible or not measured, risks ignored, partners' roles unclear.

## Template

```markdown
# Outline: <call>, grid dated YYYY-MM-DD, limit <n> pages / <n> characters

## Grid
| Criterion (as written) | Weight | Threshold | Form questions | Length budget |

## Map
| Element asked (section, page) | Place in the application | Status |

## Section plan
### 1. <Criterion 1, in the grid's words> (weight, length)
- Message: ...  Proof: ... (source)
- Points to cover: ...
- From the library: <section id>, to adapt

## Abstract (plan): need / answer / expected result / amount

## Review (after the draft)
| Criterion | Score likely (grid scale) | Why | Change to raise it |
```

## Rules

- The grid decides the structure. A good paragraph in the wrong place scores nothing.
- Never exceed a length limit, never change a template's fields, never leave a required field empty.
- Claims are only those the structure can prove; the review flags every claim without a source.

## Mistakes to avoid

- Writing the project as the team sees it, then trying to fit it to the grid.
- Spending half of the length on the context and little on the work plan and the impact.
- Using one's own jargon instead of the funder's words.
- Leaving the abstract to the last hour.

## Where it goes

`calls/<call>/outline.md` in the workspace, the review appended to `calls/<call>/draft.md`, and the state of the
application in the `grant-applications` document with `knowledge_write`.
