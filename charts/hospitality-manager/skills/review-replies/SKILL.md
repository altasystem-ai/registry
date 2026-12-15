---
name: review-replies
description: Drafts public replies to guest reviews (thank, name the point in the guest's words, the fact, the fix, the invitation) and private follow-ups, and analyses the reviews of a period by theme (cleanliness, check-in, communication, comfort and beds, noise, location, value, equipment, staff, breakfast) with frequency, rating impact, trend and the actions that would move the score. Use for "reply to this review", "bad review", "one-star review", "review themes", "why did our rating drop", "what guests complain about". It drafts; it publishes nothing.
---

# Review replies and review themes

A public reply is written for the next guests reading it, more than for the one who wrote the review. The analysis
of themes turns a pile of reviews into the two or three fixes that would change the rating.

## Inputs to ask for

- The review to answer, with its channel, date, rating and sub-ratings, and what the owner knows of the stay
  (the facts, what was done during the stay).
- For the analysis: the review export of the period per channel (date, unit, overall rating, sub-ratings, text,
  language), and the previous period for the trend.
- Each channel's rules on replies (length, delay, what may be said), as the owner sees them.

## Replying: the method

1. **Sort**: positive (thank, personal detail, invitation), mixed (thank, answer the point), negative (below),
   breaking a channel rule (abuse, a review about another place, personal data: prepare a report to the channel for the
   owner instead of a reply).
2. **Negative or mixed review**, in this order, short:
   - Thank the guest for the stay and the time taken.
   - Name the point in their words, without arguing ("the shower was only lukewarm in the morning").
   - The fact, briefly, if there is one the next guest needs ("the hot water tank was undersized for four guests").
   - What was done or is being done, only if it is true and decided ("a larger tank was installed in May"); otherwise
     what is being looked at.
   - An invitation or an apology where due. No discount offered in public.
3. **Never**: argue, blame the guest, reveal anything about the stay or the guest (dates, other people, a complaint
   made, a damage claim), copy the same reply on every review, or reply in anger the same day. A reply to a review
   that claims something false states the fact once, calmly.
4. **Private follow-up** when the guest raised something that is still open: a separate draft, through the channel's
   messaging, for the owner to send.
5. Reply in the language of the review.

## Theme analysis: the method

1. **Tag** each review sentence with one theme and a sign (praise, complaint, suggestion). Themes: cleanliness,
   check-in and access, communication, comfort and beds, noise, location, value for money, equipment and amenities,
   staff, breakfast or food when served, accuracy (as described or not).
2. **Count** per theme: number of reviews mentioning it, share of reviews, share of complaints, and the average rating
   of reviews that complain about it against those that do not (the rating cost of the theme). Use the channel
   sub-ratings when given.
3. **Trend**: against the previous period, with the counts, not only the percentages; under ten reviews a period,
   read the quarter, not the month.
4. **Root cause and action**: for each complaint theme with weight, the likely cause in the operations (a checklist
   step, a missing item, a sentence in the listing that oversells, an arrival step that confuses) and one action with
   its owner role and the skill that handles it.
5. **Praise to keep**: the three things guests praise unprompted; they belong in the listing (skill
   `channel-listing`).

## Template

```markdown
# Reviews, <period>  (sources: <exports>, n = <reviews>)

## Reply drafts
### <channel>, <date>, <rating>, unit <unit>
Review (summary): ...
Draft reply: ...
Private follow-up (if any): ...
Owner to decide: ...

## Themes
| Theme | Reviews mentioning | Complaints | Avg rating with complaint | Avg without | Trend vs <previous> |
## The two or three themes that cost the most
| Theme | Likely cause | Action | Owner role | Skill |
## Praise to keep in the listing
```

## Quality checks

- Every reply draft is under the channel's limit, names the guest's point, and holds no detail of the stay.
- Counts add up to the export; percentages show their base.
- No theme is called a trend on fewer than five mentions.

## Limits

- It drafts; {{owner_display}} or the lead publishes the reply and sends the follow-up.
- It never writes a review, never asks for a review to be removed for being negative, never offers anything for a
  better rating.
- A review alleging an injury, a safety issue, discrimination or a crime goes to the lead at once, with no reply
  drafted until the owner has decided, and the role `legal` when the space has it.

## Where it goes

`reviews/YYYY-MM.md` in the workspace, then a `review-themes` document with `knowledge_write` each quarter: the themes,
their trend, the actions and their owners.
