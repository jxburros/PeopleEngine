# People Engine: Project Governance

This document is the reference for any developer or AI agent working in this repository. Read it before making changes. If it conflicts with a direct instruction from the project owner, the owner's instruction wins; say that the conflict exists rather than silently picking one.

## 1. What this project is

People Engine is an experimental simulation framework exploring how individuals respond and adapt to changes in their routines and environment.

It started from a question about games like *Stardew Valley* and *Cities: Skylines*, where characters follow schedules: what if interrupting them had real consequences?

- If someone is repeatedly stopped on the way to work and arrives late, do they start leaving earlier?
- If their usual route is destroyed, do they find another way, or eventually a new job?

The primary interest is **adaptation rather than predetermined behavior**.

## 2. Current stage

| | |
|---|---|
| **First step** | Individuals with routines, and a way to interrupt those routines. |
| **First milestone** | A small environment where a person who is repeatedly affected by something noticeably changes their behavior because of it. Reference case: someone who keeps being made late starts leaving earlier. |
| **Source of interruptions** | The person running the simulation. The world does not need to generate its own interruptions yet. |
| **Scale** | A handful of individuals and locations. |

Work that does not serve the current step or milestone needs the owner's agreement first.

## 3. How this project develops

Development is exploratory. Each iteration informs what is investigated or built next.

- Systems are **not** designed in advance. Build what the current step needs.
- Prefer the simplest version that produces observable behavior, then look at it before extending it.
- When an iteration reveals something interesting or broken, record it (see section 8) so it can shape the next step.
- Adaptation should escalate believably: small adjustments inside a routine (leaving earlier, a different route) before large ones (abandoning a destination).

## 4. Parameters

These are the standing rules for how the code is organized.

### 4.1 The engine is its own thing

The engine (people, routines, time, interruptions, consequences) is separate from anything used to view or experiment with it.

- The engine must run with no display.
- The engine contains no drawing, input, or interface code.
- Tools for viewing and experimenting live outside the engine and may be replaced freely.

### 4.2 One doorway in and out

Everything outside the engine talks to it through a narrow interface:

- **Commands go in.** Examples: advance time, block a road, stop a person for ten minutes.
- **Events and state come out.** Examples: "arrived late," "changed departure time," plus a readable snapshot of the world.

Tools never read or change the engine's internals directly. If a tool needs something the doorway doesn't offer, extend the doorway.

### 4.3 Behavior must be explainable

The engine keeps a plain log of what happened and what each person did about it. When a person changes their behavior, the log should make it possible to see why. This is how believability is judged, so do not remove or bypass it.

### 4.4 Language

TypeScript for both the engine and the tools (provisional; the owner may revise this). The separation in 4.1 and 4.2 exists partly so the engine could move to another language later without rewriting the tools.

### 4.5 Individuals, not scripts

A routine is an intention, not a script. A person intends to be somewhere; whether and when they get there depends on circumstances. Do not hardcode specific outcomes for specific people or situations.

## 5. What to avoid

- **Building ahead.** Do not add systems from section 6 because they seem like a natural next step.
- **Designing the whole architecture up front.** No speculative abstractions, plugin systems, or generic frameworks for systems that do not exist yet.
- **Scripted outcomes.** No special-case code that makes a particular story happen. If the reference case works only because it was written in directly, it does not count.
- **Mixing engine and display.** See 4.1.
- **Optimizing for scale.** Performance for thousands of individuals is not a current concern.
- **Committing to an application.** Do not shape the engine around being a game, a product, or a library. That is intentionally undecided.
- **Requiring AI models for decisions.** Individuals' behavior comes from the engine's own rules. Language models are not part of the simulation loop.
- **Unexplained behavior.** Do not add randomness or rules whose effects cannot be traced in the log.
- **Broad rewrites.** Change what the task requires. Propose larger restructuring to the owner before doing it.

## 6. The future (directions, not commitments)

Areas the owner may want to explore over time:

- Individual differences in how people respond
- Subjective experience: the same event being good for one person and bad for another
- Changing preferences
- Learning and forgetting
- Interactions between individuals
- Interruptions that come from the world rather than from the user

None of these are planned, scheduled, or designed. Treat this list as context for where the project might go, never as a description of what exists or a task list. The eventual application (game, sandbox, development framework, or something else) is open.

## 7. Making changes

Before starting:

1. Confirm the work serves the current step or milestone (section 2).
2. Check it against the parameters (section 4) and the avoid list (section 5).
3. If it changes a parameter, the doorway, or the current stage, ask the owner first.

When finishing:

1. Confirm the engine still runs without any display.
2. Confirm the reference case, once it exists, still behaves as expected and for the right reason.
3. Update this document if the current stage or a parameter changed.
4. Leave a handoff note for anything incomplete or risky.

## 8. Recording what was learned

Keep a short running record in `NOTES.md`:

- What was tried
- What the individuals did
- What was surprising, unconvincing, or broken
- What it suggests exploring next

This record, more than any plan, decides the next iteration.

## 9. Changing this document

The project owner decides changes to this document. Agents and contributors may propose edits but should not change sections 2, 4, 5, or 6 without the owner's agreement. Update section 2 whenever the current step or milestone moves.
