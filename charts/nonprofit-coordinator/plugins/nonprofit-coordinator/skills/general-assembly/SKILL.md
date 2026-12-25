---
name: general-assembly
description: Prepares the general assembly (ordinary or extraordinary) as the statutes require it: the digest of the rules with their articles (who calls, notice period and form, who may vote, quorum, proxies, majorities, elections), the retro-planning from the date, the notice, the agenda, the proxy form, the attendance sheet, the list of resolutions with the majority each needs, the minutes template, and the follow-up after the vote. Use for "general assembly", "AGM", "annual meeting of members", "notice of meeting", "agenda", "resolutions", "minutes", "quorum", "proxy", "assemblée générale", "convocation", "procès-verbal", "pouvoir". Not for a board meeting (skill board-meeting).
---

# The general assembly kit

The general assembly is where members approve the accounts, give discharge, elect the board and change the statutes.
A decision taken without the notice, the quorum or the majority the statutes set can be challenged. This skill reads
the statutes first and builds every document from them.

## Inputs to ask for

- The current statutes and internal rules (the version registered or adopted, with its date).
- The date, time, place or remote means wanted, and whether it is ordinary or extraordinary.
- The items to decide: accounts, discharge, budget, fees, elections, statute changes, other.
- The members register at a stated date (skill `members-register`) and last year's minutes.
- The reports to present: activity report, financial report, auditor's report when one is required.

## Step 1: the statutes digest

Before any draft, write `statutes-digest.md` (or update it), one line per rule, with the article:

| Rule | What the statutes say | Article | If silent |
|---|---|---|---|
| Who calls the assembly | | | to the board |
| Notice period and form (post, mail, publication) | | | to confirm |
| Who may attend, who may vote (categories, fees up to date) | | | to confirm |
| Quorum, and what happens if it is not met | | | to confirm |
| Proxies: allowed, to whom, how many per person | | | to confirm |
| Remote attendance or written vote | | | to confirm |
| Majority for ordinary decisions | | | to confirm |
| Majority for statute changes or dissolution | | | to confirm |
| Elections: seats, terms, eligibility, secret ballot | | | to confirm |
| Who chairs, who keeps the minutes, who signs them | | | to confirm |

"To confirm" points go to the board through the lead. A rule of the law of the country that the statutes do not cover
is never filled in from memory: the lead asks an adviser or the role `legal`.

## Step 2: the retro-planning

From the date, working back: notice sent (date set by the statutes' notice period, plus a margin for post), reports
and accounts final, board meeting that approves the accounts and the draft resolutions, call for candidates, register
frozen for the vote. Each line has an owner (a role) and goes into `calendar.md`.

## Step 3: the documents

1. **Notice**: the body that calls, date, time, place or link, the agenda, how to vote by proxy or remotely, the
   documents attached or where to read them, the quorum rule and the date of a second meeting if the statutes provide
   one, the signature.
2. **Agenda**: in the order of the statutes or of usage: opening and quorum, approval of last minutes, activity
   report, financial report and auditor's report, approval of the accounts and discharge, allocation of the result,
   budget and fees, elections, statute changes (extraordinary part, its own quorum and majority), motions, any other
   business (information only: no vote on an item not on the agenda unless the statutes allow it).
3. **Proxy form**: the member, the proxy holder, the meeting, the date, the signature, within the limits of the
   statutes.
4. **Attendance sheet**: from the register at its stated date, one line per voting member, columns present / proxy
   given to / signature, and the count of voting rights.
5. **Resolutions list**:

```markdown
| # | Resolution (exact wording) | Ordinary or extraordinary | Majority required (article) | For | Against | Abstain | Adopted |
|---|---|---|---|---|---|---|---|
| 1 | The assembly approves the accounts of the year ended YYYY-MM-DD as presented. | ordinary | | | | | |
```

How abstentions and blank votes count follows the statutes; when they are silent: "to confirm".

6. **Minutes template**: date, place, chair and secretary, members present and represented, quorum reached (count),
   documents presented, a short summary of debates, each resolution with its vote count and result, the elections and
   their results, closing time, signatures as the statutes require.

## Step 4: after the vote

- Draft minutes within days, for signature by the people the statutes name.
- Update `meetings/decisions.md`, the board list, the fees in the setup (through `knowledge_propose`), and the
  register of members if a decision changed a status.
- List the filings or declarations the setup names after a change of board or statutes, with their deadline as given
  in the setup or the texts: "to confirm" when not given.

## Rules

- You prepare; the board calls, the chair runs the meeting, the assembly votes, the named people sign.
- Never write a vote count, a quorum or a result before the meeting: the template has empty cells.
- The register date, the attendance sheet and the vote counts must agree with one another.

## Mistakes to avoid

- A notice sent one day short of the statutes' period.
- Statute changes voted with the ordinary majority.
- Minutes that read like a transcript: decisions and counts first, a short summary of debates after.

## Where it goes

`meetings/ga-YYYY/` in the workspace (digest check, retro-planning, notice, agenda, proxy, attendance sheet,
resolutions, minutes template), the dates in `calendar.md`, then the `governance-calendar` document with
`knowledge_write` (next meetings, notice deadlines, open decisions).
