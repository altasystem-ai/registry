---
name: donor-stewardship
description: Keeps individual donors close (segments by recency, frequency and amount; the donor cycle identify, cultivate, ask, thank and report; a stewardship calendar by tier), drafts the letters of thanks of each batch of gifts, and lists the tax receipts to issue under the rules recorded in the setup, never from memory. Use for "donors", "thank donors", "letter of thanks", "donor retention", "stewardship plan", "tax receipt", "major donor", "monthly givers", "donateurs", "fidélisation", "lettre de remerciement", "reçu fiscal". Not for grants from public bodies or foundations (role grants) nor for planning an appeal (skill appeal-plan).
---

# Donor stewardship and letters of thanks

A donor who is thanked quickly and told what the gift did gives again; a donor who hears nothing until the next ask
rarely does. Stewardship is everything between two asks. The method uses the donor cycle of fundraising practice
(identify, cultivate, ask, thank, report, then again) and a simple segmentation by recency, frequency and amount.

## Inputs to ask for

- The export of gifts over the period: donor ID, date, amount, method, campaign, restriction if the donor named one,
  consent for contact, and whether a receipt was asked.
- The current stewardship plan, if any, and the last batch of thanks sent.
- From the setup: whether the association may issue tax receipts, for which gifts, the mentions required, the
  threshold or timing rules, and who signs. When the setup is silent or not confirmed, every receipt line reads
  "receipt rules to confirm" and no receipt draft is written.
- The `voice` block and two or three true stories the association may share (with consent).

## Step 1: segments

From the gifts export, for each donor (by ID, never by name in the summary):

- **Recency**: last gift within 12 months, 13 to 24 months, older.
- **Frequency**: first-time, repeat (two gifts or more), regular (standing order or monthly).
- **Amount**: three bands set from the association's own distribution (for example the top tenth of donors by total
  given, the middle, the rest), written with the figures they come from.

Tiers to steward differently: `first-time`, `regular`, `repeat`, `top band`, `lapsed` (no gift for over 12 months).
Retention rate = donors of last year who gave again this year / donors of last year. First-time donor retention is
written apart: it is usually the weakest and the most useful to improve.

## Step 2: the rule of thanks

- Every gift is thanked, whatever its amount, within the delay the board set (aim for a few days; write the actual
  median delay of the batch).
- The letter of thanks names the gift's use in concrete terms the association can prove, or the general purpose when the
  gift is unrestricted. A restricted gift is thanked for that restriction and recorded as restricted for the
  treasurer.
- Tone from the `voice` block: warm, specific, short, signed by a person.

Letter draft structure (at most 150 words):

1. Thank you, with the amount and the date for a first or a top band gift.
2. What the gift makes possible: one concrete line, from the activity records.
3. A short true story or figure from the latest report, with its source.
4. An invitation that is not an ask: visit, an event, the newsletter, a reply.
5. Signature: a named role (president, coordinator), with the association's contact.

Variants: first-time, regular, top band, in memory or tribute (no request in it), gift from a company (receipt rules
may differ: "to confirm").

## Step 3: receipts

A list for the treasurer, never the receipts themselves:

```markdown
| Donor ID | Gift date | Amount | Kind (cash, in kind, membership fee) | Receipt asked | Eligible under setup rules | Note |
|---|---|---|---|---|---|---|
```

A membership fee, a ticket or a purchase is not a gift until the setup's rules say how it is treated: such lines read
"to confirm with the treasurer". The receipt is numbered, issued and signed by the person the setup names.

## Step 4: the stewardship calendar

```markdown
# Stewardship plan YYYY

| Tier | Count | Thank within | Reports during the year | Invitations | Next ask (with appeal-plan) | Owner |
|---|---|---|---|---|---|---|
| first-time | n | days | welcome note at 1 month, impact note at 6 months | open day | after 6 months | coordinator |
| top band | n | days | personal note from the president, short report twice a year | one visit | per board decision | president |

## This quarter: dates, messages, who prepares, who signs
## Lapsed donors: one reactivation message per year, with news, not guilt
```

The "thank, report, ask" balance: at least two contacts that ask nothing for each contact that asks.

## Rules

- No amount, gift history or personal detail of a named donor in a knowledge document or a report; counts and bands
  only. Public thanks by name only with the donor's consent.
- A donor's request to stop contact, to be anonymous or to see their data is recorded at once and handed to the lead
  (and the role `privacy` when present).
- Never promise a use of the gift that the board has not decided.

## Mistakes to avoid

- Thanking only large gifts: first-time small donors are the future regular givers.
- A letter of thanks that ends with another ask.
- Receipt mentions copied from another country or last year's letter.

## Where it goes

`donors/stewardship-YYYY.md` and `donors/thanks/YYYY-MM-DD.md` in the workspace, the stewardship dates in
`calendar.md`, then a `donor-stewardship` document with `knowledge_write` (tiers and counts, retention, thanks
pending, the quarter's calendar), superseding the previous one.
