---
name: customer-feedback
description: Reads NPS or CSAT results and customer comments correctly (small samples, response rate, themes), drafts the loop-closing replies, prepares testimonial requests for happy customers, and turns recurring asks into product requests. Use for "survey results", "NPS", "CSAT", "what customers say", "feedback", "testimonial", "case study", "feature requests". Not for one ticket (the support agent's work).
---

# Feedback and testimonials

A survey is worth what is done after it. Read it honestly, answer every person who took the time, and turn repeated
asks into something the product can act on.

## Reading the scores

- **NPS** (0 to 10, "how likely to recommend"): promoters 9 to 10, passives 7 to 8, detractors 0 to 6. NPS = % of
  promoters minus % of detractors, from -100 to +100.
- **CSAT** (usually 1 to 5 after an interaction): share of 4 and 5 among the answers.
- **Sample size first.** Under 30 answers, give counts, not a score ("12 promoters, 5 passives, 3 detractors"), and
  never compare two periods. One answer moves a 20-answer NPS by 5 points.
- **Response rate.** Under 20%, the result says more about who answered than about the customers.
- **Weight by account**: in a small company, one detractor at the largest account matters more than three at the
  smallest. List detractors with the revenue of their account.
- Never compare with another company's NPS: industries and methods differ too much.

## Steps

1. Count answers, response rate, the split, and the score only if 30 answers or more.
2. Read every comment; tag each with one theme (onboarding, a feature, support, price, reliability, praise).
3. **Close the loop**: a draft reply for every detractor within 2 working days (thank, restate their point, say what
   happens next, offer a call with the owner); a short thanks for passives asking what would make it a 9; a thanks
   for promoters. Drafts in `drafts/`, sent by the owner.
4. A detractor at a top account: open a thread to the lead the same day and check the health score.
5. **Testimonials**: list promoters at green accounts with a result the customer can name; draft the request (a
   two-line quote or a short case: situation, what changed, a figure). Public use only with the customer's written
   consent, obtained by the owner.
6. **Product requests**: a request heard from 3 accounts or more, or from one top account, becomes an entry: the
   problem in the customer's words, the accounts and their revenue, the workaround today. Never a solution.

## Template

```markdown
# Feedback YYYY-MM   (N asked, M answered, rate R%)

Split: P promoters / Q passives / D detractors   NPS: <score, or "under 30 answers">

## Themes
| Theme | Count | Accounts | Sample quote |

## Loop to close
| Customer | Score | Draft | Sent by owner |

## Testimonial candidates
- <customer>: result "...", draft in drafts/...

## Product requests
- Problem: "..." / accounts: ... / revenue: ... / workaround: ...
```

## Mistakes to avoid

- Reporting a score and not answering anyone.
- Asking for a testimonial the week of an incident.
- Writing "customers want feature X" when they described a problem.

## Where it goes

`feedback/YYYY-MM.md`; the thread answered with a short note: the split, the top theme, the detractors to call.
