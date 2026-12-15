---
name: press-release
description: Writes a one-page press release on the inverted pyramid (a headline that states the fact, dateline, the five Ws in the first paragraph, one spoken quote, sourced figures, boilerplate, contact) and keeps the press kit (fact sheet, biographies, product description, figures, images list, past coverage). Use for "write a press release", "announcement", "press kit", "fact sheet", "boilerplate", "media kit". Not for the pitch e-mail to a journalist (media-outreach).
---

# The press release and the press kit

## Inputs to ask for

- The angle (from news-angle) and the date and time of release, with any embargo decided by the owner.
- The figures and their sources; the customers or partners named and whether they agreed.
- The person quoted, and their own words on the subject (a voice note, notes, an e-mail): you shape their words,
  you do not invent their thought.
- The press contact and the boilerplate from `press-setup`, the images available with their credits.

## Release: the rules

- **One page**, 300 to 500 words. Inverted pyramid: the most important first, so a cut from the bottom loses
  nothing essential.
- **Headline**: states the fact with a verb, under 12 words, no adjective the facts do not prove. A subheadline may
  add the main figure.
- **Dateline**: CITY, date. Then the first paragraph, 35 to 50 words: who, what, when, where, why.
- **Second paragraph**: why it matters, with the main figure and its source.
- **One quote**, two or three sentences, that sounds spoken and says something a fact cannot (a reason, a feeling,
  a view). Test: would a person say it aloud? "We are thrilled to announce" fails.
- **Facts and figures**: each with its source and date; a survey states its sample and period.
- **Availability**: price, date, where, for whom.
- **Boilerplate** ("About <company>"): 50 to 80 words, the same each time, from `press-kit`.
- **Contact**: the press contact's name, role, professional e-mail and phone, as given in `press-setup`.

## Release template

```markdown
**EMBARGOED UNTIL <date, time, zone>** | or | **FOR IMMEDIATE RELEASE**

# <Headline: subject, verb, fact>
## <Subheadline with the main figure>

CITY, date. <Who did what, when, where, and why, in 35 to 50 words.>

<Why it matters: the figure, its source.>

"<Quote that sounds spoken>," said <first name last name>, <role> of <company>.

<Details: how it works, for whom, price, availability.>

<Second proof: customer, partner or data, agreed and sourced.>

### About <company>
<boilerplate>

### Press contact
<name>, <role>, <professional e-mail>, <phone>
Images and press kit: <where the owner will put them>
```

## Press kit: the contents

| Piece | Content |
|---|---|
| Fact sheet | founded, founders, location, team size, customers or users, what it sells, main figures with dates |
| Biographies | each spokesperson in 50 and in 150 words, third person, the topics they can speak on |
| Product description | what it does, for whom, price, availability, in 150 words, no jargon |
| Figures | the figures journalists may quote, each with its source and date |
| Images list | file name, subject, credit, orientation, high resolution available: yes/no |
| Past coverage | publication, date, title, one line on what it said |
| Releases | the last releases, newest first |

## Checklist before handing over

- Headline with a verb and a fact; dateline present; first paragraph answers the five Ws.
- Every figure sourced; every named customer agreed; every quote agreed by its speaker.
- One page; no "leading", "unique", "revolutionary"; no exclamation mark.
- Language of the publication aimed at.

## Where it goes

`releases/YYYY-MM-DD-<topic>.md` marked draft, and the kit in `kit/`, with a `press-kit` document (fact sheet and
boilerplate) written with `knowledge_write`. The lead brings the release to {{owner_display}}, who approves and sends.
