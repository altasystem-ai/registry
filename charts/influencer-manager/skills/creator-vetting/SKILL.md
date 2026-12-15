---
name: creator-vetting
description: Scores a shortlist of creators from the profiles, media kits, screenshots and exports of statistics placed in the workspace, on audience fit, engagement quality, signs of fake followers or bought engagement, brand safety and cost, with knock-outs first, tiers and the questions to ask each creator. Use for "evaluate these influencers", "creator shortlist", "is this creator real", "fake followers", "vet a creator", "which creators should we pick". Not for writing to them (skill creator-outreach) or deciding the programme (skill creator-strategy).
---

# Evaluating a creator shortlist

A creator is chosen for the audience that trusts them, not for the follower count. Every score names its source; a
figure the creator gave is "as stated by the creator" until a screenshot of the platform's own statistics backs it.

## Inputs to ask for

- The campaign: goal, product, countries, platform, model and budget (skill `creator-strategy`).
- For each creator, in `inbox/`: the handle and platform, the media kit, screenshots of the audience statistics from
  the platform (countries, cities, age, gender, follower growth over 90 days, reach and views of recent posts), the
  last 12 to 20 posts saved as text with their likes, comments, shares, saves and views, and the rates if known.
- The exclusions in `creator-setup` (brands, topics, creators).

## Steps

1. **Knock-outs before scoring**, each written with its reason: audience mostly outside the countries served, a
   competitor partnership in the period, an excluded topic in recent posts, past paid posts with no disclosure, a
   creator under 18 without the lawyer's answer (see `AGENTS.md`), content that clashes with the block `voice`.
2. **Compute engagement** on the last 12 posts, excluding paid and giveaway posts:
   - by followers: (likes + comments + shares + saves) / followers, per post, then the median;
   - by reach or views, when screenshots give them: interactions / reach, which is the better figure;
   - for video: median views / followers.
   Compare each creator with the creator's own median and with the others of the same tier in the list, not with a
   universal benchmark: engagement usually falls as the account grows.
3. **Read the comments** of three posts: share of comments that relate to the content (questions, stories, opinions)
   against generic ones (emoji only, "nice", repeated phrases, the same accounts on every post).
4. **Signs of fake followers or bought engagement** (a sign is not a proof; two or more make a question to the
   creator, three or more a knock-out unless the creator explains):
   - a jump in followers in a few days with no viral post to explain it;
   - an audience country that does not match the creator's language and content;
   - likes high and comments very few, or comments many and generic;
   - views far below followers on every video;
   - engagement that swings strongly from post to post with no reason;
   - the same small group commenting on every post (engagement groups);
   - a follower list with many accounts without photo, posts or real names (from screenshots the lead provides).
5. **Brand safety**: read the last 6 to 12 months of saved posts and captions for hate, harassment, violence, adult
   content, drugs, dangerous challenges, health or money claims, misinformation, public disputes; note competitor
   partnerships and how often the creator posts ads (more than one paid post in three weakens trust).
6. **Score** each creator, weights written first and adapted to the goal:

   | Criterion | Weight | 5 looks like |
   |---|---|---|
   | Audience fit (country, age, interests) | 30 | most of the audience in the countries and ages served |
   | Engagement quality | 25 | above the tier's median, real comments |
   | Authenticity (no fake signs) | 15 | none of the signs |
   | Content fit and quality | 15 | the product fits naturally, the format suits the goal |
   | Brand safety and disclosure history | 10 | nothing found, past ads disclosed |
   | Cost and terms | 5 | within budget, usage rights possible |

   Score each 1 to 5; total = sum of (score / 5 x weight). An unknown fact scores 2 and is marked "to check".
7. **Tiers**: A from 75 (approach first), B from 60 (reserve), C below (not this campaign).
8. **Questions to ask** each A and B creator, through the owner: missing screenshots, audience countries, rates,
   past brand results, availability, exclusivities in force.

## Template

```markdown
# Shortlist: <campaign>, YYYY-MM-DD

Goal: ... | Platform: ... | Countries: ... | Weights: (table) | Sources: inbox files ...

## Knock-outs
| Handle | Reason | Source |
|---|---|---|

## Scores
| Handle | Tier | Followers | Eng. by followers | Eng. by reach | Audience in target countries | Fake signs | Safety | Score | A/B/C | To check |
|---|---|---|---|---|---|---|---|---|---|---|

## Questions for each creator (drafts, sent by the owner)
```

## Mistakes to avoid

- Choosing on followers; paying for an audience in the wrong country.
- Calling someone a fraud: write the signs and the question, never an accusation.
- Scoring from the media kit alone; asking for platform screenshots is normal and creators expect it.
- Keeping personal details in the shortlist: a handle, a platform and figures are enough.

## Where it goes

`shortlists/YYYY-MM-<campaign>.md`, a creator log per scored creator in `creators/`, and the knowledge document
`creator-shortlist` (handles, tiers and scores only).
