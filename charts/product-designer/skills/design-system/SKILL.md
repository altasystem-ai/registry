---
name: design-system
description: Writes and keeps the design system notes of the workspace, with the tokens (colour, type scale, spacing, radius, elevation, motion), the component rules with their states and the do and do not, so that every screen is specified from the same parts. Use for "design system", "style guide", "tokens", "colour palette", "type scale", "component library", "make the screens consistent". Not for one screen's layout (use screen-spec) nor for a brand identity or a logo.
---

# Design system notes

A small company needs a small system: the fewest tokens and components that cover its screens, written down once.
`system.md` is the source; every screen specification names its components and tokens from it.

## Inputs

The brand colours and fonts and the existing library (`design-context` block), the screens specified so far, the
platforms. When nothing exists, start from the screens: inventory what is used, then reduce.

## Steps

1. **Inventory**: list every colour, font size, spacing and component variant used in the specifications.
2. **Reduce**: merge near-duplicates (two greys 3 percent apart are one).
3. **Name the tokens** in two layers: base values (`blue-600`) and roles (`color.action.primary`). Screens use roles.
4. **Check colour pairs** for contrast at once: every text role against every background role it can sit on (4.5:1
   text, 3:1 large text and non-text).
5. **Write each component**: purpose, anatomy, variants, states, content rules, accessibility, do and do not.
6. **Version** the notes: a change of token or component is dated in a changes list at the end.

## Starting values when there is nothing

- Spacing: 4 px base; scale 4, 8, 12, 16, 24, 32, 48, 64.
- Type scale: 16 px body, ratio 1.25: 12.8, 16, 20, 25, 31.25, 39; line height 1.5 for body, 1.2 for headings.
- Colour roles: text (primary, secondary), background (base, raised), border, action (primary, hover, pressed),
  focus, status (success, warning, error, info), each with its contrast checked.
- Radius: 0, 4, 8, full. Elevation: 0, 1, 2. Motion: 100 to 300 ms, ease-out in, ease-in out, none under reduced
  motion.
- Breakpoints: 360, 768, 1024, 1440.

## Template

```markdown
# Design system notes   Version: 0.1   Date: YYYY-MM-DD
## Tokens
| Role | Token | Value | Use | Contrast on bg.base |
| color.text.primary | gray-900 | #1A1A1A | body text | 16.1:1 |

## Components
### Button
- Purpose: start an action.
- Variants: primary (one per view), secondary, tertiary (text), destructive.
- States: default, hover, focus (2 px ring, 3:1), pressed, disabled, loading (label kept, spinner).
- Size: 40 px high desktop, 48 px touch; min width 64 px; label verb plus object.
- Do: one primary per view. Do not: two primaries side by side; disabled without saying why.

## Patterns
- Forms, empty states, errors, confirmations: link to interface-copy rules.

## Changes
- YYYY-MM-DD: ...
```

## Components to cover first

Button, text field, select, checkbox and radio, toggle, link, card, list row, table, tabs, modal dialog, toast,
banner, empty state, skeleton, navigation (top or side bar, bottom bar on mobile), pagination.

## Rules

- A new component only when two screens need it and no existing one fits; otherwise a variant.
- Status never by colour alone: icon or text too.
- The system follows the product: no component written for a screen nobody asked for.

## Where it goes

`system.md`, then `knowledge_write` kind `design-system`, superseding the previous version. When the brand colours
or fonts change, propose the update of the `design-context` block with `knowledge_propose`. The brand values
themselves come from the role `brand` when the workspace has it: ask it, never redefine them here.
