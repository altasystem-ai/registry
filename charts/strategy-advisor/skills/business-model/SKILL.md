---
name: business-model
description: Maps how the company creates, delivers and captures value on the nine blocks of the business model canvas, checks the fit between the value proposition and the customer, then finds the weak points (riskiest assumptions, concentrations, weak links between blocks) and the cheapest test of each. Use for "business model", "canvas", "how do we make money", "is our model solid", "lean canvas", "new revenue stream", "diversify". Not for the financial model or unit economics figures (role finance) nor for market size or competitors (role research).
---

# The business model canvas and its weak points

## When to use

For a new offer or activity, before the yearly plan, when margins or growth stall, or when the owner considers
a new revenue stream, channel or customer group. One canvas per business model: a company with a shop and a
consulting arm has two.

## Inputs to ask for

- The blocks `offer`, `audience` and `positioning`.
- Revenue by customer group, product and channel; the main cost lines; the top five customers' share of revenue; the
  top suppliers and partners. From `finance` when the space has it.
- Segments and competitor documents from `research`, if any.

## Steps

1. **Fill the nine blocks**, right side first (the customer), then the left (the company), in this order: customer
   segments, value propositions, channels, customer relationships, revenue streams, key resources, key activities, key
   partnerships, cost structure. Each item is short and concrete, and tagged: `[fact, source]`, `[estimate]` or
   `[assumption]`.
2. **Check the value proposition fit** for each segment: the customer's jobs (what they try to get done), pains and
   gains, against the products, the pain relievers and the gain creators. A gain or pain the offer does not address,
   or a feature no pain asks for, is written down.
3. **Trace the links.** Each revenue stream must trace back to a segment and a value proposition; each key activity and
   resource must serve one. An activity that serves no proposition is a cost to question.
4. **Find the weak points** with the questions below. Rate each finding by impact (low, medium, high) and by
   evidence (known, believed, guessed).
5. **Rank the riskiest assumptions**: high impact and least evidence first. Keep three.
6. **Design the cheapest test** of each: what to look at or do, the threshold that says yes or no, the cost, the date.
   Existing data first, then customer conversations, then a small paid test.
7. **Name the options** the weak points suggest (raise a price, change a channel, add a recurring offer, drop a
   segment). The choice between them is a decision memo, not this file.

## Weak-point questions

| Area | Question | Red flag |
|---|---|---|
| Concentration | What share of revenue comes from the top customer, the top three, one channel, one supplier? | top customer above 25 %, one channel above 60 %, a single supplier with no alternative |
| Recurrence | Does revenue come back by itself, or must it be won again each month? | all revenue one-off with high acquisition effort |
| Margin | Which stream carries the margin? Is any stream sold below its full cost? | the growing stream is the least profitable |
| Switching | How easy is it for a customer to leave, and for the company to replace a partner? | customers leave easily, the company cannot |
| Scalability | Does the cost grow as fast as revenue (founder time, hours sold)? | every new customer takes the owner's time |
| Cash timing | Who pays when? Does the company pay suppliers before customers pay? | stock or work paid weeks before cash comes in |
| Copyability | Which block could a rival copy within a year? | the proposition rests only on price |
| Dependence | Does a platform, a regulation or one person hold a block? | a marketplace or an employee could take the block away |

## Template

```markdown
# Business model: <activity>  (YYYY-MM-DD)

**In two sentences.** <how the company makes money> The weakest point: <...>

## Canvas
| Key partners | Key activities | Value propositions | Customer relationships | Customer segments |
| Key resources | | | Channels | |
| Cost structure | | Revenue streams | | |
(each item tagged fact, estimate or assumption)

## Fit, per segment
| Segment | Main job | Pains addressed | Pains not addressed | Features nobody asked for |

## Weak points
| Weak point | Impact | Evidence | Why it matters |

## Riskiest assumptions and their tests
| Assumption | Test | Pass if | Cost | By |

## Options to consider (for a decision memo)
## Figures needed
- [figure needed: ... from finance]
```

## Quality checks

- No block is filled with a slogan ("quality", "innovation"): each item can be checked.
- Every percentage of concentration cites the export or document it came from.
- The three riskiest assumptions each have a test with a threshold and a date.

## Limits

- The canvas describes; it does not compute. Margins, unit economics and break-even come from `finance`.
- Write it in `model/YYYY-MM-DD-canvas.md`; its main finding goes into the next `strategy-kernel` or
  `quarterly-review` document.
