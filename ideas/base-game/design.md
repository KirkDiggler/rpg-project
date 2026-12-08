# The base game and the pieces kit — mini games on combat's system

## Shape

```mermaid
flowchart TB
    subgraph Leaves[Rulebook-free leaves: play/*, each depends only on core]
        Base[Base game: who is playing, steps in order, moves offered, scores, end, winner, tie]
        Kit[Pieces kit: pieces with a face and a value, sources, places and who sees them, piece verbs, combining]
        Clock[play/clock: a Turn or a Tick, whose go]
        Record[play/record: the story, with its audience]
    end

    subgraph Rulebook[rulebooks/dnd5e]
        Comp[The game composition: holds the game in progress, its clock and its places, and carries between them]
        Grants[Grants: taking part grants the game's moves, beside an item and a monster's kit]
        Door[The paying door: a move's cost is charged, then it resolves]
        Status[Statuses on whoever is playing: a rule that listens while a move resolves]
        Ask[The rulebook asked: a save, a skill roll, a strike]
        Sender[The game as a sender, through the one door for NPCs]
        Sheet[The sheet: hit points, coin, conditions]
    end

    Player[A player's move: a reference, never a number] --> Comp
    Sender -->|an NPC's answer, carried out as the same move| Comp
    Comp --> Grants --> Door
    Door --> Status
    Door --> Ask
    Door -->|charges| Sheet
    Comp -->|whose go| Clock
    Comp -->|the move, once paid| Base
    Comp -->|its piece verbs, once paid| Kit
    Base -->|what happened, as values| Comp
    Kit -->|what happened, as values| Comp
    Comp -->|moments and notices| Sender
    Comp -->|entries, each with who may read it| Record
```

A mini game is configured, not written. The base game says who is playing,
what happens in which order, which moves a player may make, what is counted,
when it ends and who wins. A game with dice or cards adds the pieces kit:
pieces, where they come from, where they sit and who can see them there, the
verbs that change them, and how they are added up. Both are leaves that know
no rulebook; the rulebook's game composition joins them to the pieces combat
already uses: a clock for whose go, grants for the moves, the paying door for
what a move costs, statuses for rules that listen while a move resolves, the
rulebook for a character's roll, and the one door for NPCs. A fight uses the
same pieces with hit points on the sheet and no base game.

The working sketch of the four games written in these headings is
[lineup.md](lineup.md); it is shape, not law.

## Law

### Two layers

- A mini game is configured from the base game and, when it has dice or
  cards, the pieces kit. A game is not written as its own code (R1, R2).
- The base game holds who is playing, the steps in order, the moves each
  player may make at each step, the scores, when the game ends, who wins and
  what a tie does (R2).
- The base game knows no rulebook, no dice, no coin and nothing of how an
  NPC decides. It hands back what happened as values and never publishes
  (R2).
- The pieces kit holds pieces, sources, places and combining. A game with no
  pieces uses no kit, so pieces are not part of the base game (R3).
- The base game and the kit are leaves that depend only on `core`. Neither
  imports the other or a clock; the rulebook's game composition joins them,
  as the encounter joins its clocks and its record (R22).
- A leaf interprets only its own authored rules, held as data; a rule of a
  rulebook in a leaf is a layering fault.

### Who is playing

- Who is playing and whose go it is are a clock's (`play/clock`). The game
  keeps no turn order of its own (R1).
- The composition holds the game's clock and hands the base game whose go it
  is, as a caller hands a clock its order.
- A creature is on one clock at a time (clock R6). A game's clock never holds
  a creature that another clock also holds; whether a seat is the creature
  itself, transferred off the world's clock, is open (R13).

### Pieces

- A piece has a face, a value and any further marks, such as a suit. Every
  face states its value; nothing about a piece is implied or defaulted (R4).
- A source gives pieces. A die gives a face again each time it is rolled; a
  deck gives each piece once; a finite supply gives faceless pieces until it
  runs out (R3).
- A place holds pieces (a cup, kept, a hand, the table, out) and states who
  sees what is in it. What a viewer is shown is built from the place's rule
  for that viewer, never widened by the viewer's request (R3).
- A piece changes only by a piece verb: roll, deal or draw, move between
  places, turn to another face, reveal (R5).
- Combining reads a place: add the values, match a pattern, or take the best
  subset. A pattern list with its tie-breaks and a betting round are named
  kit components; an author names one and sets its numbers, never spells it
  (R9).

### Moves

- A move is an ability granted by taking part in a game. A game is a grantor
  of moves beside an item and a monster's kit (R6).
- A move goes through the paying door: what it costs is charged before it
  resolves, and a move nobody can pay for changes nothing (R1, R6).
- A move that changes a piece is defined as piece verbs. A move named by a
  bare word with no verbs is refused when the game is checked (R5).
- The `palm` cheat is a move that turns one die under the mover's own cup to
  another face, unseen, with its own count of uses (R5).
- A player's move and an NPC's move are the same move through the same door.
  An NPC's choice arrives as an answer through the one door for NPCs and is
  carried out as that move (R1; one-door R1).
- A game rule that must listen while a move resolves is a status on whoever
  is playing (R1).

### Scores and costs

- A score is a named count, per player or shared. Scores belong to the game
  in progress, never to its definition, as an item's counts belong to the
  item and not to its recipe (R6; toolkit ADR-0048).
- A move's count of uses is a score of the game in progress (R5, R6).
- What a move costs (an action, coin, a pie from the supply) is paid at the
  door and is not a score. What a payment buys in the game, such as coins in
  the pot, is a score (R6).

### Rolls, fights and NPCs

- A game's dice are pieces. A character's roll (a save, watching for a
  cheat) is not a piece: the game asks the rulebook and receives a result
  (R7).
- A fight is not a game: hit points live on the sheet. A fight and a game
  share the clock, the door, statuses and grants (R8).
- An NPC at a game answers through the one door. The game is a sender and
  owns its moments, notices and answers (one-door design, "The table as a
  sender"); an NPC in a seat is told what a player in that seat would be told.

### Standing

- The server is authoritative. Nothing from the client is trusted, a time
  included (R11).
- The web renders what the server sends, the moves a seat may make included,
  and derives none of it (R11).
- The API orchestrates games by key and builds no game content (R11).
- A game held in one server instance's memory is a shortcut that is done
  properly before release (R11).

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | Mini games and combat run on the same system: a game's rules are statuses on whoever is playing where a rule must listen to a move resolving; its moves are abilities granted by taking part, run through the one paying door; who is in is a clock that already exists; custom one-off games are not built (rpg-project#851 ruling 27) | KirkDiggler | 2026-12-07 |
| R2 | settled | Two layers. The base game holds who is playing, steps, moves, scores, end, winner and tie, returns values and never publishes, and knows no D&D, dice, coin or NPC deciding (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R3 | settled | The pieces kit: a piece is a face and a value with further marks; a source (a die repeats faces, a deck gives each once, a finite supply gives faceless pieces); a place with a rule for who sees it; combining (add, match a pattern, best subset). Pieces stay out of the base because half the keep's games have none (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R4 | settled | Every face states its value; nothing about a piece is implied or defaulted (rpg-project#1605, the operator's reply to the sketch) | KirkDiggler | 2026-12-08 |
| R5 | settled | A move that changes a piece is defined by the kit's piece verbs (roll, deal or draw, move between places, turn to another face, reveal); `palm` is a move that uses the turn verb unseen, with its own count of uses; a bare word such as `kind: turn` is not enough (rpg-project#1605, the operator's reply to the sketch) | KirkDiggler | 2026-12-08 |
| R6 | settled | Scores belong to the game in progress (definition versus instance, as toolkit ADR-0048); what a move costs goes through the door; a game is a third grantor of moves, beside an item and a monster's kit (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R7 | settled | A game's dice are pieces; a character's roll is not a piece, the game asks the rulebook and gets a result back (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R8 | settled | A fight is not a game: hit points live on the sheet; a fight and a game share the clock, the door, statuses and grants (rpg-project#851 rulings 27 and 28) | KirkDiggler | 2026-12-08 |
| R9 | settled | The design is written against a lineup: Lady's Favor rebuilt on the base first; Hold'em configured on paper only, as the test that the shape could hold it; the drinking contest; the food fight. Betting rounds and pattern lists are named kit components, never spelled by an author (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R10 | settled | Order after this story: a saving-throw game, then the food fight or a puzzle, then cards (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R11 | settled | Standing constraints: server authoritative, never trust the client; the web renders protos and derives nothing; the API never builds game content; one instance holding state in memory is a shortcut to do properly before release (rpg-project#851; rpg-project CLAUDE.md) | KirkDiggler | standing, restated 2026-12-05 |
| R12 | open — on the story | How much of a game an author writes (Open 1) | — | — |
| R13 | open — on the story | A game's clock and the world's clock (Open 2) | — | — |
| R14 | open — on the story | How a table row names its cheat and its uses left (Open 3) | — | — |
| R15 | deferred-until-the-base-game-exists | Whether a puzzle shares the base game (Open 4) | KirkDiggler | 2026-12-08 |
| R16 | open — on the story | The missing tools named and not built here (Open 5) | — | — |
| R17 | open — on the story | The roll beat: a timed step Lady's Favor already has (Open 6) | — | — |
| R18 | open — on the story | Coin and the door (Open 7) | — | — |
| R19 | open — on the story | What leaves a game as its outcome (Open 8) | — | — |
| R20 | open — on the story | The step words, and where they stop (Open 9) | — | — |
| R21 | open — on the story | Lady's Favor plays the same after the rebuild, and what "the same" covers (Open 10) | — | — |
| R22 | open — on the story | The two layers are sibling leaves joined by the composition (Open 11) | — | — |
| R23 | open — on the story | Where a game's moments come from (Open 12) | — | — |

## Open

1. **How much an author writes (R12).** Either the author writes a game's
   steps out in the site, or names a game and sets only its numbers, with the
   steps viewable. Recommendation: a named game with its numbers set and its
   steps viewable, so an author cannot write a script and the studio can still
   show the rules. Blocks the author-facing words, not the engine.
2. **A game's clock and the world's clock (R13).** Because a creature is on
   one clock at a time, seating him on a game's clock takes him off the
   world's clock for as long as he sits, or seating is not a clock membership
   at all. R1 (who is in is a clock) and clock R6 together leave only two
   ways: the creature is transferred, or the game's clock holds a seat that
   is not the creature. Also question 2 on rpg-project#1602. Recommendation: seating is a
   transfer, so a seated gambler pulled into a fight leaves the game's clock
   and sits the hand out, which is today's "cannot act" behaviour reached the
   clock's way. Blocks the slice that moves the table onto a clock.
3. **A row names its cheat (R14, one-door R27, rpg-project#1599).** With a
   cheat now a defined move, a row names the move and its count of uses left
   is that move's score. The spelling an author sees is the operator's.
4. **Puzzles (R15).** A puzzle (ordered steps, a wrong step resets, no sides,
   no winner) may or may not share the base game; decided after the base game
   exists.
5. **Missing tools (R16).** Named, not built in this story: rounds where
   everyone acts at once (the drinking contest), a ballot (the keep's vote),
   a group roll (Shared Fortune and Combined Effort), an opposed roll (shove,
   arm wrestling, and the catch, which today is a one-off comparison inside
   the table), and a wall-clock countdown. Each arrives with the game that
   brings it.
6. **The roll beat (R17).** Lady's Favor already waits a set number of
   seconds before a roll under the cup may be shown, judged on a time the
   server stamps. Its play cannot stay the same unless the rebuild carries
   it, so a timed step is not wholly missing. Recommendation: a place rule
   ("shown no sooner than N seconds after it was filled"), with the time
   handed in by the caller as randomness is, so no leaf reads a clock.
7. **Coin and the door (R18).** The stake is coin. The door charges turn
   slots, counted capacity and named pools, from a payer who must be a
   creature in the cast, and a second budget may pay pools it owns. Coin is a
   field of a character's sheet, a monster sheet has none, and a guard's coins
   sit in the table's purses. The gap is the rulebook's (`combat`'s gate and
   the `character` and `monster` sheets) and the operator's to rule.
   Recommendation: coin becomes a keyed pool the payer's own sheet answers,
   in copper, with a guard's purse moved onto his sheet; the price stays
   keyed, never a new field per currency, and an item or a game's supply pays
   as a second budget, as an item's uses already do.
8. **What leaves a game (R19).** A pot won, a title, a remembered failure, a
   status a failed save leaves. Who applies each (the host to a wallet, the
   rulebook to a sheet, the world as a fact others can learn) is not settled.
9. **Step words (R20).** A list of steps can grow into a scripting
   language, and the turn loop ("each player, until their cup is empty") is
   where it shows first. [lineup.md](lineup.md) proposes the smallest set
   that covers the four games and shows where it fails.
10. **Play unchanged (R21).** The brief assumes Lady's Favor plays the same
    after the rebuild; it is not ruled. Within it: whether the order in
    which the verb's dice are drawn is part of play (tests pin which draw each
    roll and each NPC pick takes), and whether a move's cost at the table is
    nothing but the stake, as today.
11. **Where the layers live (R22).** `play/*` leaves depend only on `core`,
    so the kit cannot import the base game and the base game cannot import a
    clock; "the kit sits on the base" holds only as the composition joins
    them. Recommendation: two sibling leaves, `play/game` and `play/pieces`,
    with the dnd5e game composition as the courier; the base game reading its
    own rules as data follows `play/tablegame`'s precedent, which the toolkit
    states rather than assumes.
12. **A game's moments (R23).** The table's moments (`dealing`, `dealt`,
    `rolled`, `table-turn`, `caught`, `sat`) are one game's words. Either each
    named game declares its own moments, or the base game's steps and the
    kit's verbs yield general ones (a turn starts, a piece is shown) that a
    game's sender names. Recommendation: each named game declares its own,
    built from its steps, so the one-door contract and every existing row
    stand.
</content>
</invoke>
