---
name: ai-search-visibility
description: Improves the company's visibility in the answers of AI assistants and answer engines (GEO, AEO) from answers saved as text - the list of questions to track, the reading of who is cited and what is said, entity clarity (one name, one description, the same facts everywhere), citable passages (direct answers, dated facts with sources), structured data for the organisation and its offer, crawler access as a decision for the owner, and a plan ranked by effect. Use for "AI search", "GEO", "AEO", "generative engine optimisation", "are we in AI answers", "AI overviews", "why does the assistant not mention us", "structured data", "schema markup", "entity", "knowledge panel". Not for counting answers through the assistants' services (needs live access the agent does not have) nor for classic rankings (skills keyword-map and page-audit).
---

# Visibility in AI answers: entities, passages, structured data

Answer engines build their answers from pages they can reach and understand, and from what the web says about a
company. Their exact methods are not published and change often, so the method keeps to what holds in any case: be
reachable, be unambiguous, say clear things that can be quoted, and be mentioned by others. Good classic SEO is the
base: most answer engines draw on search indexes.

## Inputs to ask for

- The questions customers ask before buying (sales and support notes, site search, the keyword map's informational
  and commercial clusters).
- Answers of AI assistants to those questions, saved as text, each with the assistant's name, the date, the
  language, the country, and the sources it cited. The lead or the owner collects them by hand; you do not query any
  assistant.
- The about page, the home page, the money pages, the contact page as HTML.
- The list of profiles and listings where the company appears (business profile, directories, social accounts,
  industry registers, an encyclopedia entry if one exists).
- The robots file as text.

## Steps

1. **The question set.** 20 to 50 questions in the customers' words, grouped by stage (discover the problem, compare
   options, choose a provider, use the product) and by intent, with 5 to 10 marked as priority. The set stays fixed
   from month to month so readings compare.
2. **Read the answers.** For each saved answer: is the company named (yes, no), is it cited as a source (with which
   page), what is said about it and is it true, which rivals and which third-party sites are named or cited. Count:
   share of answers that name the company, share that cite its pages, errors found. Answers vary from one run to the
   next: a reading of one run is an indication, not a measurement.
3. **Entity clarity.** One name written the same everywhere; one short description (what, for whom, where) reused on
   the about page, the business profile and the main profiles; the same address, phone, founding facts, founders,
   products. An about page that states these facts plainly. Organization structured data with `sameAs` links to the
   official profiles, and a logo.
4. **Citable passages.** On each priority page: a direct answer of 40 to 60 words under the heading that asks the
   question; facts stated as sentences that stand alone (who, what, how much, when) with their source and date;
   comparison tables with clear headers; definitions of the trade's terms; author and update date shown. Long text
   with the answer buried in the middle is rarely quoted.
5. **Structured data.** Propose JSON-LD that matches what the page shows: Organization or LocalBusiness on the home
   or about page, Product or Service with offers on their pages, Article with author and dates on articles,
   BreadcrumbList; FAQPage only where questions and answers are visible. Write it as code for whoever edits the site,
   to be checked with the engine's testing tool before going live.
6. **Mentions by others.** List the third-party sites the answers cite for the company's questions (comparisons,
   directories, forums, reviews, media). Where the company is absent or described wrongly, propose an action for the
   owner: correct a listing, provide facts to a journalist, answer in a community under the company's own name. Never
   planted posts or fake accounts.
7. **Crawler access.** Read the robots file: which AI crawlers are allowed or blocked. Set out the trade-off for the
   owner (being read and cited by answer engines against content reuse for training) and the options the crawlers'
   owners document (some separate search crawlers from training crawlers). The owner decides.
8. **Plan and measure.** Rank actions by effect on the priority questions and effort. Re-read the same questions with
   the same assistants each month and compare counts, with the dates.

## Template

```markdown
# Visibility in AI answers  (YYYY-MM-DD; answers saved YYYY-MM-DD to YYYY-MM-DD)
**State.** Named in N of M answers; cited (own page) in N; errors found N. Assistants read: <names>.
## Priority questions: question | assistants | named? | cited page | rivals named | sources cited | error
## Entity facts: the reference version, and where they differ
## Passages to add or rewrite: page | question | direct answer to write (points) | source of each fact
## Structured data proposed (JSON-LD per page)
## Third-party sources to work on
## Crawler access: what the robots file says, the options, the decision asked of the owner
## This month: three actions, who does them, how the next reading checks them
```

## Mistakes to avoid

- Promising a place in an AI answer: nobody controls it.
- Treating `llms.txt` or any other new file as a proven lever: propose it, if at all, as a low-cost test, and say
  that the main engines have not said they use it.
- Markup for content the page does not show, or reviews marked up from the company itself.
- Measuring once and concluding: answers move from run to run and month to month.

## Where it goes

`ai/questions.md` and `ai/plan-YYYY-MM-DD.md` in the workspace, then the knowledge document `ai-search-plan`.
