---
name: survey-design
description: Designs a user survey from the question it must answer (population, sample, questions that do not lead, balanced scales, the order and the length, an analysis plan written before sending), and analyses an export placed in the workspace (cleaning, counts and percentages with their margin of error, cross-tabs, coding of open answers, limits). Use for "survey", "questionnaire", "NPS", "satisfaction survey", "analyse the survey results", "what does the export say". Not for statistical models or tests of significance beyond a margin of error (the data analyst) nor for pricing surveys (the market researcher).
---

# Survey design and the analysis of an export

A survey counts how common something is among the people who answered. It does not explain why, and it says little
about the people who did not answer.

## Inputs to ask for

- The question the survey answers and the decision behind it; what interviews already found (themes to count).
- The population, how it is reached (in-product, customer list), how many people can be reached.
- For an analysis: the raw export (one row per answer) as a text or table file, and the questionnaire as sent.

## Design

1. **What to count.** Turn the themes found in interviews into things to count. A survey without earlier
   qualitative work measures the team's own guesses.
2. **Sample.** The margin of error at 95 percent for a proportion near half is about 10 points with 100 answers,
   7 points with 200, 5 points with 400. Below 30 answers, report counts only. To compare two groups, aim for 100
   answers per group. Write the expected response rate and how many must be invited.
3. **Questions.** Behaviour first ("In the last month, how often did you..."), then experience, then attitudes, then
   profile questions at the end. Each question: one idea, neutral words, a time frame, an answer for everyone
   ("none", "not applicable", "other, please say").
4. **Scales.** Balanced, labelled at every point, the same direction throughout (five points for agreement). Net
   Promoter Score only when the team already tracks it, with its follow-up question "What is the main reason for your
   score?".
5. **Length.** Under 5 minutes, about 10 to 15 questions. Two open questions at most.
6. **Analysis plan** before sending: which counts and cross-tabs answer the question, and what result would change
   the decision.
7. **Pilot** with three people who think aloud; fix what they misread.

## Analysis of an export

1. **Clean.** Remove tests, duplicates, empty answers and answers finished too fast (under a third of the median
   time); write how many and why.
2. **Describe the sample** against the population: who answered, who is missing. Name the non-response bias.
3. **Count.** Every closed question: counts, percentages when n is 30 or more, margin of error, n for each.
4. **Cross-tab** only what the analysis plan named. A difference smaller than the margins of the two groups is not
   reported as a difference; anything needing a test goes to the data analyst.
5. **Code open answers.** Read all of them, build codes from the answers, code each answer (one or more codes),
   count per code, keep two quotes per code. Note the codes that match interview themes.
6. **Write** with the template.

```markdown
# Survey: <topic>  (sent YYYY-MM-DD to YYYY-MM-DD)
**Answer.** <what the results say about the decision, in two sentences>
- Invited <N>, answered <n>, kept <k> after cleaning (<reasons>). Who is missing: <...>
## Results
| Question | Answer | Count | Percent | Margin |
## Open answers
| Code | Count | Example quotes |
## What this does not tell
## Next step
```

## Rules

- No leading or double question, no question that assumes a behaviour ("How much do you love...?").
- Never report a percentage without its n; never compare groups smaller than 30.
- Respondents stay anonymous in the files: no name, address or identifier from the export is copied.
- Write in `surveys/YYYY-MM-DD-<topic>/`, then update the insight cards and the synthesis when it confirms a theme.

## Mistakes to avoid

- Asking what people would do or pay. Ten agreement scales in a row. A satisfaction score read without its reasons.
- Presenting the people who answered as all the users.
