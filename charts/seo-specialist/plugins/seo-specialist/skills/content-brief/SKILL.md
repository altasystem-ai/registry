---
name: content-brief
description: Writes the content brief of one page for search and AI answers - the query cluster and its intent, what the ranking pages cover and what they miss, the angle, the outline with headings, the questions to answer, the entities and facts to include, the proof of experience, the proposed title, description and URL, the internal links, and the structured data. Use for "content brief", "brief for a blog post", "brief this page for SEO", "what should this page cover", "outline for search", "we want to rank for". Not for writing the page itself (the role copy, or the writer the lead names) nor for choosing which queries to target (skill keyword-map).
---

# The content brief of a page

A brief is what a writer needs to produce a page that answers its query better than the pages already shown, and that
an answer engine can quote. It is written before the page, once per page.

## Inputs to ask for

- The cluster from the keyword map (skill `keyword-map`): main query, variants, intent, the page it belongs to.
- The first page of results for the main query, saved as text with its date, country and language: the titles, the
  page types, the result features (questions box, map, videos, an AI summary and the sources it cites).
- The two or three best ranking pages saved as text, to read their structure.
- The company's proof: its own figures, cases, photos, people who can speak with experience, the offer's facts.
- Who will write, the length allowed by the format, the deadline.

## Steps

1. **State the reader and the job.** One line: who types the query, in which situation, what they need to leave
   with. One line: the action wanted from them after reading.
2. **Read the result page.** Note the dominant page type and format (guide, list, comparison, tool, category, local
   pack). The brief follows the format the results show unless there is a reason not to, written down.
3. **Cover and gap.** List the subtopics the ranking pages share (the floor every page needs) and what none of them
   gives (a figure, a case, a method, a local fact, a clear answer). The gap is the page's reason to exist.
4. **Angle.** One sentence: why this page will be more useful than those shown, built on the company's own
   experience or data (first-hand experience, expertise, sources: the signals search engines publish in their
   quality guidelines).
5. **Outline.** H1, then H2 and H3 headings in reading order. Each H2 has a one-line purpose and, when it answers a
   question, the question itself as written by customers.
6. **Answer first.** Under the H1, a direct answer of 40 to 60 words to the main query; each question heading starts
   with a direct answer of one or two sentences, then the detail. These are the passages an answer engine can quote.
7. **Entities and facts.** The things, places, standards, products and figures the page must name, each with the
   source the writer must cite. No figure without a source.
8. **Metadata.** Title (main query near the start, the benefit, the brand at the end if room; about 50 to 60
   characters, a rule of thumb because display is measured in pixels), meta description (about 140 to 160
   characters, the promise and the action), a short URL in lowercase words joined by hyphens, the H1.
9. **Links.** 3 to 5 pages of the site that should link to this one, with the anchor text; 2 to 4 links from this
   page to deeper pages (skill `internal-linking`).
10. **Structured data.** The schema.org type that fits what the page shows (Article, Product, Service, LocalBusiness,
    FAQPage only for real questions and answers shown on the page), to be added by whoever edits the site.

## Template

```markdown
# Brief: <page>  (YYYY-MM-DD; result page read on YYYY-MM-DD, <country>, <language>)
- Cluster: <main query> + <variants>. Intent: <...>. Page type: <...>.
- Reader and job: <...>. Action wanted: <...>.
- Angle: <one sentence>, backed by <the company's proof>.
## What the results cover / what they miss
## Outline
- H1: <...>
  - Direct answer (40 to 60 words): <the points it must state>
- H2: <...>: <purpose> [question: "<customer words>"]
## Entities, facts and sources
## Metadata: title, description, URL
## Links in and out (with anchors)
## Structured data
## Length and format: <range, from the results>; deadline; writer
## Not in this page (belongs to <other page>)
```

## Quality checks

- The angle names something the ranking pages do not give.
- Every figure the writer must use has a source; every claim of experience names who has it.
- The outline answers the main query in the first screen.
- The brief says what the page must not cover, to avoid a second page on the same cluster.

## Mistakes to avoid

- A word count copied from rivals as a goal: length follows what the reader needs.
- A list of keywords to repeat: the brief gives subtopics and questions, never a density.
- FAQ blocks added to every page for the markup: questions belong where readers ask them.
- Writing the page in the brief: the writer is the role `copy` or the person the lead names.

## Where it goes

`briefs/<page>.md` in the workspace; once the lead keeps it, the knowledge document `content-brief`.
