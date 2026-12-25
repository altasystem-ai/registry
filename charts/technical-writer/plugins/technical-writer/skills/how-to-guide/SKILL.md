---
name: how-to-guide
description: Writes a how-to guide for one goal of a reader who knows the basics, with the goal in the title, prerequisites, numbered steps of one action each, the result and troubleshooting. Use for "how do I", "write a guide for", "steps to configure", "procedure", "a support answer we keep giving". Not for teaching a beginner (skill tutorial) nor for listing every option (skill reference-page).
---

# The how-to guide

## When to use

A reader at work wants a result: configure single sign-on, export the data, rotate a webhook, cancel a plan. A
support question asked more than three times a month deserves a how-to.

## Inputs to ask for

The goal in the reader's words (from tickets when possible), the product and version, the roles or plan needed, the
exact steps from the source, the known failure cases and their messages.

## Rules

- **Title = the goal**, starting with a verb: "Export invoices to CSV", never "Invoices" or "Exporting overview".
- **Prerequisites** before step 1: plan, role or permission, versions, what to have at hand.
- **Numbered steps, one action each.** The place first, then the action: "In **Settings > Billing**, select
  **Export**." Interface elements in bold, exactly as on screen; commands, files and values in code.
- **Conditions before the action**: "If the account has two workspaces, select the workspace first."
- **3 to 12 steps.** More than 12: split into two guides or group under subheadings.
- **The result**: how the reader knows it worked.
- **Troubleshooting**: a table of symptom, cause, fix; the exact error text as written by the product.
- Assume the basics; link to the tutorial for them. Link the reference for options instead of listing them.

## Template

```markdown
# <Verb> <object> <context>

<One sentence: what this guide achieves and when to use it.>

## Before you start
- <role / plan / version>
- <what to have at hand>

## Steps
1. In **<place>**, select **<element>**.
2. ...

## Result
<What the reader sees when it worked.>

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `<exact error>` | ... | ... |

## Related
- <reference page>, <explanation page>
```

## Mistakes to avoid

- Two actions in one step ("Click Save and then close the window").
- A paragraph of "why" in the middle of the steps: move it to an explanation page.
- Steps that describe a screen from an old version: check the version in the source.
- "Click here": every link says where it goes.

## Where it goes

`pages/<product>/how-to/<slug>.md`, with the header (kind, version, sources, date, untested steps). Add the guide to
the plan's inventory and to `products.md`.
