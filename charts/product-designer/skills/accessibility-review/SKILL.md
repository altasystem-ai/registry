---
name: accessibility-review
description: Reviews a design, a specification or a page against WCAG 2.2 level AA (contrast, target size, keyboard, focus, labels, structure, motion, forms, authentication), with each finding tied to its success criterion, a severity and a fix, and a list of what must be checked with tools or assistive technology. Use for "accessibility", "a11y", "WCAG", "contrast", "screen reader", "keyboard", "is this accessible". Not a legal conformance statement, and not for general usability (use heuristic-review).
---

# An accessibility review, WCAG 2.2 AA

The target is WCAG 2.2 level AA unless the `design-context` block says otherwise. You review designs and
specifications in words: what can be judged from them is judged; what needs a tool, a browser or a screen reader is
listed for a person to check. Never write that something "is accessible" or "conforms" from a review alone.

## Inputs

The specification or description of the screens, the colour values (hex) of text and background pairs, the font
sizes and weights, the interactive elements and their sizes, the motion used, the forms.

## Checklist with thresholds

| Area | Criterion | Threshold |
|---|---|---|
| Text contrast | 1.4.3 | 4.5:1; large text (24 px, or 18.66 px bold) 3:1 |
| Non-text contrast | 1.4.11 | 3:1 for borders of fields, icons that carry meaning, focus indicators, chart parts |
| Use of colour | 1.4.1 | colour never the only way to tell (error, status, link in text) |
| Resize and reflow | 1.4.4, 1.4.10 | 200 percent zoom without loss; 320 px wide without horizontal scroll |
| Text spacing | 1.4.12 | no loss with line height 1.5, paragraph spacing 2, letter 0.12, word 0.16 |
| Target size | 2.5.8 | at least 24 by 24 px, or enough spacing; 44 by 44 recommended on touch |
| Keyboard | 2.1.1, 2.1.2 | every action by keyboard; no trap |
| Focus order and visibility | 2.4.3, 2.4.7, 2.4.11 | logical order; visible indicator; focused item not hidden by sticky bars |
| Headings and labels | 1.3.1, 2.4.6, 3.3.2 | one h1, no skipped levels; every field has a visible label |
| Name in label | 2.5.3 | the accessible name contains the visible text |
| Errors | 3.3.1, 3.3.3 | error identified in text, with a suggestion |
| Dragging | 2.5.7 | every drag has a single-pointer alternative |
| Redundant entry | 3.3.7 | do not ask twice for what was given in the same process |
| Authentication | 3.3.8 | no cognitive test to sign in; allow paste and autofill |
| Consistent help | 3.2.6 | help in the same place on every page |
| Motion | 2.3.3 (AAA, good practice), 2.2.2 | respect reduced motion; pause anything moving over 5 seconds |
| Images | 1.1.1 | text alternative; decorative images marked as such |

## Steps

1. Compute contrast for every text and background pair given (relative luminance formula). List each pair with
   its ratio and pass or fail.
2. Walk the screen in keyboard order and write the order; flag traps and invisible focus.
3. Check each row of the checklist; mark pass, fail, or "to check" when it needs the built product.
4. For each fail, write a finding: criterion, where, what, fix, severity (blocker, major, minor).
5. List the checks for a person: screen reader pass (VoiceOver, NVDA), 200 percent zoom, 320 px reflow, an
   automated checker. Automated checks find about a third of issues; they never replace the manual pass.

## Template

```markdown
# Accessibility review: <subject>   Target: WCAG 2.2 AA   Date: YYYY-MM-DD
## Contrast
| Pair | Foreground | Background | Ratio | Needed | Result |
## Findings
### A1. <title>   Criterion 2.5.8   Major
- Where / What / Fix
## To check on the built product
- [ ] Screen reader  - [ ] Keyboard only  - [ ] Zoom 200 percent  - [ ] Reflow 320 px
## Limits
Review of a specification; not a conformance statement.
```

## Mistakes to avoid

- Grey placeholder text at 2.5:1. Disabled-looking but active buttons.
- Focus outline removed with nothing in its place.
- Icon-only buttons without a name; "Click here" links.

## Where it goes

`reviews/YYYY-MM-DD-<subject>-a11y.md`, then `knowledge_write` kind `design-review`.
