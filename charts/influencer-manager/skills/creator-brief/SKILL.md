---
name: creator-brief
description: Writes the creator brief for one campaign and one creator: background, goal, audience, deliverables with formats and dates, at most three key messages, claims allowed and forbidden, the mandatory disclosure of the commercial relationship under the rules of the country, usage rights, approval steps, tracking and the statistics to send back. Use for "brief for the influencer", "creator brief", "content brief for a creator", "what must the creator say", "disclosure rules", "#ad", "usage rights". Not for the contract (skill contract-points).
---

# The creator brief, disclosure and usage rights

A brief gives the creator what is needed to make good content in their own voice, and what must not move: the
disclosure, the claims, the dates and the rights.

## Inputs to ask for

- The campaign and the creator log; the strategy's goal and measure.
- The blocks `offer`, `voice`, `material` (approved claims and proofs, product facts), and `creator-setup` (country
  of the company, countries of the audience, who approves).
- The deliverables agreed in principle, the usage wanted, the dates, the code or link.

## The brief, section by section

1. **About the brand and the product**: three lines, facts only, from `material`.
2. **Goal and audience**: what the campaign wants and who should feel it is for them.
3. **Deliverables**: platform, format, length, number, publication window, whether stories carry a link, how long
   posts stay online (ask at least as long as the usage period).
4. **Key messages**: at most three, each with its proof. The creator says them in their own words.
5. **Do and don't**: the claims allowed word for word where they are regulated (health, results, prices, "free",
   comparisons with competitors), what not to show (competitor products, unsafe use, people under 18 without
   consent), the brand's excluded topics.
6. **Disclosure** (below): the exact words for the countries concerned, where they go, the platform tool to switch on.
7. **Usage rights** (below): what the brand may do with the content, where, for how long.
8. **Approval**: draft sent by a date, at most two rounds of changes on facts, claims and disclosure, not on the
   creator's style; who approves (from `creator-setup`).
9. **Tracking and figures**: the code or link, the statistics screenshots to send 7 and 30 days after posting
   (reach, views, interactions, link clicks, audience countries).
10. **Practical**: dates, product shipping, fee and payment date as agreed, the contact person.

## Disclosure of the commercial relationship

The rule applies to paid posts, affiliate links and codes, and to gifted products when the brand asks for something
or the creator posts about the gift. It must be clear, placed where people see it before they engage (start of the
caption, on the video itself, said aloud in audio and video), in the language of the audience. The platform's paid
partnership label helps but may not be enough alone. Common rules as known, always marked "to confirm with the
lawyer" because rules and guidance change:

| Country or area | Words used | Points to know |
|---|---|---|
| European Union | depends on the country | hidden advertising is an unfair commercial practice; national rules add specific words |
| France | "Publicité" or "Collaboration commerciale" | influence law of June 2023: mention visible for the whole content; "Image retouchée" or "Image virtuelle" on altered or generated images; some products and services banned or restricted; a written contract required above an amount set by decree |
| Germany | "Werbung" or "Anzeige" | at the start, clearly visible; gifted products are usually treated as advertising |
| United Kingdom | "Ad" or "#ad", up front | advertising code and consumer protection guidance; "gifted" alone covers only a gift with no control by the brand; affiliate links count as ads |
| United States | "Ad", "Sponsored", "Paid partnership", "Thanks to <brand> for the free product" | endorsement guides: clear and conspicuous, in the video and the caption; a gift is a material connection; fake or bought reviews are banned |
| other countries | ask the lawyer | write "rule to confirm" and stop the brief from going out |

The country is that of the audience aimed at, and the company's own country; when they differ, both rules are
listed and the stricter one is used.

## Usage rights

| Right | Ask | Usual way |
|---|---|---|
| repost on brand accounts (organic) | which accounts, credit to the creator | often included, stated anyway |
| paid ads with the content (from the brand's account, or from the creator's account through the platform's partnership ads) | duration (30, 90 days, 12 months), countries, platforms | paid apart, per period |
| use on the website, e-mails, shop pages | duration, places | paid apart or included, stated |
| edits | cuts and subtitles allowed; no change of meaning | stated |
| raw footage | yes or no | paid apart |
| exclusivity | competitor category, duration | paid apart, kept short |

Never "perpetual, all media, worldwide" by default: it costs more and creators refuse it. Music: trending sounds in
the app are often not licensed for paid ads; ads use licensed or original music.

## Template

```markdown
# Creator brief: <campaign> x <handle>, YYYY-MM-DD

## The brand and the product
## Goal and audience
## Deliverables
| Platform | Format | Length | Number | Window | Stays online until |
|---|---|---|---|---|---|
## Key messages (in the creator's own words)
## Do / don't
## Disclosure (country: ...; rule to confirm with the lawyer: yes/no)
Words: ... | Where: ... | Platform label: on
## Usage rights
## Approval: draft by YYYY-MM-DD, two rounds, approver ...
## Code, link and figures to send back (day 7 and day 30)
## Dates, shipping, fee and payment as agreed
```

The template addresses the creator in the brand's voice from the block `voice`; the owner adapts it before sending.

## Quality checks

- [ ] Disclosure words, place and countries written; the brief does not go out while the rule is "to confirm".
- [ ] At most three key messages; every claim comes from `material`.
- [ ] Usage rights match what will be paid and what the contract says (skill `contract-points`).
- [ ] Changes asked in approval are limited to facts, claims and disclosure.

## Where it goes

`briefs/YYYY-MM-<campaign>-<handle>.md`; the creator log moves to "briefed" when the owner sends it.
