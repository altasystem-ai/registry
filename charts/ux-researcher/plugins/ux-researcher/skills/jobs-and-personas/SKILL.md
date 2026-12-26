---
name: jobs-and-personas
description: Builds jobs to be done (job statements, the switch story, the forces of progress push, pull, anxiety and habit, the outcomes people judge by) and personas grounded only in evidence (behavioural variables, counts per trait, a source for every line, hypotheses labelled), and checks existing personas against the evidence. Use for "jobs to be done", "JTBD", "personas", "who are our users", "why do people switch", "check our personas". Not for market segments and their size (the market researcher) nor for the problem briefs of the product (the product manager).
---

# Jobs to be done and personas from evidence

A persona is useful when it changes what the team builds, says or tests. It is harmful when it carries invented
details that the team then designs for. Every line here points to evidence.

## Inputs to ask for

- The syntheses and observations of past studies (`studies/*/synthesis.md`, `observations.md`), with their counts.
- Support and sales extracts the lead placed in `inbox/`.
- The decision the personas must help with, and any existing personas to check.

## Part 1. Jobs to be done

1. **Job statements.** From the stories, write each job as "When <situation>, I want to <motivation>, so I can
   <outcome>." The situation is concrete; the motivation has no product in it; the outcome is what the person
   gains.
2. **The switch story.** For people who started using the product or left it: first thought, passive looking, active
   looking, deciding, first use, then ongoing use. Note the event that moved them at each step.
3. **The forces.** Push of the current situation, pull of the new way, anxiety about the new way, habit of the
   present. A switch happens when push and pull outweigh anxiety and habit. Each force carries its evidence.
4. **Outcomes.** How the person judges the job done well: faster, fewer errors, less worry, looking good to someone.
   Phrase them as measurable when the stories allow.
5. **Competing solutions.** What else does the job today: a spreadsheet, a person, doing nothing.

## Part 2. Personas

1. **Behavioural variables.** From the observations, list the dimensions where participants differ in ways that
   matter to the job: frequency, skill, who they answer to, the tools around them, their main constraint.
2. **Place participants** on each variable. People who cluster on several variables form a persona candidate.
3. **Keep a persona** only when it needs a different design, message or test than the others. Merge otherwise.
4. **Write it** with the template, every trait with its count and source, and the hypotheses labelled.
5. **Check existing personas.** For each trait: supported (count, source), contradicted, or not supported. Propose
   to remove what nothing supports.

## Templates

```markdown
# Job: <short name>  (YYYY-MM-DD, from n studies)
"When <situation>, I want to <motivation>, so I can <outcome>."  Seen in <k> of <n> participants [study, ids]
- Push: <...> [ids]   Pull: <...> [ids]   Anxiety: <...> [ids]   Habit: <...> [ids]
- Outcomes judged by: <...>
- Done today with: <...>
```

```markdown
# Persona: <name from the behaviour, e.g. "The month-end catcher-upper">  (YYYY-MM-DD)
- Based on: <k> participants in <studies>; confidence <high | medium | low>
- Main job: <job> | Context: <role, setting as observed> [ids]
- Behaviours: <...> (k of n) [ids]
- Pains and their cost: <...> [ids]
- Goals and outcomes: <...> [ids]
- Says: "<quote>" (P4, study)
- Design implications: <what to build, say or test differently for them>
- Hypotheses not yet supported: <...>
```

## Rules

- No age, income, family, hobby, photo or first name that the evidence does not hold. A name comes from the
  behaviour.
- A persona from fewer than 3 participants is a hypothesis and says so in its title.
- Personas describe users, not buyers' firmographics or market size: those go to the market researcher.
- Write `personas.md` and the knowledge document `jobs-and-personas`; revisit when a new study contradicts a trait.

## Mistakes to avoid

- Personas written before any research and kept because they are familiar.
- Demographic segments mistaken for behaviour.
- Job statements that contain the product ("I want to use the dashboard").
