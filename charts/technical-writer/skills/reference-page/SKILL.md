---
name: reference-page
description: Writes reference pages that are complete, consistent and of one generated shape, for an API endpoint (purpose, request, parameters table, responses, errors, example), a command (synopsis, options, exit codes, examples) or a setting (type, default, allowed values, effect). Use for "document this endpoint", "API reference", "document the CLI", "list the settings", "from this OpenAPI description", "error codes page". Not for a task walkthrough (skill how-to-guide) nor for the why of a design (explanation, skill docs-plan).
---

# Reference pages

## When to use

A reader needs a fact: a field name, a type, a default, a status code. Reference is looked up, never read through:
every entry has the same shape, in the same order, so the eye finds the same thing in the same place.

## Inputs to ask for

The machine-readable description when it exists (an OpenAPI or similar file, the command's help output, the settings
schema), the version, the authentication method, the real error list, one real request and response with personal
data replaced. When only prose notes exist, build the table and mark each unknown cell `[to confirm]`.

## Rules

- **Complete or flagged.** Every endpoint, option or setting of the source appears; a missing one is listed in a
  "Not yet documented" section, never silently left out.
- **Same order everywhere.** Parameters sorted as in the source, required first.
- **Every parameter row**: name, in (path, query, header, body), type, required, default, allowed values or range,
  description starting with a noun or a verb in the present tense.
- **Every error**: status or code, the exact message, the cause, what to do.
- **One minimal example** that works with placeholder values, then the full response.
- **No steps, no opinions.** "Use this when" fits in one line; the rest goes to a how-to or an explanation.
- **Generated shape.** When the source is machine-readable, say so in the header and recommend that the project's
  team generates the page from it; your page is then the template and the descriptions.

## Template for an endpoint

~~~markdown
## <Verb> <path>

<One sentence: what it does.>   Since: <version>   Auth: <method>

### Request
```http
<METHOD> <path>
```

### Parameters
| Name | In | Type | Required | Default | Description |
|---|---|---|---|---|---|

### Responses
| Status | Meaning | Body |
|---|---|---|

### Errors
| Code | Message | Cause | Fix |
|---|---|---|---|

### Example
```http
<request with placeholder values>
```
```json
<response>
```
~~~

## Template for a command or a setting

- **Command**: synopsis line, description, options table (flag, short form, value, default, description), exit codes,
  environment variables, 2 or 3 examples from the simplest.
- **Setting**: name, type, default, allowed values, scope (account, workspace, user), effect, since which version,
  related settings.

## Checklist before handing over

- [ ] Every item of the source covered, or listed as not documented.
- [ ] Names, types and defaults copied from the source, not retyped from memory.
- [ ] Same headings and column order on every entry.
- [ ] Deprecated items marked with the version and the replacement.
- [ ] Examples use placeholders, never a real account or anything that grants access.

## Where it goes

`pages/<product>/reference/<slug>.md`, with the header (kind, version, sources, date, unconfirmed cells).
