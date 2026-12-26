---
name: interface-copy
description: Writes the words of an interface (labels, buttons, headings, help texts, error messages, empty states, confirmations, notifications) in the space's voice, for every state of a screen and in every language asked. Use for "microcopy", "UX writing", "what should the button say", "error message", "empty state", "rewrite these labels", "translate the interface". Not for marketing pages or articles, nor for the legal text itself.
---

# Interface texts

Interface words are part of the design: a button label is an action, an error is a way out. Read the `voice` block
first: it sets the tone, the person (formal or not) and the words to avoid.

## Inputs

The screen or component specification, its states, the current texts if any, the languages wanted, the space's
`voice` block, and the words the people use (from tests, support tickets, the `audience` block).

## Steps

1. List every text slot of the screen and of each state (default, empty, loading, error, success, disabled).
2. For each slot, write the job of the text in five words ("tell what failed, offer retry").
3. Write the text, shortest first; then check it against the rules below.
4. Keep a glossary: one word per concept across the product ("delete" or "remove", not both).
5. Write every language asked with the same structure; adapt, do not translate word for word. Allow 30 percent more
   length for French or German than English.
6. Read the whole flow aloud in order: it must sound like one voice.

## Patterns

- **Button**: a verb plus an object, saying what happens: "Save invoice", "Send 3 reminders". Not "OK", not
  "Submit", not "Yes" on a dialog.
- **Error**: what happened, why if useful, what to do now. No blame, no code alone, no "Oops".
  "Card declined by the bank. Try another card or contact the bank." not "Error 402".
- **Empty state**: what this place is for, why it is empty, the one action that fills it.
  First use: "No invoices yet. Invoices sent appear here. [Create an invoice]". No results: say the filter and offer
  to clear it.
- **Confirmation of a destructive action**: name the object and the consequence; the button repeats the verb:
  "Delete 'Q3 report'? It cannot be recovered. [Cancel] [Delete report]".
- **Success**: short, says what happened and, if useful, what comes next: "Invoice sent to ACME. Due 12 Jan."
- **Labels**: nouns, sentence case, visible above the field. Help text says the format before the person fails it.
- **Loading over 3 seconds**: say what is happening ("Importing 1 200 contacts").

## Template

```markdown
# Texts: <screen or component>   Languages: en, fr   Voice: <from the voice block>
| Slot | State | Job | en | fr | Max length |
|---|---|---|---|---|---|
| button.primary | default | start creation | New invoice | Nouvelle facture | 20 |
| error.network | error | say + retry | Connection lost. Changes are kept. [Retry] | Connexion perdue. Les modifications sont gardées. [Réessayer] | 80 |

## Glossary
| Concept | en | fr | Never |
```

## Rules

- Sentence case everywhere unless the voice says otherwise. No full stop on buttons and labels.
- Front-load the key word: people scan the first two words.
- Plain words: reading level of a 12-year-old for consumer products.
- No dark patterns: no confirm-shaming ("No, I prefer paying more"), no double negatives, no hidden opt-out.
- Numbers, dates and currencies in the person's locale.

## Mistakes to avoid

- Writing texts after the screen is built, so that they must fit boxes too small.
- Humour in an error message.
- Different words for the same action on two screens.

## Where it goes

`copy/<screen-or-component>.md`. Answer the thread with the table. When the texts belong to a specified screen,
update the screen's knowledge document (kind `screen-spec`) with a new version that supersedes it.
