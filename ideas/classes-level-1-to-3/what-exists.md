# What exists, as read

Working document for [design.md](design.md). A record of what the engine
already does, so that working pieces are reused and nothing is built twice.
It is not the design, and it is not a list of constraints: leveling up and
the resource pool were never built out, and their design starts from what
they are meant to do.

Read from `rpg-toolkit` at `bd94a7ce7` on 28 December 2026. Nothing was
compiled or run. Paths are under `rulebooks/dnd5e/` unless written in full.

## Working, and to be reused

**Statuses and effects.** About sixty rulebook statuses are written with the
status words (`status/`, leaf `mechanics/effects/`). A status has effects that
hear a subject and answer with a change, and four ways to behave when given
again. Blanks in a status are filled when it is given. Numbers that grow with
level are read when the effect fires.

**Offers.** An offer is an effect's answer: who is asked, what it costs, what
it adds. Warding Flare (`status/rulebook_cleric.go`) is the model.

- Several offers from one status are put to the player as one question with
  options.
- A cost names turn resources (action, bonus action, reaction, movement) and
  a counter on any status the holder has.
- An offer can be raised before a roll, after a roll, after a hit and when a
  blow would drop someone.
- A monster takes every offer without being asked.
- The path: a door raises a subject, the courier hears it for each held
  status, the offer pauses resolution, the session poses it, the player's
  answer resumes it and the cost is paid.

**How a status listens.** There is no subscription. A character is loaded
with its saved statuses; on each call the courier re-gives them from their
saved fillings and raises the event at each one. Changed sheets are written
back. A rest raises its own subject after the sheet's rest runs.

**The turn menu.** The session builds the player's options from the sheet's
abilities, casts, attack, move and speak. An `Activate` verb exists and
carries a chosen target; Bardic Inspiration uses it.

**Class grants.** A class's grant table gives features and statuses, each
status with its blanks filled, and shared code applies it at creation and at
level-up. The level a class asks for its subclass is one number per class.

**Item pools.** Items and monster kits have a pool written as data: a
maximum and what it refills on.

## Present but not carrying the work

**Leveling up.** Level-up applies features, statuses and spells from the
class's table. It refuses a level that asks for a subclass, a skill, a
fighting style or Expertise, and a grant that carries proficiencies,
equipment, spells or languages. Barbarian, fighter, rogue and bard stop at
level 2; wizard and druid at level 1.

**Subclasses.** A subclass is an id with a name, a description and a parent
class. About forty exist, some from the published books. None brings
anything, except the cleric's domains, whose features, statuses and
proficiencies are given by code that checks the domain by name. Five classes
never ask for a subclass. Tracked as rpg-toolkit#1767.

**"A picked option brings things"** exists five separate ways: class, race
and subrace, background, fighting style, cleric domain. Only the class uses
the grant table.

**Class grants above level 1.** Six of twelve classes have a grant table.
Only the fighter has a row above level 1.

**The character's resources.** Sized, refilled and resized by code written
per class. A cost on an offer cannot name one. The cleric's uses sit in a
status's counter (R17).

**Features as code.** Thirteen features, among them Rage, Second Wind,
Action Surge, the monk's ki features and Bardic Inspiration, are written by
hand and pay through a separate gate from offers.

**Casting.** Each castable spell has a hand-written profile; 28 of 75
catalogued spells have one. The slot is fixed at level 1, the caster's level
is not read, there are no reaction casts and no level 2 lists, and the
warlock's slots are not built. A held status can stop a cast and cannot
change one.

## Seen once, not confirmed

Each came from one read and was not run.

- Rage reaches the session as a status to give with no blanks filled, and no
  place outside tests was found that supplies its damage bonus.
- The Death domain lists a weapon proficiency that creation does not apply,
  and the domain is missing from the cleric's list of options.
- The `inspire`, `speed` and `ability_score` subjects are declared and
  nothing raises them.
- A level 3 full caster gets a level 2 slot pool that no spell can spend.
- The wizard's subclass choice has two spellings in two files.

## Why there are two pools

Nobody decided there should be two. The character's pool once refilled
itself by listening for rests; a later fix for hit dice coming back twice
kept a direct refill loop and left the listener unused. Items then got a
pool of their own, written as data. The status work gave statuses their own
counters and put the cleric's uses there. R3 and R17 are the answer.
