# The base game and the pieces kit — mini games on combat's system

## Shape

```mermaid
flowchart TB
    Author[The author writes the game: pieces, places, steps, moves, scores, end, winner] -->|carried by the site today, owned by the world later| Def

    subgraph Leaves[Rulebook-free leaves: play/*, each depends only on core]
        Def[A game's definition: authored data in the closed step words]
        Base[Base game: who is playing, steps in order, moves offered, scores, end, winner, tie]
        Kit[Pieces kit: pieces with a face and a value, sources, places and who sees them, piece verbs, combining]
        Clock[play/clock: a Turn, whose go]
        Record[play/record: the story, with its audience]
    end

    subgraph Rulebook[rulebooks/dnd5e: imports the leaves, never the other way]
        Comp[The game composition: holds the game in progress, its clock and its places, and carries between them]
        Grants[Grants: taking part grants the game's moves, beside an item and a monster's kit]
        Door[The paying door: a move's cost, coin included, is charged, then it resolves]
        Status[Statuses on whoever is playing: a rule that listens while a move resolves]
        Ask[The rulebook's roll: a save, a skill roll, a strike]
        Sender[The game as a sender, through the one door for NPCs]
        Sheet[The sheet: hit points, coin, conditions]
    end

    Def --> Base
    Def --> Kit
    Player[A player's move: a reference, never a number] --> Comp
    Sender -->|an NPC's answer, carried out as the same move| Comp
    Comp --> Grants --> Door
    Door --> Status
    Door -->|charges| Sheet
    Comp -->|whose go: the game's turn clock, beside the world's| Clock
    Comp -->|the move, once paid| Base
    Comp -->|its piece verbs, once paid| Kit
    Base -->|waits on an ask, named by an opaque key| Comp
    Comp --> Ask
    Ask -->|a plain result| Comp
    Comp -->|the result, for the game's own rule| Base
    Base -->|what happened, as values| Comp
    Kit -->|what happened, as values| Comp
    Comp -->|moments and notices| Sender
    Comp -->|entries, each with who may read it| Record
```

The author writes a mini game as data: its pieces, places, steps, moves,
scores, end and winner, in a closed list of words the site check knows. The
base game runs it: who is playing, what happens in which order, which moves a
player may make, what is counted, when it ends and who wins. A game with dice
or cards adds the pieces kit: pieces, where they come from, where they sit and
who can see them there, the verbs that change them, and how they are added
up. Both are leaves that know no rulebook. The rulebook's game composition
imports them and joins them to the pieces combat already uses: a clock for
whose go, grants for the moves, the paying door for what a move costs,
statuses for rules that listen while a move resolves, the rulebook for a
character's roll, and the one door for NPCs. A fight uses the same pieces with
hit points on the sheet and no base game.

The earlier cut had the author name a built-in game and set only its numbers;
the operator's ruling 29 moved it to the author writing the whole game (R12).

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
- The base game and the kit are sibling leaves, `play/game` and
  `play/pieces`, that depend only on `core`. Neither imports the other or a
  clock; the rulebook's game composition joins them (R22).
- A leaf interprets only its own authored rules, held as data; a rule of a
  rulebook in a leaf is a layering fault.

### Steps and hands

- The base game runs its steps. It keeps where the game is, nested steps
  included, offers only the moves of the current step, moves on when a
  step's own test holds, and hands back what happened as values (R27).
- Whatever the game waits on is handed back as a value: a payment named by
  an opaque cost key and the score it lands in, a setup named by opaque
  verb keys, an ask, the counts after a move, the totals at a settle. Only
  the verb named for a wait ends it, so no step is skipped (R27, R24).
- The base game still holds no turn order and makes no payment: whose go it
  is, the payment and the piece verbs are the caller's (R27).
- A game in progress plays hand after hand. A hand is one run of the steps;
  starting the next resets every score marked per hand, every once-per-hand
  mark and every fold, and keeps every other score, so what a settle leaves
  in the pot joins the next hand (R28).

### The rulebook's roll

- The game imports nothing from the rulebook; the rulebook imports the game
  (R24).
- A move that needs a character's roll names the ask by an opaque key. The
  game hands back a value saying it waits on that ask; the rulebook makes the
  roll and hands back a plain result; the game applies its own rule to the
  result (R24).
- A game never holds a sheet, a modifier or a die of the rulebook's. A
  character's roll is not a piece (R7).

### The game's definition

- The author writes the game: its pieces, places, steps, moves, scores, end
  and winner (R12).
- A game's definition is authored data. The site carries it today; the world
  owns it once the world holds its own content (R12).
- The step words (`setup`, `open`, `turns`, `round`, `repeat`, `settle`) and
  the tests they read are a closed list. There are no expressions (R20).
- The site check refuses a word outside the closed list by name, with what
  the author may write instead; it is never dropped (R12, R20).
- A definition is never changed by play. What a game in progress counts is
  its own (R6).

### Who is playing

- Who is playing and whose go it is are a clock's (`play/clock`). The game
  keeps no turn order of its own (R1).
- The composition holds the game's clock and hands the base game whose go it
  is, as a caller hands a clock its order.
- A creature at a game is on the game's turn clock for whose go it is and
  stays on the world's clock, so both the game and the world can land events
  and what he learns on him (R31).
- A fight still moves a creature off the world's clock. An NPC seat whose
  creature cannot act (down, or in a fight) is let go because the table asks
  him: he is not dealt in, and he folds mid-hand (R31; one-door "The table as
  a sender").
- An earlier cut had a seated creature leave the world's clock, as in a
  fight; the operator's ruling 31 moved it, because being reachable by both
  clocks is wanted.

### Pieces

- A piece has a face, a value and any further marks, such as a suit. Every
  face states its value; nothing about a piece is implied or defaulted (R4).
- A source gives pieces. A die gives a face again each time it is rolled; a
  deck gives each piece once; a finite supply gives faceless pieces until it
  runs out (R3).
- A place holds pieces (a cup, kept, a hand, the table, out) and states who
  sees what is in it. What a viewer is shown is built from the place's rule
  for that viewer, never widened by the viewer's request (R3).
- A place may state that what fills it is shown no sooner than a set number
  of seconds after it was filled. The time is handed in by the caller, as
  randomness is; no leaf reads a clock (R17).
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
- A cheat is a move defined in the game. `palm` is the move that turns one
  die under the mover's own cup to another face, unseen, with its own count
  of uses (R5, R14).
- A row uses a cheat by the game's name for that move, and its uses left are
  that move's score (R14; one-door R26).
- A player's move and an NPC's move are the same move through the same door.
  An NPC's choice arrives as an answer through the one door for NPCs and is
  carried out as that move (R1; one-door R1).
- A game rule that must listen while a move resolves is a status on whoever
  is playing (R1).

### Scores, costs and what leaves

- A score is a named count, per player or shared. Scores belong to the game
  in progress, never to its definition, as an item's counts belong to the
  item and not to its recipe (R6; toolkit ADR-0048).
- A move's count of uses is a score of the game in progress (R5, R6).
- What a move costs (an action, coin, a pie from the supply) is paid at the
  door and is not a score. Coin is paid at the door (R6, R18).
- A cost that names only pools (coin, a game's uses, an item's charges) is
  paid in a fight or out of one; a cost that names an action or a bonus action
  is refused out of a fight (R29). A reaction and a turn's counted capacities
  are refused out of a fight too (R30).
- What a payment buys in the game, such as coins in the pot, is a score (R6).
- What leaves a game leaves as values. For Lady's Favor that is the pot, and
  the host moves it to wallets (R19).

### Rolls, fights and NPCs

- A game's dice are pieces. A character's roll (a save, watching for a
  cheat) is not a piece: the game asks the rulebook and receives a result
  (R7, R24).
- A fight is not a game: hit points live on the sheet. A fight and a game
  share the clock, the door, statuses and grants (R8).
- An NPC at a game answers through the one door. The game is a sender and
  owns its moments, notices and answers (one-door design, "The table as a
  sender"); an NPC in a seat is told what a player in that seat would be told.
- A game's moments are declared with that game. Lady's Favor's are the
  table's (`dealing`, `dealt`, `rolled`, `table-turn`, `caught`, `sat`), so
  every row written for the table stands (R23).

### Lady's Favor on the base

- Lady's Favor plays the same after the rebuild: what a player sees and can
  do. Which die of the run's stream each roll draws is not part of play
  (R21).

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
| R12 | settled | The author writes the game: its pieces, places, steps, moves, scores, end and winner. A game belongs to the world and starts out written on the site. Overturns the recommendation of a named game with only its numbers set (rpg-project#851 ruling 29). The spelling of the words is R25 | KirkDiggler | 2026-12-08 |
| R13 | superseded | A creature who joins a game's clock leaves the world's clock while the game runs, as in a fight (rpg-project#851 ruling 29). Replaced by R31 | KirkDiggler | 2026-12-08 |
| R31 | settled | A creature at a game is on the game's clock and the world's clock at once, and that is wanted: both can land events and what he learns on him. An NPC is let go of a table's play by being asked (down or in a fight, he cannot act, is not dealt in, folds mid-hand), as the design and not a stopgap. Amends the clock's one-clock rule (rpg-toolkit#2881) (rpg-project#851 ruling 31) | KirkDiggler | 2026-12-08 |
| R14 | settled | `palm` is a move defined in the game, and what it does is change a piece; a row uses it by the game's name for it (rpg-project#851 ruling 29). The exact words a row writes are R26 | KirkDiggler | 2026-12-08 |
| R15 | deferred-until-the-base-game-exists | Whether a puzzle shares the base game (rpg-project#851 ruling 28) | KirkDiggler | 2026-12-08 |
| R16 | deferred-until-the-game-that-brings-each | The missing tools, named and not built here: rounds where everyone acts at once, a ballot, a group roll, an opposed roll, a wall-clock countdown (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R17 | settled | The roll beat is a rule of a place ("shown no sooner than N seconds after it was filled"), with the time handed in by the caller, so no leaf reads a clock (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R18 | settled | Coin is paid at the door (rpg-project#851 ruling 29). The mechanism (coin as a keyed pool on the payer's own sheet, in copper; a guard's purse on his sheet) is the lead's call the plan builds | KirkDiggler | 2026-12-08 |
| R19 | settled | What leaves a game: for Lady's Favor only the pot, moved to wallets by the host as today; titles, remembered failures and statuses wait for the game that brings them (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R20 | settled | The step words are the six in the lineup (`setup`, `open`, `turns`, `round`, `repeat`, `settle`) with a closed list of tests and no expressions (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R21 | settled | "Plays the same" covers what a player sees and can do; which die each roll draws is not part of play, and tests that pin the order of draws are re-recorded on purpose, said so in their slice (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R22 | settled | Two sibling leaves, `play/game` and `play/pieces`, joined by the rulebook's game composition, because a `play/*` leaf may depend only on `core` (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R23 | settled | Each game declares its own moments, so the one-door contract and every existing row stand (rpg-project#1605, calls the lead is proceeding on) | the lead, for the operator to overturn | 2026-12-08 |
| R24 | settled | The game component imports nothing from the rulebook; the rulebook imports it. A move that needs a character's roll names the ask by an opaque key, the game hands back a value saying it waits on it, the rulebook rolls and hands back a plain result, the game applies its own rule (rpg-project#851 ruling 29, the layering question) | KirkDiggler | 2026-12-08 |
| R27 | settled | The base game runs its own steps: it keeps where the game is, offers only the current step's moves, moves on when a step's own test holds, and waits on a payment, a setup, an ask, the counts after a move or the totals at a settle as values; it holds no turn order and makes no payment (rpg-project#1610 review, finding A) | the lead, for the operator to overturn | 2026-12-08 |
| R28 | settled | A game in progress has hands: the next hand resets what is marked per hand, the once-per-hand marks and the folds, and keeps every other score (rpg-project#1610 review, finding B) | the lead, for the operator to overturn | 2026-12-08 |
| R29 | settled | A character may pay from pools outside of combat; payments of an action or a bonus action are still refused there (rpg-project#851 ruling 30; built by rpg-toolkit#2878, `SpendProfile.namesOnlyPools`) | KirkDiggler | 2026-12-08 |
| R30 | settled | Out of a fight a reaction, a turn's counted capacities, a grant and a requirement stay refused like an action, because each is a turn's price; only a cost that names pools and nothing else is paid with no turn (rpg-project#851 ruling 30, the lead's reading) | the lead, for the operator to overturn | 2026-12-08 |
| R32 | settled | For now, when a fight breaks out at a table, everyone is kicked and refunded, with doors left open (a steal moment, other refunds, a player choosing to leave). The lead's reading, for the operator to overturn: the hand in progress is called off for the whole table and every stake goes back; seats are kept; while any creature seated at the table is in a fight no hand is dealt, and play resumes with the next deal after it; "breaks out" means a fight that includes a creature seated at that table (rpg-project#851 ruling 32) | KirkDiggler | 2026-12-08 |
| R33 | settled | The pause under the cup is for every seat, guards included: a guard's roll waits under his cup as a player's does, and he decides whether to turn a die after his wait, so a watch made during it counts against that turn. The lead's readings, for the operator to overturn: Watch is offered to a seat throughout a hand, and between hands it means watching the next hand, once (the button always there, not an automatic watch every hand) (rpg-project#851 ruling 33) | KirkDiggler | 2026-12-08 |
| R34 | superseded | A guard shows at once; the beat is the table's rule on a player's own show (the lead's call on rpg-project#1625, which revised R17 for this game). Replaced by R33 when the operator ruled that the pause is for every seat | the lead | 2026-12-08 |
| R25 | open — on the story | The spelling of the words an author writes for a game (Open 1) | — | — |
| R26 | open — on the story | The exact words a row writes to use a cheat and read its uses left (Open 2) | — | — |

## Open

1. **The spelling of a game's words (R25).** The author writes the game
   (R12) in a closed list of words (R20). Their spelling is shown to the
   operator, as before/after pairs on the site, before the site-dialect slice
   is built. What is settled is that they are a closed list the site check
   enforces; only the spelling waits.
2. **The words a row writes for a cheat (R26; one-door R27;
   rpg-project#1599).** A row names the game's move (`palm`) and reads that
   move's uses left. The exact words are shown to the operator before they
   are built.
3. **Puzzles (R15).** Whether a puzzle (ordered steps, a wrong step resets,
   no sides, no winner) shares the base game is decided after the base game
   exists.
4. **The missing tools (R16).** Rounds where everyone acts at once (the
   drinking contest), a ballot (the keep's vote), a group roll (Shared
   Fortune and Combined Effort), an opposed roll (shove, arm wrestling, and
   the catch, which today is a one-off comparison inside the table), and a
   wall-clock countdown. Each is built by the game that brings it; this is a
   list, not a question.
5. **A fight at a table (R32).** Settled for now as a call-off of the whole
   hand. Open on purpose: a steal in the confusion, other refunds, and a
   player choosing to leave rather than being pulled.
