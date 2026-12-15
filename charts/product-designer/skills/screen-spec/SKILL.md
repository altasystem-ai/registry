---
name: screen-spec
description: Writes the wireframe specification of one screen as text, with a simple ASCII layout, the content hierarchy, the components, the content, the actions, every state, the responsive behaviour and the accessibility notes, precise enough for a person or a design tool to draw and for a developer to build. Use for "wireframe", "mockup", "spec this screen", "what goes on the page", "layout", "a modal for". Not for the whole journey (use user-flow) nor for a critique of an existing screen (use heuristic-review).
---

# The specification of a screen

You have no image tool: the specification is the wireframe. Someone who never spoke to you must be able to draw the
screen from it and get the same thing twice.

## Inputs

The flow and the screen's place in it, the content and actions it must hold, the platforms and the smallest screen
(`design-context` block), the design system notes (`system.md`) if any.

## Steps

1. Purpose in one sentence: the one thing the person does here. A second primary purpose means a second screen.
2. Hierarchy: rank the content by what the person needs first. Write it as a numbered list before any layout.
3. Layout as text, mobile first (360 px wide), then the wider breakpoints.
4. Components: name each one from the design system; a new component is flagged `[new]` with its rule.
5. Content: real or realistic content, with the longest likely value (a 40-character name, a 7-digit amount).
6. Actions: one primary action per screen, its label, what it does, what happens after. Secondary actions listed.
7. States: default, empty, loading, error, partial, success, disabled, no permission, offline, as the flow says.
8. Responsive: what moves, stacks, hides or changes at each breakpoint.
9. Accessibility notes: reading and focus order, headings, labels, target sizes, contrast pairs, motion.
10. Acceptance checklist the developer and the reviewer will tick.

## Template

````markdown
# Screen: <name>   (flow: <flow>, step <n>)
Purpose: <the one thing the person does here>

## Hierarchy
1. <most important>  2. ...  3. ...

## Layout, 360 px
```
+--------------------------------+
| <- Back        Invoices    [?] |  header, h1 "Invoices"
|--------------------------------|
| [ Search invoices          Q ] |  search field, label visible
| (Unpaid 3) (Paid) (All)        |  filter chips, single select
|--------------------------------|
| ACME Ltd           1 240,00 EUR|  list row, 48 px high
| Due 12 Jan     [Unpaid]      > |
|--------------------------------|
|      [ + New invoice ]         |  primary button, full width
+--------------------------------+
```

## Layout, 1024 px and up
<what changes: two columns, list left, detail right; primary button top right>

## Components
| Component | Variant | Content | Notes |

## Actions
| Action | Kind | Label | Result |
| Create | primary | New invoice | opens S5, focus on first field |

## States
| State | What shows | Text |
| Empty | illustration slot, one line, primary action | interface-copy |
| Loading | 5 skeleton rows | none |
| Error | inline banner above list, Retry | interface-copy |

## Accessibility
- Focus order: back, search, filters, rows, primary button. h1 "Invoices".
- Targets at least 24 by 24 px (44 by 44 on touch). Status not by colour alone: "Unpaid" written.

## Acceptance
- [ ] Every state above is built  - [ ] Longest content fits  - [ ] Keyboard only works
````

## Rules and thresholds

- Spacing on a 4 or 8 px grid; body text 16 px minimum on mobile; line length 45 to 75 characters.
- Touch targets 44 by 44 px recommended, 24 by 24 px is the WCAG 2.2 AA floor.
- One primary button per view. Destructive actions are never the primary style.
- Placeholders are never labels. Errors appear next to the field and in a summary at the top for long forms.
- Fitts and Hick: frequent actions big and near; fewer choices on the main path.

## Mistakes to avoid

- "Lorem ipsum" content: it hides the length problems.
- A layout without states. A desktop layout only.
- Describing pixels where a component name and a rule would do.

## Where it goes

`screens/<flow>/<screen>.md`, then `knowledge_write` kind `screen-spec`.
