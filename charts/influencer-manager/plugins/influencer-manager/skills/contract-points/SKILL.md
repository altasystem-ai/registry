---
name: contract-points
description: Lists the points of a creator or ambassador agreement in plain words for the lawyer: parties, deliverables, dates, approval, disclosure, claims, usage rights, exclusivity, fee and payment, gifted products, content staying online, figures to send, cancellation, conduct, minors, data, tax status and governing law, with the open questions. Use for "influencer contract", "creator agreement", "what should the contract say", "contract checklist for the lawyer", "ambassador agreement". Not a contract: the lawyer writes it.
---

# Contract points for the lawyer

A summary of what was agreed and what is still open, so that the lawyer drafts or checks the agreement quickly. It
is not a contract and says so at the top.

## Inputs to ask for

- The brief (skill `creator-brief`), the creator log, the messages exchanged (saved as text), the creator's rate card
  or quote, the creator's or agent's own contract if sent.
- The countries of the company, of the creator and of the audience; whether the creator is an individual, a company
  or represented by an agent.

## The points

| # | Point | What to write |
|---|---|---|
| 1 | Parties | the brand's company, the creator (or their company), the agent if any |
| 2 | Deliverables | platform, format, number, length, publication window, as in the brief |
| 3 | Approval | draft date, number of rounds, what may be changed, who approves, deadline for the brand's answer |
| 4 | Disclosure | the words and places of the brief; the creator's duty to use them; the brand's duty to ask for them |
| 5 | Claims and conduct during the campaign | claims allowed, no false statements, compliance with the platform's rules |
| 6 | Content stays online | minimum period; no deletion before it without notice |
| 7 | Usage rights | each right of the brief: media, places, countries, start, duration, edits, raw footage |
| 8 | Exclusivity | category, competitors named or defined, duration, paid or not |
| 9 | Fee | amount, currency, what it covers, taxes, usage paid apart |
| 10 | Payment | invoice required, date (for example 30 days after posting), deposit if any |
| 11 | Gifted products | list, value, kept by the creator or returned |
| 12 | Commission | rate, code or link, attribution rule (skill `affiliate-programme`) |
| 13 | Figures to send | screenshots of statistics at day 7 and day 30 |
| 14 | Cancellation and changes | notice, kill fee for work done, what happens if a date slips on either side |
| 15 | Conduct | what allows the brand to end the agreement (behaviour that harms the brand), and what it means for content already live |
| 16 | Intellectual property | who owns the content; licence to the brand per point 7; music and third-party elements cleared by whom |
| 17 | Minors | if the creator or a person shown is under 18: guardians' consent and the national rules on child creators |
| 18 | Personal data | what each party receives (shipping address, figures) and how long it is kept |
| 19 | Country rules | written contract duties and mandatory clauses in the country (for France, the 2023 influence law), to confirm |
| 20 | Governing law and disputes | country, court or mediation |

## Template

```markdown
# Contract points: <handle> x <brand>, YYYY-MM-DD

Not a contract. Summary for the lawyer of what was agreed in principle and what is open.

| # | Point | Agreed in principle | Source | Open question |
|---|---|---|---|---|

## Risks to look at first
## Questions for the lawyer
## Documents attached (inbox files)
```

## Quality checks

- [ ] Every agreed point names its source (message, quote, brief); everything else is an open question.
- [ ] Usage rights, fee and brief say the same thing.
- [ ] No payment detail and no personal address of the creator in the file: "as in the creator's invoice".
- [ ] Sent to the role `legal` through a thread, or to the lead when the space has no such role.

## Where it goes

`contracts/YYYY-MM-DD-<handle>.md`; the creator log moves to "contracted" only when the owner says it is signed.
