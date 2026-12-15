---
name: account-list
description: Builds and qualifies a list of target accounts from a raw export or sources the lead provides, scores each account against the ideal customer profile and its signals, chooses the right contact per account and checks the list against the do-not-contact file. Use for "build a list", "qualify these accounts", "who should we contact at", "clean this export", "find the right person". Not for writing messages (cold-sequence) nor for deep research on one account (account-research).
---

# A qualified list of accounts

A list is good when every line could be defended in one sentence: why this company, why this person, why now.

## Inputs to ask for

- `icp.md` (less than 90 days old) or run `icp-signals` first.
- The raw material: an export from the company's data source, a list of event attendees, a list of companies like a
  won deal. Ask the lead for the columns below; you do not fetch them yourself.
- How many accounts are wanted, and the segment.
- The block `outreach-rules` (countries, daily limit) and `do-not-contact.md`.

## Steps

1. **Size it to the sending capacity.** Accounts per week = mailboxes x daily limit x 5 days / steps per sequence,
   roughly. With 2 mailboxes at 30 a day and 4 steps, about 75 new accounts a week. Do not build 1,000 lines for a
   capacity of 75.
2. **Remove first**: current customers, open deals, competitors, partners, excluded sizes and countries, every
   domain and person on `do-not-contact.md`, and duplicates (same domain = same account).
3. **Score each account**: fit 0 to 3 times signal 0 to 3, as in `icp.md`. Write the signal and its date in the line.
   No signal found: score 0 for signal, the account waits.
4. **Choose one contact per account**, the champion persona by default; the economic buyer only in companies under
   50 people. One person per account at a time: a second contact comes only after the first sequence ends.
5. **Check each contact**: a role that matches a persona, a work address (never a personal one), the source and its
   date. An address not verified by the data source is flagged `unverified`: it does not go into the first batch.
6. **Split in tiers**: tier A gets account research and a personal first line; tier B gets a segment message with
   one personal line; the rest waits.

## Template: `accounts/YYYY-MM-DD-<segment>.md`

```markdown
# <Segment>, YYYY-MM-DD (N accounts: A tier A, B tier B)

Source: <export or list, date, given by the lead>. Checked against do-not-contact.md on YYYY-MM-DD.

| Account | Domain | Size | Country | Fit | Signal (date) | Score | Tier | Contact | Role | Address status | Source |
|---|---|---|---|---|---|---|---|---|---|---|---|

## Removed
| Account | Reason (customer, open deal, do-not-contact, out of ICP, duplicate) |
|---|---|

## Questions for the lead
- ...
```

## Thresholds

- Unverified or risky addresses above 5 % of a list: send the list back for verification before any sequence.
- Expected bounce rate after verification under 2 %.
- Tier A should be 15 % to 30 % of the list. More means the scoring is too loose.

## Mistakes to avoid

- Writing to three people in the same company on the same day.
- Keeping a contact's private details (home, family, personal profiles): the business contact only.
- Guessing an address pattern and treating it as verified.

## Where it goes

The file in `accounts/`, then `knowledge_write` of kind `target-accounts`: the segment, the counts by tier, the top
signals, the date, without the contacts' addresses.
