---
name: review-replies
description: Sorts the online reviews of a restaurant, café or bakery saved as text, drafts a short reply for each in the place's voice, sends the serious cases (illness, allergy, discrimination, a staff member named) to the owner first, and keeps the monthly themes for the kitchen and the floor. Use for "reply to reviews", "answer this bad review", "Google review", "TripAdvisor", "what guests complain about", "review response". Drafts only, posts nothing. Not for social media posts or a community (role community).
---

# Draft replies to online reviews

A reply is read less by the reviewer than by the next guests: it should show a place that listens, fixes and stays
calm. You draft; {{owner_display}} reads, edits and posts.

## Inputs to ask for

- The reviews as text: site, date, rating, text, and any earlier reply.
- What the team knows of the visit (date, service, what happened), without guests' personal details.
- The place's voice (formal or friendly, signed by whom, in which languages) and the general contact the place gives
  for follow-ups.
- What {{owner_display}} accepts to offer and in which cases (nothing, an invitation, a refund), if anything.

## Triage

| Kind | Examples | Reply |
|---|---|---|
| Praise | 5 stars, a dish named | short thanks, name what they liked, invite back |
| Mixed | good food, slow service | thank, acknowledge the issue plainly, what is done about it |
| Complaint | cold dish, wait, bill error | acknowledge, no excuse, no blame on the guest or a colleague, what changes, invite to contact the place |
| Serious | illness after a meal, an allergic reaction, discrimination, a safety issue, a staff member named or accused | no draft posted before the owner decides; a holding reply only if the owner asks; the case goes to the lead at once |
| Factual error | wrong opening hours, wrong place | polite correction with the fact |
| Doubtful or abusive | no sign of a visit, insults, a competitor | no argument; a neutral line or none; the owner decides whether to use the site's reporting process |

## Reply structure

1. Thanks, with the guest's display name as shown on the site, nothing more.
2. One specific line on what they wrote (shows it was read).
3. For a complaint: acknowledge and say sorry for the experience, without admitting facts not checked, and without
   explanations that sound like excuses.
4. What the place does or has done (only what is true and decided).
5. An invitation to continue through the place's general contact, never by asking for details in public.
6. Signature as the owner wants it.

Length: 40 to 90 words. One language: the review's.

## Template

```markdown
# Reviews: batch YYYY-MM-DD  (drafts, not posted)

| # | Site | Date | Rating | Kind | Needs owner first | Draft below |
|---|---|---|---|---|---|---|

## 1. <site>, <date>, <rating>
Review summary: <one line>.
Draft: <text>.
Facts to check before posting: <...>. Offer proposed: none | <...> (the owner decides).

## Themes this batch (for the kitchen and the floor)
| Theme | Count | Examples (dates) | Suggested action |
```

## Rules

- Never reveal anything about a guest's visit, booking, bill or health; never argue about facts in public.
- Never offer a refund, a gift or a free meal unless {{owner_display}} stated it for that case.
- Never ask for reviews in exchange for anything, never draft a review in a guest's name, never draft a reply that
  claims what the team did not do.
- Never blame a member of staff by name or role in public.

## Where it goes

`reviews/YYYY-MM-DD.md`; the themes of the month go into the weekly numbers (skill `weekly-numbers`) and, when a dish
is named often, into the next menu analysis.
