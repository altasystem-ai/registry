---
name: web-pages
description: Writes the copy of a landing page (one page, one goal), a home page or an about page, section by section, with the five-second test and the match with the ad or email that sends traffic. Use for "write the landing page", "rewrite the home page", "our about page", "hero section", "above the fold", "page copy". Not for blog articles or SEO content (another member's work), nor for the layout itself (the design role).
---

# Landing, home and about pages

Start from the message brief of the offer (skill `message-brief`). Ask: the page, its one goal, where the traffic
comes from (ad, email, search, direct), the reader's awareness level, and any length or block limits from design.

## The landing page

One page, one goal, one call to action. Remove the site menu from the copy deck when the page is for paid traffic.

| Section | What it does | Rule |
|---|---|---|
| Headline | states the outcome for the reader | under 10 words, no feature, no pun |
| Subhead | how, for whom, how fast | one or two lines |
| CTA 1 | the action | verb plus result ("Start the free trial"), never "Submit" |
| Proof strip | logos, a figure, a rating | only what the company can show |
| Benefits | 3 to 5 blocks, each a benefit then the feature behind it | "so what" test passed |
| How it works | 3 steps | each step a verb |
| Testimonials | 2 or 3, specific, with a result | agreement noted |
| Objections | FAQ of the top 4 to 6 objections from VoC | answer in two lines |
| CTA repeated | same action, same words | every two screens or so |
| Risk reversal | guarantee, trial, cancel terms | only if the offer has it |

Match: the headline repeats the promise of the ad or email that brought the reader (same words, same offer).

## The five-second test

Read only what shows above the fold. In five seconds a stranger must answer: what is it, who is it for, what do I
do next. Write the three answers under the hero in the deck; if one is missing, rewrite the hero.

## The home page

Several readers arrive: the hero speaks to the main one, then a "choose your path" block routes the others. Sections:
hero (what the company does and for whom), proof, the two or three main offers, how it works, why us (differentiator
with proof), testimonials, final CTA. Clarity first: a visitor who leaves knowing what is sold is a success.

## The about page

It is about the customer too. Order: the problem the company exists to solve, the founding story in 3 to 5 sentences
(a real moment, not a mission statement), what the company believes and does differently, the people (names and
roles only with their agreement), proof, an invitation to act.

## Template of the deck

```markdown
# <Page>, v<N>: goal <action>, reader <who>, traffic <source>

## Hero
H1: ... (n words)
Subhead: ...
CTA: ...
Five-second test: what / for whom / next step

## <Section>
...

## Notes
- Claims to prove: ...
- Assumptions: ...
- Variant to test: headline B ...
```

## Mistakes to avoid

- Two goals on one page (sign up and download and call).
- "We" in the first three lines: start with the reader.
- A testimonial that praises ("great team") instead of naming a result.
- Changing the offer between the ad and the page.

## Where it goes

`pages/<page>/vN.md`, edited with `edit-pass`. The `copy-deck` knowledge document once the lead keeps a version.
