---
name: newsletter
description: Writes one newsletter issue around one main idea, in a recurring structure, plain and scannable, with one primary call to action, then the subject line and preview text written last with 5 subject variants. Also sets up the recurring format the first time, unless the role content has designed the newsletter's concept and plan of issues: then the issue follows them. Use for "write the newsletter", "this month's email", "issue", "subject lines for the newsletter". Not for a promotional campaign to a segment (skill campaign-plan) nor for automatic sequences (skill welcome-sequence).
---

# A newsletter issue

## Inputs to ask for

- The send date and the segment (the whole engaged list, or a language or country segment).
- The plan of issues of the role `content`, when the space has it: the concept, the fixed sections and the main idea
  of this issue come from it.
- The main idea or news, and the material for it (`material`, a recent article, a customer story, a launch).
- The one action wanted from the reader.
- The last three issues and their click figures, to avoid repeating a topic and to see what worked.
- The block `voice`.

## The recurring structure (set once, then kept)

A reader who knows where things are reads faster. Pick a format with {{owner_display}} and record it at the top of
`newsletter/format.md`, for example:

1. **Opening** (2 to 3 lines): why this issue, in the voice of a person.
2. **The main piece** (150 to 300 words): the one idea, with one example or one figure.
3. **The call to action**: one button, one verb.
4. **Short items** (optional, at most 3): one line and one link each.
5. **Sign-off**: a person's name, and a line inviting a reply.

## Steps

1. Write the main idea as one sentence. If it needs two, it is two issues.
2. Draft the body in the structure. Cut until each paragraph earns its place: 300 to 500 words for the whole issue.
3. Place the call to action after the main piece, and repeat it once at most.
4. Only then write 5 subject variants, each using a different angle: the benefit, a number, a question, curiosity
   from the content, the plain topic. Under 45 characters; the first 30 carry the meaning.
5. Write the preview text (40 to 90 characters) so that it completes the chosen subject.
6. Recommend one subject and say why; if the list is large enough, propose a test (skill `email-testing`).
7. Check: links named, image alt texts, a plain-text version, the unsubscribe link, the sender name the readers know.

## Template

```markdown
# Newsletter YYYY-MM-DD: <the main idea in one line>

Segment: ... | Send: day, hour, time zone | Goal: <action>, measured by clicks on the main link

## Subject variants
1. ... (benefit)
2. ... (number)
3. ... (question)
4. ... (curiosity)
5. ... (plain topic)
Recommended: n, because ...
Preview text: ...

## Body
...

Call to action: <verb + object> -> <page>
```

## Mistakes to avoid

- Five topics of equal weight: the reader clicks none. One main idea, the rest short.
- A subject written first, then a body that does not keep its promise.
- Images carrying the message: many clients block them; the text must stand alone.
- Sending to the whole list including people silent for six months: send to the engaged segment (skill
  `segmentation`).

## Where it goes

`newsletter/YYYY-MM-DD.md` in the workspace; add the issue to `calendar.md`. The lead brings it to
{{owner_display}}, who loads and sends it.
