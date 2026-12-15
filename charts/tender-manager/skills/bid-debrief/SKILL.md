---
name: bid-debrief
description: Debriefs a tender after the award, won or lost: reads the award or rejection letter, prepares the request for the scores and reasons the rules allow, compares the company's scores with the winner's criterion by criterion, holds an internal review, and turns findings into lessons with an owner and a date, kept in a lessons log with the win rate. Use for "we lost the tender", "we won the tender", "debrief", "lessons learned", "why did we lose", "rejection letter", "retour d'expérience", "win rate", task debrief. Not for the sales win / loss review of a private deal outside a formal tender (role sales).
---

# Debrief after the award and lessons

Each result, won or lost, says something about what the buyers score. The debrief turns the scores and reasons into
changes in the next offers, and in the go / no-go grid.

## Inputs to ask for

- The award or rejection letter, with the scores and reasons given, the winner, and its price when published.
- The offer as submitted, the compliance matrix, the qualification note.
- The notes of the team and of `sales`.
- The rules on debriefs and on remedies in the tender file and the setup. In public procurement a rejected bidder can
  often ask for the reasons and the scores, and the contract may not be signed during a standstill period; the time
  limits depend on the country and are written "to confirm" with `legal`.

## Steps

1. **Record** the result in `pipeline.md` the day the letter comes, and note any date the letter sets.
2. **Request** (when lost and allowed): draft a short, neutral request for the detailed scores, the reasons and the
   characteristics of the winning offer. The lead brings it to {{owner_display}}, who sends it.
3. **Compare** criterion by criterion: the company's score, the winner's score, the maximum, and the gap weighted by
   the criterion. The biggest weighted gaps explain the result; say which ones.
4. **Read the reasons** against the offer: for each weakness the buyer named, find the passage and decide whether
   it was a gap in the offer (fixable in writing), in the company (capacity, reference, price), or in the choice to
   bid (should have been no-go).
5. **Internal review** (30 minutes, with the lead): what worked, what did not, what to change. Questions: was the
   go / no-go right? Was the time enough? Did the plan follow the criteria? Were the questions to the buyer useful?
6. **Lessons**: each one actionable, with an owner and a date: a library block to rewrite, a reference to collect,
   a weight to change in the grid, a certificate to obtain, a kind of tender to stop answering.
7. **Remedy** (rare): if the letter shows a possible breach of the rules (a criterion not announced, an error in the
   scores), say so to the lead and hand it to `legal` at once, because the time limits are short. Never advise on
   the remedy itself.
8. **Update**: `lessons.md`, the library blocks with their scores, the win rate.

## Template

```markdown
# Debrief: <buyer>, ref <ref>. Result: won | lost | no award. Letter of YYYY-MM-DD.
Our rank: N of N. Winner: <name if published>. Our price vs winner: <if published>.

## Scores
| Criterion | Weight | Our score | Winner's score | Max | Weighted gap |

## Reasons given, and what we find in our offer
| Reason | Passage of our offer | Kind: offer, company, choice to bid |

## Lessons
| # | Lesson | Action | Owner (role) | Due |

## Dates
- Request for reasons: sent YYYY-MM-DD (by {{owner_display}}) | standstill or remedy limits: to confirm with legal
```

## The lessons log and the win rate

`lessons.md` keeps one line per tender: date, buyer type, kind, value range, go score, result, rank, main reason.
Each quarter, compute the win rate by number and by value, by kind of tender and by go score band, and say whether
the go / no-go threshold should move. Small numbers are said as small numbers ("3 won of 7"), never as a percentage
alone.

## Rules

- No blame of a person in the debrief: lessons name actions and roles.
- Debrief the wins too: knowing why the company won is as useful as knowing why it lost.
- The winner's offer is used only as the buyer published it; nothing obtained unfairly.

## Mistakes to avoid

- "Lost on price" as the only reason, without reading the technical scores.
- Lessons with no owner, never applied to the next offer.
- Missing the date to ask for the reasons.

## Where it goes

`tenders/<ref>/debrief.md`, `lessons.md`, then the `bid-lessons` document with `knowledge_write`: the result, the
weighted gaps and the lessons, never the buyer's confidential documents or the price files.
