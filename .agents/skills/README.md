# Canonical skills catalog

Shared repeatable procedures belong here only after individual review and approval.

The canonical skills:

- `story/SKILL.md`: the week goal, its feature stories, their technical slice issues, the playtest slice, the holding zone, and the names (story, S<n>, R<n>) everyone uses.
- `scout/SKILL.md`: checking one fact with a small read-only session before work is set up.
- `lead/SKILL.md`: leading an agreed Team outcome across milestones, assignments and handoffs.
- `prototype/SKILL.md`: try an idea against an example, challenge an assumption or work hands-on. Explore freely, then pursue agreed goals in batches. The operator owns the direction and can slow the pace at any time.
- `design/SKILL.md`: brainstorm possibilities, shape and explain contracts, plan and judge architectural gaps.
- `build-slice/SKILL.md`: the builder's contract for one slice: check what it rests on, report gaps, build from the slice issue alone.
- `walk/SKILL.md`: the walk on a real stack, run as the standing QA script.
- A slice's look and walk start on its own walk site, then fold into the castle: `build-slice/SKILL.md` ("The walk site").
- `pr-review/SKILL.md`: the independent review round and its QA handoff.
- `merge-out/SKILL.md`: merging a wave inside-out and shipping the slice.
- `ingest/SKILL.md`: the judgment that turns notes and run records into knowledge lines, between the team-memory tool's collect and apply.
- `work-records/SKILL.md`: journals, architecture decision records and retrospective field notes; keeps their roles distinct from delivery issues and living story overviews.

For how these existing owners connect a significant decision to its implementation
and the larger architecture, see the [architecture record trail](../../docs/working-procedures/architecture-records.md).
It is a reference map, not another skill or approval workflow; canonical procedures
remain in the skills linked there.

Changes to shared procedures follow the operator's agreement; a skill is not permission to add approval ceremonies.

`.opencode/skills` and `.claude/skills` are legacy candidates, not inputs. They may inspire a reviewed procedure, but they are not automatically part of this namespace.

AGENTS invariants and live state must never be copied into a skill. Keep stable project law in AGENTS/CLAUDE files and current state in linked issues and PRs.

Repository-only procedures belong in that repository's `.agents/skills/`, not in this cross-repository rpg-project catalog.
