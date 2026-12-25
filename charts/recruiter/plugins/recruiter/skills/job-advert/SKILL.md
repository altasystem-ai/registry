---
name: job-advert
description: Writes the job advert from an accepted scorecard (what the person will do and learn, the salary range, the process and its length), in inclusive wording without inflated requirements. Use for "write the job post", "job ad", "job description to publish", "rewrite our advert". Not for the scorecard itself (role-scorecard) nor for direct messages to people (sourcing-plan).
---

# Job advert

## Inputs

- The accepted scorecard (`roles/<role>/scorecard.md`). No scorecard, no advert: run `role-scorecard` first.
- The salary range and the benefits, from the owner. Where the country requires a published range, it is not optional.
- The blocks `offer`, `positioning`, `voice` of the space, and the boards where it will be published.

## Steps

1. Open with the **mission** and why it matters now, in two or three sentences a stranger understands.
2. **What the person will do**: 4 to 6 lines taken from the outcomes, concrete verbs, no jargon of the company.
3. **What the person will learn** and who they will work with: the reason a good person would move.
4. **What is needed**: the must-haves only, at most 4 to 5 lines. Then, separately, "a plus" for nice-to-haves, and
   one line that invites people who meet most of it to apply.
5. **Salary range**, contract, place and remote policy, hours, start date. A range of at most about 20 % between low
   and high, in the local currency, gross, per year or month as local custom.
6. **The process**: each stage, its length, the total time asked, the expected decision date, and a promise that
   every applicant gets an answer. Say how to ask for an adjustment (accessibility, schedule).
7. **Data notice**: one line on what is kept, for how long (the delay of `hiring-frame`), and how to ask for deletion.
8. Run the checks below, then hand the draft to the lead. A person publishes it.

## Template (`roles/<role>/advert.md`)

```markdown
# <Role title> (<contract>, <place or remote>)

<Mission, two or three sentences.>

## What you will do
- ...
## What you will learn
- ...
## What we look for
- ... (must-haves only)
A plus: ...
## Salary and conditions
<range, currency, period>, <contract>, <place>, <start>
## How we hire
1. <stage> (<length>) ... Total: about <N> hours over <N> weeks. Every applicant gets an answer by <date>.
Adjustments: ...
## Your data
Kept <delay> after the process ends, then deleted. Ask for deletion at any time.
```

## Checks before handing over

- Length: 300 to 600 words. Long lists of requirements discourage good applicants, more often the ones less sure
  of themselves; keep the must-haves short.
- Wording: no gender-coded words ("rockstar", "ninja", "aggressive", "dominant"), no age-coded words ("young team",
  "digital native", "recent graduate" unless the role is an entry programme the law allows), gender-neutral title
  or both forms where the language is gendered (in French: "développeur ou développeuse", or the "H/F" custom).
- No inflated requirement: no years of experience as a gate, no degree unless required by law, no "fluent" language
  unless the work needs it.
- Every must-have of the advert is in the scorecard, and the reverse.
- Readability: sentences under 25 words, no internal acronyms.

## Where it goes

The file above, and once published, `knowledge_write` kind `job-advert` with the date and the boards. Note the
publication date in `pipeline.md`: time to hire is counted from it.
