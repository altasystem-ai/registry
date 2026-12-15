---
name: campaign-tracker
description: Keeps the tracker of a creator campaign (one line per creator and deliverable, from contact to payment) and its content approval log, where each draft is checked against the brief, the claims allowed and the disclosure required before the owner approves it. Use for "campaign tracker", "where are we with the creators", "check this draft post", "approve this influencer content", "content approval", "is the disclosure right". Not for the final figures (skill campaign-report).
---

# Campaign tracker and content approval log

One file per campaign shows, at a glance, who must do what by when, and keeps the trace of every draft checked and
every decision taken.

## Inputs to ask for

- The shortlist, the briefs and the creator logs of the campaign.
- Each update the lead brings: replies, signatures, shipping dates, drafts, links of live posts, figures, invoices.
- For an approval: the draft (caption text, script, screenshots or a description of the video), the brief, the date.

## The tracker

States: contacted, agreed, contract signed, product shipped, product received, draft due, draft received, changes
asked, approved, live, figures received, invoiced, paid. A line moves only on a fact the lead reports, with its date.

Each week while the campaign runs:

1. Update each line from the lead's news.
2. List what is late (a date passed with no fact) and who must act: the creator, the brand, the shipper.
3. Name the three actions of the week, each with a person and a date.
4. Check the money: committed, invoiced, paid, against the budget.

## The content approval check

For each draft, in this order; any "no" on 1 to 3 means "changes asked":

1. **Disclosure**: the words of the brief, in the right place (start of the caption, on screen, said aloud), the
   platform's paid partnership label planned, in the language of the audience.
2. **Claims**: only claims from `material`; no health, result, price or comparison claim beyond them; no promise the
   product cannot keep.
3. **Safety and rules**: nothing excluded in `creator-setup`; no unsafe use; people under 18 shown only with consent;
   altered or generated images labelled when the country requires it; music cleared if paid usage is planned.
4. **Brief**: deliverable, format, key messages, code or link, date.
5. **Style**: not changed. Feedback on the creator's voice is limited to facts, claims and disclosure.

Feedback goes as numbered, short, specific points the creator can apply in one round.

## Template

```markdown
# Campaign: <name> (YYYY-MM-DD to YYYY-MM-DD)

Budget: ... | Committed: ... | Invoiced: ... | Paid: ... | Live: n / planned n

| Creator | Deliverable | State | Since | Next action | Who | By | Code/link | Live link |
|---|---|---|---|---|---|---|---|---|

## Late
## This week's three actions

## Content approval log
| Date | Creator | Draft | Disclosure | Claims | Safety | Brief | Decision (approve / changes / refuse) | Points sent | Approved by |
|---|---|---|---|---|---|---|---|---|---|
```

## Quality checks

- [ ] No line changes state without a fact and a date.
- [ ] No draft is marked approved when the disclosure is missing or wrong; the decision itself is the owner's or the
      approver named in `creator-setup`.
- [ ] Live posts are checked once more at day 1: disclosure still there, link or code working (as reported by the
      lead).

## Where it goes

`campaigns/<campaign>.md`, the creator logs, and the knowledge document `creator-campaigns` each month while the
campaign runs (states and counts, no personal details). An approval check answers the `approval` thread as a note.
