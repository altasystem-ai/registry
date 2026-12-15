---
name: readme
description: Writes the README of a project or a product package, what it is in one sentence, why it exists, how to install it, the smallest example that works, and where to go next. Use for "write the README", "our README is outdated", "front page of the repository", "package description". Not for the full tutorial (skill tutorial) nor for a reference of every option (skill reference-page).
---

# The README of a project

## When to use

A project gets its first public or internal page, or its README no longer matches the product. The README is the
front door: a visitor decides in 30 seconds whether this is for them.

## Inputs to ask for

The project (read it with `project_read` when it is in the space), what it does, for whom, the install method and
requirements, one real usage example, the license, how to get help and how to contribute.

## The order, and the test for each part

| Part | Test |
|---|---|
| Name and one sentence | A stranger can say what it is and for whom |
| Why | 2 to 4 lines: the problem it solves, what makes it different |
| Status | Version, stability (experimental, beta, stable), supported platforms |
| Install | Copy and paste works on a clean machine; requirements with versions |
| Smallest example | Under 15 lines, runs as is, shows the output |
| Next | Links to the tutorial, the how-to guides, the reference |
| Help and contributing | Where to ask, how to report a bug, the contributing file |
| License | One line |

## Rules

- The first screen (about 25 lines) holds the name, the sentence, the install and the example.
- No marketing words: "fast" only with a number, "easy" never.
- Badges: at most four (build, version, license, coverage), or none.
- A table of contents only above 150 lines; above 300, move content to the docs and link it.
- Every command in a code block, the expected output under it.

## Template

~~~markdown
# <name>

<What it is, for whom, in one sentence.>

<Why: 2 to 4 lines.>

## Install
```sh
<command>
```
Requires <runtime> <version> or later.

## Example
```<language>
<smallest working example>
```
Output:
```
<output>
```

## Documentation
- Get started: <link>   - How-to guides: <link>   - Reference: <link>

## Help and contributing
## License
~~~

## Mistakes to avoid

- Opening with the project's history or its architecture.
- An example that needs a configuration file nobody was given.
- Install steps for three package managers in a row: one, then "Other methods" lower down.

## Where it goes

`readme/<project>.md`, with untested commands flagged. The project's team commits it: write a short note for the CTO
or the lead naming the file and what changed.
