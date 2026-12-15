---
name: software-register
description: Keeps the register of every paid tool and licence (owner, plan, billing, seats paid and seats used, cost per year, renewal date, notice date, data held, sign-in method) from invoices, bank exports and user exports, then runs the seat review that finds unused seats, inactive accounts, duplicate tools and plans too large, and ranks the savings. Use for "what software do we pay for", "unused licences", "SaaS audit", "subscriptions", "too many tools", "renewal coming", "cut software costs". Not for the access review for compliance (role security) nor for negotiating a contract (role purchasing).
---

# Software and licence register, seat review

The register answers: what do we pay for, who owns it, how many seats are used, and when must we decide. The seat
review, every quarter and 60 days before each large renewal, turns it into savings.

## Inputs to ask for

- The bank or card export of the last twelve months, or the accounting export of the software and subscription
  accounts. This is the only way to find the tools nobody declared.
- The invoices or billing pages of each tool (plan, seats, price, billing period, renewal date).
- The user export of each tool with the last sign-in or last activity date.
- The staff list and the leavers since the last review.
- The contracts with a notice period (annual plans renewed automatically, reseller contracts).

## The register

```markdown
# Software register, updated YYYY-MM-DD (sources: <files and dates>)

| Tool | Purpose | Category | Owner (role) | Plan | Billing (monthly, yearly) | Seats paid | Seats used (active 30 d) | Cost per year | Renewal date | Notice date | Auto-renew | Sign-in (company sign-on, own sign-in, multi-factor) | Data held | Exit (export possible?) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

- **Category**: suite and mail, files, communication, sales, finance, design, development, project, other. Two tools
  in one category is a question to ask.
- **Seats used**: accounts with activity in the last 30 days, from the export. No export: "unknown".
- **Notice date**: renewal date minus the notice period of the contract (often 30 days for a yearly plan, up to 90
  for a reseller contract). This is the real deadline: after it, the money is committed.
- **Cost per year**: in the currency billed, tax treatment as on the invoice, and noted so.

## The seat review, step by step

1. **Find every tool**: list every software or subscription line of the bank export; each one missing from the
   register is added with "owner unknown" and a question to the lead. Free tools that hold company data are added too.
2. **Count seats**: paid against active in 30 days. A seat inactive for 60 days is "unused"; a seat of a leaver is
   "to remove now" (skill `joiner-leaver`).
3. **Check the plan**: a feature paid for in a higher plan that nobody uses, or a monthly plan on a tool used all year
   (a yearly plan is often cheaper; the saving is computed from the two prices, never assumed).
4. **Find duplicates**: two tools in one category, or a tool that the main suite already includes. Propose one, with
   the cost of moving (data to move, people to train).
5. **Check the dates**: every renewal in the next 90 days, with its notice date, goes to the top of the review.
6. **Rank the savings**: per line, the yearly saving, the effort (low, medium, high) and the date by which to act.
7. **Write the decisions** asked of {{owner_display}}: one line each, "remove N seats", "downgrade", "cancel",
   "move to yearly", "keep with reason".

## Template of the review

```markdown
# Seat review YYYY-MM-DD

Tools: N (N paid). Cost per year: <amount>. Seats paid N, used N (N %). Possible saving: <amount> a year.

## Renewals in the next 90 days (tool, renewal, notice date, decision needed)
## Savings, ranked (tool, change, saving a year, effort, act by)
## Tools without owner or without export
## Duplicates and overlaps
## Decisions asked (one line each)
```

## Rules and thresholds

- Every tool has one owner, a role, who answers "do we still need it" at each renewal.
- A tool that holds company data has an exit line: can the data be exported, in which format, by whom.
- A tool without company sign-on or multi-factor goes to the rollout plan (skill `sign-in-rollout`).
- A seat is removed only after the owner of the tool and the holder's manager agree; you propose, a person acts.

## Mistakes to avoid

- Building the register from memory: the bank export finds the forgotten tools.
- Counting created accounts as used: only activity dates count.
- Missing the notice date and seeing only the renewal date.
- Copying full user lists into knowledge: the workspace keeps the detail, knowledge gets counts.

## Where it goes

`software/register.md` and `software/YYYY-MM-DD-seats.md` in the workspace, then a `software-register` document with
`knowledge_write` (tools, seats paid and used, cost per year, the renewals of the next 90 days), superseding the
previous one. The renewal and notice dates feed skill `it-budget`.
