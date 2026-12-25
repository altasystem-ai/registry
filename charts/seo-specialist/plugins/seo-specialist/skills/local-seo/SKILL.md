---
name: local-seo
description: Works on local search for a business that serves customers in a place - the business profile checklist (name, categories, address or service area, hours, services, photos, posts, questions), the consistency of name, address and phone across directories (citations), the location pages of the site, and the reviews plan (asking every customer within the platforms' rules, replying to each review, reading themes) with reply drafts. Use for "local SEO", "business profile", "map listing", "near me", "citations", "directories", "reviews", "reply to this review", "location page", "we have several shops". Not for a site with no place served (skill keyword-map) nor for publishing anything (the owner does).
---

# Local search: profile, citations, reviews

Local results are ranked on three factors that the engines describe publicly: relevance (does the profile match the
search), distance (from the searcher or the place named) and prominence (how known the business is: reviews, links,
mentions). Distance cannot be changed; the rest can.

## Inputs to ask for

- The business profile as exported or copied as text: name, primary and secondary categories, address or service
  area, phone, website link, hours and special hours, attributes, services or products, description, photos count,
  posts, questions and answers. Its insights export if available (searches, calls, direction requests, clicks).
- The places served and, for several locations, one line per location.
- The list of directories, maps and industry sites where the company appears, as the lead can find them, with the
  name, address and phone as shown.
- The reviews export: platform, date, rating, text, reply or not.
- The site's contact and location pages as HTML.

## The business profile checklist

1. **Name**: the real business name as on the shopfront and documents, nothing added (adding a keyword breaks the
   platforms' guidelines and can suspend the profile).
2. **Primary category**: the most specific one that describes the core business; secondary categories only for
   services really offered.
3. **Address or service area**: an address only where customers are received during opening hours; otherwise a
   service area. No virtual office.
4. **Hours**, special hours for holidays, attributes that are true.
5. **Services or products** with a short description each, matching the site's pages.
6. **Description**: what the business does, for whom, where, in plain words; no links, no offers.
7. **Photos**: real, recent, of the place, the team, the work. **Posts**: news, offers or events, dated.
8. **Questions and answers**: the real frequent questions, answered by the owner.
9. **Website link**: to the matching location page, with tracking parameters if the analytics need them.

## Citations: name, address, phone

1. Build the table: directory, name, address, phone, website, categories, as shown, against the reference version.
2. Flag every difference (abbreviations aside): old address, old phone, wrong name, duplicates.
3. Rank: the main maps and data aggregators of the country, then industry and local directories, then the rest.
4. Write each correction as a ready request (field, current value, correct value) for the lead to submit.

## Location pages

One page per real location or served town where there is something specific to say: address and map, hours, the
team, services offered there, local reviews, how to get there, local proof (projects done there). Pages that only swap
the town name are doorway pages: never.

## The reviews plan

1. **Ask every customer**, at the moment of satisfaction (after delivery, at the end of a job), with a direct link,
   in a short message the lead sends. Never ask only happy customers, never offer anything in exchange, never write or
   buy reviews: the platforms forbid these practices and consumer law in many countries does too.
2. **Reply to every review** within a few days: thank by first name if shown, refer to the detail, for a negative
   review acknowledge, give the fix or a way to talk offline, never argue, never disclose personal data.
3. **Read the themes** monthly: what customers praise and complain about, counted; complaints go to the lead as
   facts for the business, praise as words for the role `copy`.
4. **Fake or abusive reviews**: list them with the reason; the owner reports them through the platform's process.

## Template

```markdown
# Local search  (YYYY-MM-DD; sources: <files>)
## Profile: field | now | proposed | why
## Citations: directory | name | address | phone | issue | correction
## Location pages: to create, to improve
## Reviews: count, average, share replied, median days to reply, themes (n of N)
## Replies drafted (one per review, for the owner to post)
## This month: three actions, who does them
```

## Mistakes to avoid

- A keyword in the business name, a fake address, a second profile for the same place.
- Location pages copied from one town to the next.
- Replies that copy the same sentence to every review.

## Where it goes

`local/profile.md`, `local/citations.md` and `local/reviews.md` in the workspace; the state and the month's actions in
the knowledge document `seo-audit`. Reply drafts and correction requests go to the lead; you post nothing.
