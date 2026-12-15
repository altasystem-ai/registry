---
name: segmentation
description: Defines the segments of the list by behaviour and recency before demographics, with RFM (recency, frequency, monetary) scores for a shop and engaged versus unengaged groups with exact dates, and says what each segment receives. Use for "segment the list", "who should get this", "VIP customers", "RFM", "engaged subscribers", "inactive contacts". Not for removing anyone from the list (that is the owner's decision, prepared with skill deliverability).
---

# Segments by behaviour and recency

## Inputs to ask for

- The contact export with, per contact: signup date, source, last open date, last click date, country, language,
  consent status. Opens are kept only as a weak sign (privacy features fake them).
- For a shop or a subscription: the order export (customer, date, amount) or per-customer totals.
- What the tool can filter on, so each rule can be built there.

## Order of priority

1. **Consent and status**: subscribed, unsubscribed, bounced, complained. Only subscribed people are segmented.
2. **Engagement by date**, from the last click (or last open when clicks are rare, said so):
   - active: clicked in the last 30 days;
   - engaged: clicked or opened in the last 90 days;
   - cooling: last activity 91 to 180 days ago;
   - unengaged: nothing in 180 days (candidates for win-back, then sunset);
   - new: signed up in the last 30 days (in the welcome sequence).
3. **Purchase behaviour** (shop): RFM.
4. **Stage of life**: trial, first-time buyer, repeat buyer, lapsed buyer.
5. **Declared preferences and demographics** last: language, country, topics chosen.

## RFM for a shop

Score each customer 1 to 5 on recency (days since last order), frequency (number of orders) and monetary (total
spent), using quintiles of the export. Then group:

| Group | Rule (R, F, M) | What it receives |
|---|---|---|
| Champions | R 5, F 4-5 | early access, referral ask, no discount |
| Loyal | R 3-5, F 3-5 | new products, reviews ask |
| Promising new | R 4-5, F 1 | post-purchase sequence, second order nudge |
| At risk | R 2, F 3-5 | win-back with a reason to return |
| Hibernating | R 1, F 1-2 | win-back, then sunset rules |

## Steps

1. Clean the export: drop unsubscribed, bounced and complained rows from the counts; note them apart.
2. Build the engagement groups with exact cut-off dates (write the dates, not "recently").
3. For a shop, compute RFM and the groups; for other models, use stage of life.
4. Size each segment. A segment under about 200 people is too small for its own campaign: merge it.
5. Say what each segment receives and how often, consistent with `calendar.md`.

## Template

```markdown
# Segments at YYYY-MM-DD (export of YYYY-MM-DD)

Subscribed: N. Unsubscribed, bounced, complained: N (not segmented).

| Segment | Rule as built in the tool | Size | Receives | Cap |
|---|---|---|---|---|
| Engaged | clicked or opened after YYYY-MM-DD | N | newsletter, campaigns | 2 a week |
```

## Mistakes to avoid

- Starting from age, gender or job title: behaviour predicts the next click far better.
- "Inactive" without a date: always the cut-off date and the field used.
- Segments the tool cannot build: write each rule with the tool's own filters.
- Names or addresses in the segment file: counts and rules only.

## Where it goes

`segments.md` in the workspace. Engagement figures go into the next `list-health` document; segment sizes used by a
campaign go into its brief.
