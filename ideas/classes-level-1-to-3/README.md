# Classes from level 1 to 3

Story: [rpg-project#1949](https://github.com/KirkDiggler/rpg-project/issues/1949).
Follows the status and effects story, rpg-project#1859.

| Document | What it is |
|---|---|
| [design.md](design.md) | The law: the shape, the rules and the rulings |
| [class-rows.md](class-rows.md) | All twelve classes, levels 1 to 3, as rows of what each level brings and what each row waits on |
| [edition-picks.md](edition-picks.md) | Where 2014 and 2024 differ at these levels, and what was picked |
| [what-exists.md](what-exists.md) | What the engine already does that this work reuses, as read on 28 December 2026 |
| [features-that-choose.md](features-that-choose.md) | A feature that offers a choice when used: what we want, what the build cannot say, the shape asked |

No walkthrough exists yet. The design holds the shape and the rulings; owners
and contracts are not settled, and the walkthrough is written when they are.

## The brief

**Outcome.** A player can take any of the twelve classes from level 1 to
level 3, choosing a subclass where the class has one. An author adds a class,
a subclass or a rule variant by writing rows and not code.

**Who it serves.** The player, who gets twelve classes and real choices. The
author and the world's owner, who configure classes instead of asking for
engine changes.

**Constraints.**

- The work starts from gaps in the tooling. Making one feature work is not
  the goal; making every feature of its kind simple to write is.
- Statuses, effects and offers are the tooling. They are reused, not rebuilt.
- The rules base is 2014, with named 2024 picks.

**Not in this work.**

- Levels above 3, multiclassing, feats and ability score improvements.
- Weapon Mastery.
- The design of the resource pool, which waits on the engine events rework
  (rpg-project#1947).
- Casting beyond level 1 spells from level 1 slots, which is its own story
  (rpg-project#1951).

**What someone can see when it works.**

- A fighter reaches level 3, is asked for an archetype, picks Champion and
  crits on a 19.
- A barbarian rages from the turn menu, spending a use that comes back on a
  long rest, and has three uses at level 3.
- A ranger, wizard, sorcerer and warlock can each be created and played.
- A new subclass is added by writing its rows, with no change to the engine.

**Finish line for the design.** The design PR is merged with the operator's
agreement on the shape; the story lists its slices; each open ruling is on
the story's checklist.

## Two jobs, and the first does not wait on the second

**Getting the classes to level 3** is mostly plugging in the levels:

- rows for levels 2 and 3, in the class table that level-up already applies;
- one fix, made once for every class: level-up takes the answer to a choice,
  so a level with a subclass or a fighting style is no longer refused;
- content: the statuses for new features, and rows for the six classes that
  have none.

**Moving the hand-written features onto offers and pools** is the tooling
cleanup: Rage, Second Wind and the rest become offers that spend a pool. It
waits on the engine events rework.

The features that are hand-written today keep working while the first job is
done. In [class-rows.md](class-rows.md), a row marked "pool" or "pressed
feature" for a feature that exists today waits on the second job only for its
cleanup, not to be played.

**First slice:** a fighter reaches level 3, picks Champion and crits on a 19.

## The gaps, with the feature that proves each

| Gap | First use cases | Where it stands |
|---|---|---|
| A choice at any level whose pick brings things | Fighting style; every subclass; Expertise | Ruled as the level shape (R14 to R16). Does not wait on the events rework. |
| A subclass that brings rows | Champion; Berserker; the cleric's domains | Same shape (R13, R15). |
| A pool that manages its own lifecycle | Ki, rage, Lay on Hands, hit dice | Ruled (R3), parked (R4): rpg-project#1947. |
| A feature the player presses on their turn | Rage, Second Wind, Cunning Action | Open (O1). Waits on the events rework. |
| An answer that names a target or an amount | Bardic Inspiration, Lay on Hands, Arcane Recovery | Open (O2). |
| Casting beyond a level 1 cleric | Every caster; a status that changes a cast (Disciple of Life, Metamagic) | Its own story: rpg-project#1951 (R20). |
| Exhaustion | Berserker Frenzy | Not started (R8). |
| Hit dice spent at a short rest | Song of Rest | Not started (R10). |
| Numbers a status cannot read | Jack of All Trades (proficiency bonus), Unarmored Movement (speed), Turn Undead (creature type), Dark One's Blessing (temporary hit points) | Each arrives with its first row (O9). |
| A second body | Wild Shape, Pact of the Chain | Named only (O7). |

The count of rows behind each gap is in [class-rows.md](class-rows.md).
