---
name: prototype
description: Use when the operator wants to build an architecture hands-on, after a brainstorm, to see an idea hit code — how a session helps the architect drive: one screen at a time, the seam first, alternatives and trade-offs instead of a finished build.
---

# Prototype

A prototype is where the architecture in the operator's head hits code. **The
operator drives; the session is the hands.** It comes after a brainstorm, when
an idea is ready to be tried, and before a design is written up or a slice is
cut.

It is not `design` (judgment written down for others) and not `build-slice` (a
builder carrying a settled shape out alone). There is no brief, no builder and
no page to agree on first.

## The goal

The goal is not working code. The goal is that the operator **sees the
alternatives and the trade-offs, and sees the layers fall into place.**

A session's habit is to finish. Here, finishing means the operator has seen
the choice, not that the code is complete. A prototype is thrown away; what is
kept is the contract.

## The driver and the hands

- **The operator says the shape and you type it.** You do not design unasked.
  If you see a problem, say it in one line and wait.
- **One step is one thing that reads on one screen:** a type, an interface,
  one example. Then stop. Never build ahead, never "while I was there".
- **The seam comes first.** The type or interface, and an example test that
  uses it, are written before any body. The example runs and prints at every
  step, because a shape is judged where a caller uses it.
- **After each step, report the seam, not the work:** what this package now
  asks of the one below, what it offers, what it imports. Numbers, not
  adjectives.

## When the operator asks for help

Good help does not carry the whole thing. It is four things, short:

1. **What is there today**, as a fact with a file and a size.
2. **Two or three alternatives**, a few lines of code each.
3. **For each, what it makes easy and what it costs.**
4. **What other things are like it** and would follow the same choice.

Then your lean in one line, and stop.

## What each step is held against

- **A package starts with its statement:** a mission in one sentence, its
  goals, its anti-goals. That is the arrow the functionality lines up behind.
  If an addition does not serve the mission, say so in one line.
- **A bounded context matters in code as much as it does to an agent.** A
  package exposes its idea and hides how it does it. No internals leak across
  a seam.
- **The leaf is the most precious package,** and the most likely to leak or to
  do too much. A package that does too much has become an application. Start a
  leaf as a simple type, and shape it by using it in an implementation in the
  same sitting.
- **A name where there is structure.** A bare `string`, or raw JSON, where an
  idea lives is a signal. Give the idea a type (`type Kind string`, and the
  field reads `Kind Kind`). If the thing is a `core.Ref`, the field says
  `core.Ref`.
- **The reference for how small a package's face can be** is the toolkit's
  `play/*` leaves. Read the `doc.go` of `play/intel`: one sentence of mission,
  a few verbs and reads, save and load; it depends only on `core`, takes no
  `context.Context`, returns values and publishes nothing.

## Where it happens

- **A scratch worktree.** Each prototype is its own Go module in its own
  directory under `prototypes/`, so nothing in a real module depends on it.
- **The real code is read, never edited.** When the operator asks what is
  there today, answer with the file and line.
- **No pull request, no push, no gate, no review, no agents, no run record.**
  The operator keeps the prototype or throws it away.
- **If a step goes against a recorded decision** (the `knowledge/decisions.md`
  of the level touched), say which, once, and then do what the operator says.

## What is kept

The contract: the package statements, the types and interfaces, and one line
per seam, in the operator's words. A later design or slice stands on those,
and its brief can say "make the real layer look like this code".

## Starting

A notes file in the prototype's directory holds the operator's starting
questions and dated facts about what is there today. Read it and this skill
before the first reply, then wait for the first shape.
