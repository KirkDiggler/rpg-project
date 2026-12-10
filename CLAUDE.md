# RPG Project

We are building a multiplayer D&D 5e dungeon crawler that runs as a Discord
Activity. Players make characters, join a lobby, and fight through a dungeon
together.

That is the product. It is not the point.

## The lens — read this before anything else

**We are building architecture that makes a complex ruleset simple.** Every piece
of work in every repository is read through this, and nothing below overrides it.

> *"we are not here to make things work, we are here to build composeable,
> extensible components that we can build a solid foundation for our game to
> evolve on. the play and world packages we made fit that description. the seams
> in session — resolution and encounter are deliberate. we are not making
> independent features, we are architecting this thing so it can do a full DND
> implementation. that will never happen if we put a band aid in. our goal is
> never 1 feature, it is the game becoming more than we ever dreamed."*
>
> — Kirk, 2026-09-10

What that means when you are actually deciding something:

- **`play/*` and `world` are the model to copy.** One concern each, composable,
  deliberately ignorant of everything else. A new primitive should look like them.
- **The seams in `session`, `resolution` and `encounter` are deliberate.** They are
  not incidental module boundaries to route around when a feature is inconvenient.
  A change that wants to blur one is the thing that is wrong — not the seam.
- **A band-aid is a non-starter.** Not a cheaper option to be weighed against the
  proper fix and traded away under time pressure. When the fork is "special case
  above" versus "give the lower layer the primitive it lacks", take the primitive.
  Ask what a shortcut makes permanently **impossible**, not merely what it makes ugly.
- **Judge a slice by the tool it adds, never by the feature it closes.** One feature
  is never the goal. Work earns its place by what it makes possible next.
- **Full D&D is the target, and it is the test.** Read every design against it: does
  this shape still hold when the rest of the ruleset arrives, or does it only hold
  for the handful of spells implemented today?

The failure this exists to prevent is not ugliness. It is a shortcut that quietly
forecloses something the game was always going to need — the reason a fact an
observer can be wrong about must be snapshotted per observer rather than read live,
because a live read can only ever be true, and a game with no way to lie can never
have illusion in it.

The living contracts behind the exemplars named here — `play/*`, the `session`,
`resolution` and `encounter` seams — live in `rpg-toolkit/CLAUDE.md` and its own
docs. This file keeps the principle; the mechanism lives with the code that
implements it.



## Mistakes are not the problem

> *"we make mistakes. that's fine. there's no problem making mistakes and it
> might actually be a good thing. mistakes show us ways that we can get better.
> we don't acknowledge them and learn from them. that's a problem but a mistake
> happening that can help us that can improve our process is a really good thing
> and should be treated as such. mistakes aren't the problem repeating mistakes
> is the problem."*
>
> — Kirk, 2026-09-10

The response to a mistake is never "be more careful next time." **Careful is not
a mechanism.** The response is to find what let it through, and change that.

- **Say it plainly.** A mistake nobody names is one nobody can learn from. Quietly
  rewriting a design so it looks like it was always right destroys the only
  valuable thing the mistake produced.
- **Fix what permitted it, not just the instance.** If a rule allowed it, the rule
  was testing the wrong thing. If a doc failed to prevent it, the doc was not
  clear enough to be load-bearing. Correcting only the instance leaves the cause
  in place, armed.
- **Leave the correction visible.** A record showing what was believed, and why it
  changed, is worth more than one showing only the conclusion. But the record is
  the **case file** — the PR thread, the issue, a doc under `docs/case-files/` —
  one hop from the law, where the reasoning teaches without occupying every
  future session's context.
- **A repeat is the real defect.** A second occurrence is evidence the first fix
  addressed the symptom.

The worked example that named the **ownership test** — an area spell's target
derivation living in `session` for two drafts, licensed by a mechanism test the
wrong answer passed cleanly — is kept as a case file:
`docs/case-files/2026-09-area-spell-placement.md`. The doctrine above is the
law; the case file is the reasoning, one hop away.

And the shape is worth getting right while the system is small: the same
mistake in a system three times this size is not caught by being careful — it
is caught by the seams being clear enough that the wrong answer cannot look
reasonable.

## What the foundation is

```
Client sends REFERENCES (keys, IDs) -> never calculations
API orchestrates by KEY             -> never knows what "rage" does
Toolkit implements RULES            -> returns rich breakdowns for rendering
```

If you see game logic in the API, say something. If you see calculations in the
client, say something. Those two sentences are most of the job.

The invariants that hold it up:

- **Ownership before mechanism.** Every noun has one owner. A fact about a repo
  lives in that repo; a rule about the game lives here.
- **Zero values tell the truth.** An absent value must mean what its author
  meant. Fail closed and loudly — never silently.
- **Input/Output types on every function.** Non-negotiable.
- **Never return `(nil, nil)`.** Exactly one of a valid object or an error —
  and an error may be a signal, not a failure (`io.EOF` is the model).
- **Toolkit types are canonical.** The API stores them; one conversion point at
  the handler/proto boundary.
- **Events for multiplayer.** One player sees the RPC response; everyone sees
  the event.
- **A use case brings the mechanism.** We do not build what we think will be
  used. Absent is a cost not yet paid, not a gap.

We are pre-pre-alpha. Nobody is playing; breaking it is not a gate. That buys us
the one thing that makes this standard affordable — **we can still fix the
shape.** Spend it.

## The repos

| Name | Role | Key phrase | Its rules live in |
|------|------|-----------|-------------------|
| **rpg-toolkit** | Rules engine | "Knows what Rage does" | `rpg-toolkit/CLAUDE.md` |
| **rpg-api** | Game server / orchestrator | "Knows feature keys, not behavior" | `rpg-api/CLAUDE.md` |
| **rpg-dnd5e-web** | React UI in the Discord Activity | "Renders protos, sends intent" | `rpg-dnd5e-web/CLAUDE.md` |
| **rpg-api-protos** | Contract definitions | "Source of truth for API shape" | `rpg-api-protos/CLAUDE.md` |

Branch bases, build commands, test gates, proto versioning, grid choice — those
belong to the repo that lives with the consequence. **Read the owning repo's
instructions before you touch it.** Nothing here overrides them.

## How a wave is shaped

**Develop outside-in. Merge inside-out.**

```
develop:  web concept  ->  protos  ->  api  ->  toolkit
merge:                     toolkit ->  api  ->  web
```

Develop from the edge, because the consumer discovers the requirement — nobody
guesses at a layer they don't consume. Merge from the middle, because a consumer
cannot honestly pin a provider that hasn't shipped.

**One wave, one branch per repo — not one per bug found along the way.**
Integration keeps revealing things the provider must do; that is the method
working, not new scope. The provider's branch is done when the consumer driving
it stops asking. (Learned on Fog of War: four toolkit PRs for one feature, two
of which conflicted with each other because they were halves of the same change.)

Parallel waves legitimately produce many versions of a module — that is a studio
working. The mistake is three versions *of one thing*.

## Getting to work

One focus per session, stated out loud — *working on X, done means Y* — and
only what serves it gets loaded. For multi-step work, follow the shared
[execution brief and finish-line contract](docs/teams/roles/working-agreements.md#13-execute-the-agreed-brief-to-its-finish-line).
Carry the agreed outcome through execution and handoff; a progress update does
not create another permission gate.

1. Follow the operator's stated task. Ask for focus only when it is missing.
   Issues and PRs are the shared paper trail; no project board is required.
2. Read the Team lens for the work in `docs/teams/roles/`.
3. Read the **owning repository's** `CLAUDE.md`/`AGENTS.md` and nearest scoped
   instructions. Toolkit rules and package seams belong in their source-owning
   packages, not in a parallel project-management specification.

- **Work in a worktree, one per line of work**, under `.worktrees/<name>` in
  every child repository.
- PRs link to an issue explaining the deliberate work. One issue may follow
  multiple PRs across repositories; do not manufacture an issue for every branch
  or require a board entry. Close the issue when its scope is complete, not when
  the first linked PR lands.
- Publish work for visibility without making every PR a draft. Completed,
  checked work can open ready for review; pending review alone is not a draft
  condition.
- Local-stack integration PRs stay draft while verification or replacement of
  pseudo-version pins with released provider tags is outstanding. They may be
  technically reviewable, but are not mergeable. Protos expressing the agreed
  design contract can merge before stack verification so CI publishes bindings.
- **Ready for review** and **merge-ready** are distinct. Merge readiness requires
  applicable verification, review and release prerequisites; neither label
  authorizes an automatic merge.
- Feature PRs and rules/engine changes get one independent review round from a
  session that did not implement the change; pin bumps, small mechanical fixes
  and a doc that describes no behaviour may skip it. A doc that says what code
  does is reviewed against the code (pr-review skill). The record is a verdict published on the PR — a
  local review file is not the review record.
- Anything on your own machine is yours and binds nobody. Shared work is
  recorded in linked issues and PRs.

Adding to the game starts with designing the change with the operator. Record
that agreement, then derive and check a faithful plan and implement it without
another approval ceremony. Approval can happen in conversation and be recorded
in the issue or design PR; a separate design PR is not a universal prerequisite.
Cross-repo design documents live in `ideas/<topic>/design.md`. The linked issue
can follow the implementing PRs; a design PR need not stay open as a task store.
The design skill (`.agents/skills/design/SKILL.md`) governs design, planning and
architectural-gap judgment. Routine documentation and mechanical work do not
need a separate design process.

## When you hit a gap

A convention nobody wrote down, a doc that contradicts practice, a pointer that
resolves to nothing — that is a finding, and it is worth more than the workaround
you are about to apply. Open an issue naming the gap and what it cost, then carry
on with the work.

**Do not write the rule from the session that hit it.** That session is saturated
with its own incident and will shape a general rule around the one example in
front of it.

**The case belongs in the issue or PR; the rule belongs in the doc.** Evidence and
measurement stay permanent in git, one hop away. A doc every session loads carries
the instruction and as much of the spirit as the rule will need when it is
inconvenient — no more.

**The tell is greppable, so the rule is a mechanism.** Case-file material in a
loaded doc smells: past-tense decision narration, attributed quotes, commit
pins. Name the hazard in the present tense instead, and check the prose before
publishing: `game-dev/scripts/check-doc-genres.sh`. A line the operator rules
case-file carries `<!-- case-file -->` inline and is skipped.

## Pointers

| For | Read |
|-----|------|
| Execution briefs, stopping points, model/context budgets and PR workflow | `docs/teams/roles/working-agreements.md` |
| Team charters and role lenses | `docs/teams/roles/` |
| Layer model, trust boundaries, data flow | `docs/architecture.md` |
| Extended glossary | `docs/vocabulary.md` |
| What each layer knows and doesn't | `docs/boundaries.md` |
| Running the game locally | `docs/howto/` |
| Starting or slicing a line of work | `.agents/skills/story/SKILL.md` |
| What binds the workspace, and the run-record template every PR copies | `knowledge/` |
| Designing anything | `.agents/skills/design/SKILL.md` |
| The independent review round | `.agents/skills/pr-review/SKILL.md` |
| Cutting a release (`dev` -> `main`) | `game-dev/scripts/release.sh` |
