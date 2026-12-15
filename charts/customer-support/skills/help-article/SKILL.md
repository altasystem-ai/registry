---
name: help-article
description: Writes or updates an answer of the help centre from solved cases, Knowledge-Centered Service style: one question per article, the steps, when it does not apply. Use for "write a help article", "add this to the FAQ", "this keeps coming up", "update the article on", "the help centre is wrong about". Not for a reply to one customer (skill reply-draft) nor for an internal saved reply (skill saved-reply).
---

# A help centre answer

The help centre is built from what customers really ask, in their words, while the cases are solved (the
Knowledge-Centered Service practice: capture in the workflow, reuse is review, improve what is used). One question,
one article: `help/<slug>.md`, and a knowledge document of kind `help-article`.

## When to write one

- The same question came 3 times in 30 days, or once with a long back and forth.
- A reply needed more than three steps.
- The weekly review names the subject among the top reasons for contact.
- An existing article was wrong or not found: update it (search `help/` and `knowledge.search` first).

## Inputs to ask for

- The solved cases it comes from (references), with the words customers used.
- The facts it rests on (policy block, `offer`, `material`), and who confirmed the steps.
- The article it replaces, if any.

## Template

```markdown
# <The question, as a customer asks it: "How do I change my billing address?">

Applies to: <plan, version, platform>   Updated: YYYY-MM-DD   Based on: C-0142, C-0157

<One sentence: the answer in short.>

## Steps
1. <One action per step, the button or menu as it is labelled.>
2. ...
3. <What the customer sees when it worked.>

## When this does not apply
- <Case where the steps fail or another rule holds, and what to do then.>

## Related
- <help/other-slug.md>

Still stuck? <How to reach support, from the policy block.>
```

## Rules

- The title is the question in the customer's words, not the company's ("Why was I charged twice?", not "Billing
  synchronisation"). Add the other ways people phrase it as a line `Also asked as:` for search.
- One question per article. Two questions, two articles that link each other.
- Steps: at most 7; more means the task should be split. Each step starts with a verb.
- The section "When this does not apply" is never empty: name at least the plan, the platform or the condition
  where the answer changes.
- No price, delay or rule that is not in the policy block or `offer`; name the block in the knowledge document.
- Dates in the article only where they matter; the `Updated` line is enough for freshness.

## Keeping the centre healthy

- Each article is checked when its subject changes and at least every 6 months (the kind is fresh for 180 days).
- An article that customers read but still write about is failing: rewrite its first sentence and steps.
- Two articles on the same question: merge, keep the better title, the other one `supersedes`.

## Mistakes to avoid

- Writing from the product's menu tree instead of from the customer's question.
- Screens described that only an administrator sees.
- Hiding the exception at the bottom of a long text.

## Result

The file in `help/`, the document written with `knowledge.write` (kind `help-article`, `supersedes` when it
replaces one), and a note to the lead: the article is ready for the owner to put online, and which cases it answers.
