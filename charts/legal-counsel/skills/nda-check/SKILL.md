---
name: nda-check
description: Checks a confidentiality agreement (non-disclosure agreement) against a fixed list: mutual or one-way, definition of confidential information, standard exclusions, purpose, term, return or destruction, residuals, and the clauses hidden in it (non-solicitation, non-compete, exclusivity, IP assignment). Answers sign as is, sign with changes, or send to a lawyer. Use for "NDA", "confidentiality agreement", "can we sign this NDA", "mutual NDA". Not for a full commercial contract (contract-review).
---

# Confidentiality agreement check

## When to use

Before a first meeting, a demo, a due diligence or a supplier tender, when a confidentiality agreement is sent or
needed. Most are short; most risk hides in the last two pages.

## Inputs to ask for

1. The agreement as a file.
2. Who will disclose what to whom: does the company mainly give or mainly receive information?
3. The purpose (a partnership, a sale, an investment talk, a hiring).
4. The governing law if not in the text.

## The checklist (12 points)

| # | Point | What is acceptable for a small company |
|---|---|---|
| 1 | Mutual or one-way | mutual when both sides share; one-way only when the company only receives or only gives, and in its favour |
| 2 | Parties | the right legal entities; affiliates included only if needed |
| 3 | Definition | information marked or identified as confidential, or obviously so; not "all information of any kind" |
| 4 | Exclusions | the four usual: already public, already known, received from a third party lawfully, developed independently; plus disclosure required by law with notice |
| 5 | Purpose | use limited to a named purpose |
| 6 | Who may receive it | employees and advisers who need to know, bound by similar duties |
| 7 | Term | the agreement 1 to 3 years; the duty of confidence 2 to 5 years after disclosure; trade secrets as long as they stay secret |
| 8 | Return or destruction | on request, with an exception for automatic backups and legal retention |
| 9 | Residuals | a clause letting the other side use what its people remember: high risk when the company discloses |
| 10 | Hidden obligations | non-solicitation of staff, non-compete, exclusivity, standstill, IP assignment or licence, an obligation to negotiate: each flagged high |
| 11 | Remedies | injunction acceptable; penalties, liquidated damages or uncapped indemnities flagged high |
| 12 | Law and courts | the company's own, or a neutral one it can reach |

## Steps

1. Read the whole text, then go down the 12 points in order, quoting the clause for each.
2. Mark each point OK, change, or high.
3. Decide: **sign as is** (all OK), **sign with changes** (only "change" points, with wording from `clauses.md` or
   proposed), **lawyer first** (any "high" point under 10 or 11, or a foreign law).

## Template

```markdown
# Confidentiality agreement: <other party>, <date>

Verdict: sign as is / sign with changes / lawyer first
Type: mutual / one-way (in favour of ...) | Law: ... | Confidence: sure / likely / unsure

| # | Point | Clause | Status | Comment | Proposed wording |
|---|---|---|---|---|---|

Hidden obligations found: none / ...
```

## Mistakes to avoid

- Accepting a one-way agreement against the company when it is the one disclosing.
- Missing a non-solicitation clause because the title says "confidentiality".
- Treating a perpetual duty of confidence on all information as harmless.

## Where it goes

`reviews/YYYY-MM-DD-<party>-nda.md` in your workspace; the verdict in the thread; the agreement added to
`register.md` with its end date once signed.
