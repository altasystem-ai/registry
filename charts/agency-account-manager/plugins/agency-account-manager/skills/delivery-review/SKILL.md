---
name: delivery-review
description: Runs the review checklist on a deliverable before it goes to the client (creative, copy, web page, report or deck): fit with the brief and the scope, brand and style guide, accuracy of facts and figures, spelling and consistency, rights of images, fonts and music, claims to check, accessibility, technical checks for web work, file and version hygiene, and gives a verdict (ready, ready with fixes, not ready). Use for "check before sending", "QA", "proofread", "creative review", "is it ready for the client", "pre-delivery check", "final check". Not for testing software in depth (role qa) nor for redoing the work (roles design, copy, content).
---

# Review checklist before delivery to the client

The last look before a client sees the work. It catches what costs a round of revisions or the client's trust: a
wrong logo, a figure without a source, an image the agency has no right to use, a link that leads nowhere. It
checks; the makers fix.

## Inputs to ask for

- The deliverable, or a text description with its files (a web page saved as text, the copy, a list of assets).
- The brief-back and the scope of work; the client's brand or style guide; the feedback of the last round.
- The licences or sources of images, fonts, music and data used.

## The checklist

1. **Brief and scope**: answers the objective and the single message; every deliverable and version in the scope is
   there; nothing outside the scope was added without a change order.
2. **Feedback**: each point of the last round is applied or answered.
3. **Brand**: logo version and clear space, colours, typefaces, tone of voice, as the guide says.
4. **Accuracy**: names, product names, prices, dates, phone numbers, addresses, figures each match a source the
   client gave; legal mentions present where the guide or the client requires them.
5. **Language**: spelling, grammar, consistency of terms, capitals, number and date formats in each language version.
6. **Rights**: every image, font, music track and quote has a licence or permission that covers this use, channel,
   territory and duration. Unknown means "not ready".
7. **Claims**: a comparative, health, environmental or price claim is supported by evidence; when in doubt, flag it
   for the role `legal`.
8. **Accessibility**: text alternatives for images, contrast of text against background (WCAG 2.2 level AA: 4.5 to 1
   for body text, 3 to 1 for large text), captions for video, readable heading order.
9. **Web work** (when relevant): links and forms tested on the list the lead provides, page titles and descriptions,
   responsive views checked by the maker, tracking tags as agreed.
10. **Files**: the right format, size and naming; the version number; no comments, hidden layers or internal notes
    left in what the client receives.

## Template

```markdown
# Review: <client>, <deliverable>, v<n>  (YYYY-MM-DD)
**Verdict.** Ready with fixes: 2 must-fix, 3 should-fix.
| # | Check | Result | Finding | Severity | Who fixes |
|---|---|---|---|---|---|
| 1 | Brief and scope | pass | | | |
| 6 | Rights | fail | image 3: licence unknown | must-fix | design |
## Must-fix before sending
## Should-fix
## Points for the owner or legal
```

## Severity

- **Must-fix**: wrong facts, missing rights, a brand breach, a broken link or form, a missing deliverable.
- **Should-fix**: inconsistencies, small style points.
- **Note**: a suggestion for next time.

A single must-fix makes the verdict "not ready" or "ready with fixes"; the agent never marks a deliverable ready while
a rights or accuracy question is open.

## Limits

The agent checks what it can read: a visual detail it cannot see is listed as "to check by the maker", never passed.
It does not send the deliverable. Written in `clients/<client>/reviews/YYYY-MM-DD-<deliverable>.md`.
