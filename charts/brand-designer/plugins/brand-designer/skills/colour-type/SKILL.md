---
name: colour-type
description: Builds the colour system (primary, secondary, neutrals, functional colours, 60/30/10 proportions, contrast checked at 4.5:1, hex, RGB and CMYK) and the type system (two families at most, a modular scale, weights, line height, line length, fallbacks, licences). Use for "brand colours", "palette", "contrast", "which fonts", "type scale", "CMYK for the printer", "font licence". Not for product interface components (the product designer's design system).
---

# The colour and type systems

## Inputs to ask for

- Colours in use, as hex values (never "the blue of the logo"). If only a printed sample exists, ask for its spot
  colour reference or a measured value.
- Fonts in use, their exact family names, where each is used, and the licence held (desktop, web, app, none known).
- The media: screen only, office print, professional print (offset or digital), signage, textile.
- The brand platform traits, to justify every choice.

## Colour: steps

1. **Primary** (one): the colour people should remember. **Secondary** (one or two): support and contrast.
2. **Neutrals**: 4 to 6 steps from near-white to near-black, slightly tinted toward the primary.
3. **Functional**: success, warning, error, information. Distinct from the primary so an error never looks branded.
4. **Contrast**: compute the WCAG 2 ratio for every text pairing you allow. Body text at least 4.5:1, large text
   (24 px, or 18.7 px bold) and graphic elements at least 3:1. Write the ratio next to each pairing; a pairing under
   the threshold is listed as "decoration only, never text".
5. **Proportions** 60/30/10: dominant (often a neutral), secondary, accent. Say which colour fills which share.
6. **Values for each colour**: hex, RGB, CMYK, and "spot colour: to ask the printer". CMYK conversion depends on the
   paper and the profile: mark every CMYK value "to proof with the printer" and ask for a printed proof.
7. **Colour blindness**: never carry meaning by red against green alone; pair it with a shape or a word.

## Type: steps

1. **Two families at most**: one for headings, one for text, or a single family with several weights.
2. **Scale**: a modular scale from a base of 16 px on screen (10 to 12 pt in print), ratio 1.2 (dense) to 1.333
   (editorial). Write the 6 to 8 steps it gives, rounded.
3. **Weights**: three at most in use (for example 400, 600, 700). Each has a job.
4. **Line height** 1.4 to 1.6 for text, 1.1 to 1.25 for headings. **Line length** 45 to 75 characters, 66 ideal.
5. **Fallbacks**: a system stack for each family, chosen for similar x-height, so a missing font does not break the
   layout.
6. **Licences**: list for each family the uses needed (desktop, web, app, video, logo). Open licences (for example the
   SIL Open Font License) cover most; a commercial family needs the exact scope checked. Mark "to confirm" until
   the lead brings the terms.

## Template

```markdown
# Colour system, version <n>
| Role | Name | Hex | RGB | CMYK (to proof) | Spot (ask printer) | Share |
| Text pairings | Foreground on background | Ratio | Allowed for |

# Type system, version <n>
| Role | Family | Weights | Fallback stack | Licence held | Licence needed |
| Step | Size px / pt | Line height | Use |
Line length: 45 to 75 characters. Base: 16 px.
```

## Mistakes to avoid

- A palette of eight equal colours: no hierarchy, no recognition.
- Light grey text on white (#999 on #FFF is 2.8:1, refused for text).
- A font used on the site that was licensed for desktop only.

## Where it goes

`system/colour.md` and `system/type.md`, then the summary goes into the guidelines (`brand-guidelines`) and the
`brand-guidelines` document. The product designer (role `design`) is told when a value changes.
