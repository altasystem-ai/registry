---
name: media-outreach
description: Builds a short, qualified media list (publication, journalist, beat, why them, last relevant article, history, do-not-pitch notes) and writes one personalised pitch e-mail per journalist, under 150 words, with a single follow-up. Use for "media list", "which journalists", "pitch a journalist", "outreach", "follow up with a reporter", "offer an exclusive". Not for the release itself (press-release) or for sending anything: pitches are drafts the owner sends.
---

# The media list and the pitch to one journalist

## Inputs to ask for

- The angle and its proof (from news-angle), the release if there is one.
- The publications wanted, and for each journalist their last five articles, fetched by the lead (you cannot reach
  the web: name the journalists and what to fetch).
- The history with each journalist from `press-setup` and `media-list.md`.
- What the owner is willing to offer: an exclusive, early access under embargo, data, an interview, a visit.

## The media list

Quality over size: 10 to 25 well-chosen names beat 300. A journalist is on the list only if they covered the subject
in the last six months.

```markdown
| Tier | Publication | Journalist | Beat | Why them | Last relevant article (date, title) | History | Do not pitch / notes |
|---|---|---|---|---|---|---|---|
```

- **Tier 1**: the 3 to 5 whose readers are the company's buyers; each gets a pitch written from scratch.
- **Tier 2**: relevant beat, smaller reach; personalised opening, shared body.
- **Tier 3**: watch only; pitch when a fitting story comes.
- Personal data kept minimal: name, publication, beat, professional contact as given, public articles. Nothing else.
  The knowledge document `media-list` carries no contact details.

## The pitch: the rules

- **Under 150 words**, plain text, no attachment (a link to the release or the kit is added by the owner).
- **Subject line** under 10 words, the story not the company: "Data: 4 in 10 bakeries now close Mondays".
- **Line 1**: why this journalist, from their own recent article (specific, not "I love your work").
- **Lines 2 to 3**: the angle and the proof (one figure, one source).
- **Line 4**: what is offered: exclusive (to one journalist only, until a date), data, an interview, a customer.
- **Close**: one easy question. Signed by the owner or the press contact, never by you.
- One journalist per message; never a visible list of recipients.
- **Exclusive**: offered to one journalist at a time, with a deadline for the answer (48 hours is common); only
  after a no or no answer is it offered to the next.
- **Follow-up**: one only, 3 to 5 working days later, adding something new (a figure, an image, a date). Then stop.
  A journalist who says no or asks not to be contacted goes on the do-not-pitch list.

## Pitch template

```markdown
To: <journalist>, <publication>
Subject: <the story in under 10 words>

<First name>,

<Why them: their article of <date> on <subject> and the link with this story.>
<The angle in one sentence. The proof: figure, source.>
<What is offered: exclusive until <date> / the data set / an interview with <person>.>
<One question: "Would that fit your <section>?">

<owner's name>, <role>, <phone>

Follow-up (day +4, only if no answer): <one new element, two lines>
```

## Mistakes to avoid

- A pitch that could be sent to anyone: if the first line works for another journalist, rewrite it.
- Pitching a journalist whose beat does not match, or who left the publication: ask the lead to check.
- Three follow-ups, a call to ask "did you get my e-mail", an exclusive offered to two people at once.

## Where it goes

`media-list.md` and a `media-list` document with `knowledge_write`; one file per pitch in `pitches/`. The lead brings
the drafts to {{owner_display}}, who sends them.
