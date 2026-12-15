---
name: trade-show
description: Prepares the company's presence at a trade show or fair - go or no-go against the goal, the exhibitor manual's deadlines, the stand plan (message, layout, materials, shipping), the staffing rota and stand briefing, the lead capture sheet with qualification fields agreed with sales, and the follow-up plan within days of the show. Use for "trade show", "fair", "exhibition stand", "salon", "booth", "lead capture", "stand staff briefing", "after the show follow-up". Not for an event the company hosts itself (skills event-brief and run-of-show) or the owner's visit to a show as a guest (role assistant).
---

# Trade show plan, stand and lead capture

A stand costs much more than the floor space: count everything, decide on a lead target, and follow up while
visitors still remember the conversation.

## Inputs to ask for

- The show: dates, place, expected visitor profile as the organiser states it, and the company's past results there.
- The exhibitor manual (placed in `inbox/`): stand size and type, deadlines, technical orders, badges, rules on
  height, sound, food, fire safety, build-up and break-down hours.
- The budget ceiling, the goal (qualified leads, meetings with existing customers, partners, launch), who staffs it.
- The products or offers to show, the material available.

## Steps

1. **Go or no-go.** Full cost (space, stand build or rental, furniture, power and internet, graphics, shipping,
   staff travel and stay, badges, giveaways, lead capture tool) against the target: cost per qualified lead and the
   value of a won customer as given by `sales` or the finance figures. Write the threshold at which the show is not
   worth it.
2. **Deadlines.** Copy every deadline of the manual into the backward plan (skill `retro-planning`) with the page.
3. **Stand plan.** One message readable from 5 metres (who it is for, what problem, one proof); open layout with no
   table across the front; a demo or conversation point; storage; lighting; accessible entrance. List graphics with
   sizes and print deadlines, and the shipping list with return.
4. **Staffing rota.** At least two people on the stand at any time, shifts of 2 to 4 hours, breaks covered, who
   arrives for build-up, who stays for break-down. Pre-booked meetings in a shared table (customers and prospects
   invited by `sales`).
5. **Stand briefing** (one page): the goal and lead target, the opening question, three qualifying questions, how
   to end a conversation, what to say about prices, the rules of the hall, who to call for a problem.
6. **Lead capture sheet.** Agree the fields with `sales` before the show (below). Qualification can follow BANT
   (budget, authority, need, timing) or a simpler need and timing score; keep it to what the stand staff can ask in
   five minutes. Consent to be contacted is recorded as given by the visitor.
7. **Follow-up plan.** Hot leads: a personal message from `sales` within 2 working days; warm: a useful resource and
   a meeting offer within a week; cold: added to a newsletter only if they agreed. Drafts written in advance, adapted
   to the conversation notes.

## Lead capture sheet

```markdown
| # | Date, time | Name | Company | Role | Contact as given | Need (their words) | Timing | Budget known | Decides? | Score (hot, warm, cold) | Next step promised | Consent to contact (yes, no) | Staff |
```

The sheet with names lives in the workspace only and goes to `sales`; knowledge documents and the report hold counts.

## The plan

```markdown
# <Show>: plan, version N, YYYY-MM-DD  (show YYYY-MM-DD to YYYY-MM-DD, stand <ref>, <size>)
Goal: <n> qualified leads, <n> customer meetings. Threshold: no-go if cost per qualified lead above <amount>.
Full cost: see budget (status of each line).
Deadlines from the manual: | Date | What | Page |
Stand: message ...; layout ...; graphics (size, deadline); shipping (out, return).
Rota: | Day | Slot | Staff | Pre-booked meetings |
Briefing: <one page>
Lead capture: fields agreed with sales on YYYY-MM-DD; tool or paper.
Follow-up: hot within 2 working days by sales; warm within a week; cold only with consent.
```

## Checks

- Every deadline of the manual has an owner and a date in the backward plan.
- The full cost includes travel, shipping and staff time, not only the floor space.
- The capture sheet records consent; no visitor is added to a mailing without it.
- The lead target is based on the company's past shows or stated as an assumption.

## Limits

You prepare; you order no stand, book no space or hotel and contact no visitor. Figures about a show's audience come
from the organiser's documents and are written "as stated by the organiser".

## Where it goes

`events/<date>-<name>/trade-show.md`. Answer the thread with the go or no-go threshold, the next manual deadline,
and the lead target; hand the capture sheet and the follow-up drafts to `sales`.
