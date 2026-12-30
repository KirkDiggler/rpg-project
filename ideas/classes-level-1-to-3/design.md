# Classes from level 1 to 3 — a level brings grants and choices

Index: [README.md](README.md). The rows for every class:
[class-rows.md](class-rows.md). The edition picks:
[edition-picks.md](edition-picks.md). Open rulings wait on the story's
checklist, [rpg-project#1949](https://github.com/KirkDiggler/rpg-project/issues/1949).

## Shape

A class, and a subclass once chosen, is rows: a level, and what it brings.
Taking a level gathers the rows that speak at that level, asks their choices
and applies what they bring. Creating a character is taking level 1.

```mermaid
flowchart TD
    C[Class rows] --> L
    S[Subclass rows] --> L
    X[Later: race, feat] -.-> L
    L["A level<br/>grants and choices"] --> T["Taking a level<br/>creation is level 1"]
    T -->|asks| Q[A choice]
    Q -->|the pick fills a blank| G
    Q -->|the pick adds a source| S
    T -->|applies| G["What the level brings"]
    G --> F[A feature on the sheet]
    G --> O[Anything else:<br/>a proficiency, a spell, a number]
    F --> P[Its pool]
    F --> OF[Its offer]
    OF -->|spends| P
    OF -->|pays for| ST[Its status]
```

A feature stays a thing on the sheet. What makes it work is an offer that pays
for a status, and where it has uses, a pool the offer spends. The status and
the offer are the tooling that exists; the pool is
[rpg-project#1947](https://github.com/KirkDiggler/rpg-project/issues/1947).

## Law

**Rules base**

- The rules base is the 2014 text. A 2024 rule comes in only as a named pick.
- A pick between rule variants is data a world's owner can choose. No pick is
  a branch in the engine.
- A rule variant that needs a system the game lacks is not avoided for that
  reason. The feature is the system's first use case.

**A level**

- A level is a list of grants and choices, written as data. No fact about a
  level lives only in code.
- Taking a level is one act: gather the rows from every source that speaks at
  this level, ask the choices, apply what they bring.
- Creating a character is taking level 1. The methods that serve level 1
  serve every later level that has grants or choices.
- A grant is whatever the level brings. There is no closed list of kinds.
- A choice's pick either fills a blank in a grant or adds a source of rows.
  A subclass is a pick that adds a source.
- What a character holds grows by reading the character's numbers. Nothing is
  granted a second time to make it stronger.

**A subclass**

- A subclass is rows, added to a class without code.
- Every class has at least the subclass in the open rules. A class may have
  more, so that the player has a choice to make.
- A class asks for its subclass at the level the 2014 text gives.

**A feature**

- A class feature is on the sheet. It is powered by an offer and a status.
- A count that would still mean something if its status went away is a pool,
  not a status's counter.
- A pool manages its own lifecycle and does nothing else: its size, when it
  refills and by how much. Anything that reacts to a pool is a status.

## Rulings

| ID | ruling | status | scope | ruled by | date |
|---|---|---|---|---|---|
| R1 | The rules base is 2014. A 2024 rule is brought in only as a deliberate, named pick. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R2 | A class feature stays on the sheet and is powered by an offer and a status. The offer is how the status is paid for. | settled | rulebook, session | KirkDiggler | 2026-12-28 |
| R3 | A resource pool manages its own lifecycle and that is all it does. It is configured for how it refills, loads with its owner and hears events as a status does. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R4 | The design of the pool waits until the engine events rework settles. It is tracked on rpg-project#1947. | deferred-until-the-events-rework | rulebook | KirkDiggler | 2026-12-28 |
| R5 | The subclass arrives when the 2014 text says: cleric, sorcerer and warlock at 1, druid and wizard at 2, the rest at 3. The sorcerer, warlock and cleric level 1 to 3 features follow it. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R6 | Weapon Mastery is left out. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R7 | The ranger's Favored Enemy takes the 2024 text: Hunter's Mark is always prepared, with free casts. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R8 | Berserker Frenzy is 2014: the bonus attack and the exhaustion. A gap with a real use case is a reason to take the route, not to avoid it. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R9 | Bardic Inspiration is rolled as in 2014. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R10 | Song of Rest is kept. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R11 | These stay 2014: rage's length and refill, Divine Smite as a feature, paladin and ranger slot casting from level 2, Second Wind, the monk's kit, Wild Shape, healing spell dice. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R12 | In the long term a world's owner chooses between rule variants. Each pick stays configuration driven. | settled | rulebook, worlds | KirkDiggler | 2026-12-28 |
| R13 | One open-rules subclass per class is the baseline. More subclasses come in so that a player has a choice. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R14 | A level-up brings the level's grants, as any level does. | settled | rulebook, session | KirkDiggler | 2026-12-28 |
| R15 | Creating a character is taking level 1. The same methods are there at every level that has choices and grants. | settled | rulebook, session, api, web | KirkDiggler | 2026-12-28 |
| R16 | A grant is whatever the level brings. The kinds of thing a level may bring are not limited by a rule. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R17 | The cleric's uses kept as a status's counter are a miss of the status conversion. They belong in a pool. | settled | rulebook | KirkDiggler | 2026-12-28 |
| R18 | The work starts with the one 2014 subclass per class. Whether added subclasses are original or from the published books is decided when the first one is added. | settled | rulebook | KirkDiggler | 2026-12-29 |
| R19 | The ranger takes the 2024 Deft Explorer in place of Natural Explorer: Expertise in one skill and two languages. The 2014 feature does nothing in this game. | settled | rulebook | KirkDiggler | 2026-12-29 |
| R20 | Casting beyond level 1 spells from level 1 slots is its own story, rpg-project#1951, run separately from this one. | settled | rulebook, session | KirkDiggler | 2026-12-29 |
| R21 | A feature that offers a choice when used: one feature describes its options, a row per option. See [features-that-choose.md](features-that-choose.md). | settled | rulebook, session | KirkDiggler | 2026-12-30 |
| R22 | A level is taken with whatever the build has. Nothing refuses a level for content not yet built, and nothing reports it. Characters are created fresh before every playtest. An earlier cut refused such a level; it was withdrawn when the operator ruled out carrying characters between builds before beta. A build version on the sheet is a migration note, not built. | settled | rulebook | KirkDiggler | 2026-12-30 |
| R23 | Danger Sense waits for a sight fact on the save; the broader advantage is not built. | settled | rulebook | KirkDiggler | 2026-12-30 |
| R24 | Exhaustion is built before the Berserker's rows; Frenzy does not ship without its cost. | settled | rulebook | KirkDiggler | 2026-12-30 |

## Open

- **O1. How a feature the player presses reaches its offer.** An offer today
  is raised by an event. A feature pressed on the player's turn has no event.
  Waits on the engine events rework.
- **O2. An answer that names a target or an amount.** Bardic Inspiration picks
  an ally; Lay on Hands picks how many points.
- **O3.** Settled by R20: casting is rpg-project#1951.
- **O4. Whether added subclasses are original or from the published books.**
  Not needed yet (R18). Decided when the first added subclass is written.
- **O5.** Settled by R19.
- **O6. Which spells take the 2024 text.** Moved to the casting story,
  rpg-project#1951.
- **O7. A second body.** Wild Shape and the warlock's familiar need one.
  Named, not looked at.
- **O8. How this law sits with the advancement law** in
  `ideas/characters/advancement/`. That design states that requirements are
  level-indexed data and that the subclass level is one field. This design
  agrees and goes further: creation and level-up are one act, and a subclass
  brings rows. Which statements there are superseded is not yet worked
  through.
- **O9. The numbers and questions a status cannot read yet:** proficiency
  bonus, speed, creature type, temporary hit points. Each arrives with the
  first row that needs it.
