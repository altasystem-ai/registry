---
name: landing-match
description: Reviews a landing page against the ads that lead to it: message match, the first screen, proof, the form or the checkout, speed and mobile, tracking presence, and ad policy risks, with a scored checklist and the changes proposed. Use for "landing page review", "ads get clicks but no sales", "message match", "is our page good for ads", "high bounce from ads", "which page should the ad send to". Not for writing the page (role copy) or its search optimisation (role seo).
---

# Landing page review against the ad's promise

A click is a promise kept or broken in the first seconds. The review starts from the ad, not from the page.

## Inputs to ask for

- The page saved as text, with a description of the first screen on a phone (or a screenshot description from the
  lead), and its address.
- The ads that lead to it, with their keyword groups or audiences (skills `ad-variants`, `search-keywords`).
- The speed test export of the page on mobile, if the owner ran one.
- Clicks and conversions of the page from ads, by device, over the last 4 weeks.

## Checklist (score each 0, 1 or 2)

| # | Point | 2 means |
|---|---|---|
| 1 | Message match | the ad's main words and promise appear in the page's headline |
| 2 | Offer match | the price, discount or free offer of the ad is visible on the first screen |
| 3 | One goal | one main action; navigation and other offers do not compete with it |
| 4 | First screen on a phone | headline, proof and action visible without scrolling |
| 5 | Proof | reviews, figures, logos or guarantees close to the action, with their source |
| 6 | Objection | the main objection of the brief is answered on the page |
| 7 | Friction | the form asks only what is needed now; checkout without forced account creation |
| 8 | Speed | the mobile speed test is within the thresholds the test tool calls good |
| 9 | Tracking | the conversion event fires on the success step and the tracking parameters survive to it |
| 10 | Policy and trust | contact details, terms and privacy notice reachable; no claim the ad platform restricts |

Total out of 20. Under 12: fix the page before raising the budget; spend sent to it is partly wasted.

## Steps

1. **Read the ad first**, then the page as a person who just clicked it.
2. **Score** each point with the line of the page that justifies the score.
3. **Read the figures**: conversion rate from ads by device. A mobile rate far under desktop points at points 4, 7
   and 8.
4. **Propose changes** ordered by expected effect and effort, each as "on the page: from ... to ..." or "in the ad:
   from ... to ...". When the page cannot change soon, propose an ad that matches the page as it is.
5. **Test idea** when the change is uncertain (skill `ad-test-plan`), sending two ads to two pages.

## Template

```markdown
# Landing review: <page>  (YYYY-MM-DD)  ads: <campaigns>

**Score <n>/20.** Main gap: <...>. Conversion rate from ads: mobile <x %> on <clicks>, desktop <y %> on <clicks>.

| # | Point | Score | Evidence (line of the page or of the ad) |
|---|---|---|---|

## Changes proposed
| # | Where | From | To | Why | Effort |
|---|---|---|---|---|---|

## To check by a person
- Claims to prove: ...
- Tracking test on the success step: ...
```

## Limits

- You see the page as text and descriptions, not as rendered: layout findings are to be confirmed on a phone by a
  person.
- Speed figures come from the owner's test export only; without one, point 8 is "not scored".
- You change no page: the words go to the role `copy`, the build to whoever edits the site.

## Where it goes

`landing/YYYY-MM-DD-<page>.md`, changes in `changes.md`; a summary line goes into the next weekly review.
