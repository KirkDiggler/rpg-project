# The base game and the pieces kit

[Mini games are built from a base game, on the same system as combat (rpg-project#1605)](https://github.com/KirkDiggler/rpg-project/issues/1605)
replaces the dice table's private machinery with two rulebook-free leaves: a
**base game** (who is playing, steps, moves offered, scores, end, winner, tie)
and a **pieces kit** (pieces with a face and a value, sources, places and who
sees them, piece verbs, combining). They reuse what combat already has: a
`play/clock` for whose go, grants for moves, the paying door for costs,
statuses for rules that listen while a move resolves, the rulebook for a
character's roll, `play/record` for the story, and the one door for NPCs
([one-door](../one-door/design.md)). They introduce no second turn order, no
second way to pay, no second way to ask an NPC, and no game written as its own
code. [The design](design.md) states R1–R26; the four games written in one
shape are in [lineup.md](lineup.md); the slices that build it are in
[plan.md](plan.md). The author writes the game as data (R12), and the module
homes below are the lead's call (R22).

## Component shape

```mermaid
flowchart TB
  subgraph Web[rpg-dnd5e-web]
    UI[Table panel: renders the game and the moves offered]
  end
  subgraph API[rpg-api]
    H[TableMove / ListTables handlers, tableconv]
  end
  subgraph Session[rulebooks/dnd5e/session]
    M[Manager.TableMove: binds the member and the server's time, loads the run, saves]
    Land[encounter.Land: the one door for NPCs]
  end
  subgraph Comp[The dnd5e game composition, today rulebooks/dnd5e/tableplay]
    C[Game in progress: carries between the leaves, the door and the sender]
    S[The game's sender: moments, notices, answers]
  end
  subgraph Rules[rulebooks/dnd5e]
    G[Grants: a seat grants the game's moves]
    D[resolution: the paying door, a skill roll, a save]
    St[Statuses: watching, at the table]
    Sh[Sheets: coin, hit points]
  end
  subgraph Leaves[play/*]
    B[play/game: the base game]
    K[play/pieces: the kit]
    Ck[play/clock: Turn]
    R[play/record]
  end
  UI -->|intent: a move's name and its picks| H --> M --> C
  C --> G --> D
  D --> St
  D --> Sh
  C -->|whose go| Ck
  C -->|apply the paid move| B
  C -->|piece verbs| K
  B -->|milestones, scores, winner| C
  K -->|pieces moved, what each viewer sees| C
  C --> S -->|moment| Land
  Land -->|answer, unread| S
  C -->|steps with their audience| M --> R
  M -->|the game as this viewer sees it| H -->|GameTable| UI
```

Forward, a player's intent becomes a granted move, the door charges it, and
the leaves apply it. Back, the leaves hand values to the composition, which
builds each viewer's view and tells each NPC seat through the one door. An
NPC's answer comes back as the same move a player would send.

## Ownership and contracts

| Component | Owns | Input → output |
|---|---|---|
| `play/game` | The base half of an authored game's definition (steps in the closed words, each `turns` or `round` step's moves, `when` tests, uses and ask keys, scores, winner and tie rules) and a game in progress (the hand, where it is in the steps, scores, who is still in, whose go is over, an open ask) | `Check(definition)` → refused by name outside the closed words; `Next()` → what it waits on (a payment, a setup, moves, an ask, counts, totals, the next hand) as a value; `Offered`, `Apply`, `Answer(key, plain result)`, `Advance(counts)`, `Paid`, `SetUp`, `Settle(totals)`, `NextHand` → milestones and the next wait; `ToData`/`Load` (R27, R28) |
| `play/pieces` | The kit half: pieces (face, value, marks), sources, places with a seeing rule and a shown-after time, the piece verbs, combining | `Roll`, `Move`, `Turn`, `Reveal` with faces and the time handed in → milestones; `ViewFor(viewer)` → only what that viewer's places show; `Sum(player, place)` → a total. Deal, draw, patterns and best subset wait for the game that brings them |
| `play/clock` | Whose go, rounds, membership | `SetOrder`, `End`, `Transfer` → milestones (unchanged) |
| The game composition (`tableplay`) | Holding one game in progress, its clock and its places together; joining each move's name to its piece verbs; turning an ask key into the rulebook's roll through its `Checker`; seat eligibility (who can pay the stake, who cannot act); building each step's audience and view; the moves each seat may make now | A seat's move or an NPC's answer → the door, then the leaves → `Steps`, the new data, payouts as values |
| The game's sender (today `tableplay` words) | Its moments, notices and answers, their legality and words (one-door R2) | A step → a moment on each NPC seat; an answer → a move |
| Grants (rulebook) | Which moves taking part gives a creature, beside `character.GrantedAbility` and `monster.GrantedAbility` | A seat and the game in progress → the move's description and its cost, naming the game's pools |
| `resolution` (the door) | Charging a move's cost, coin included, with the game in progress as a second budget; `RollSkill`, `NewSave`, `NewStrike` for a character's roll | A cost and a payer → paid or refused before anything changes; an ask → a plain total or outcome |
| Statuses (rulebook) | A rule that listens while a move resolves: "watching" puts the same seat's palm roll at disadvantage | A move resolving on the chain → a modifier with its source |
| Sheets (`character`, `monster`) | Coin, in copper, answered as a keyed pool the door charges (R18, the lead's call); a guard's purse lives on his sheet | A pool key → coins left; a spend → the wallet lowered |
| `session` | Binding the member and the server's time, the run's dice, saving the run, the record's audience | `TableMoveInput` → the game as this viewer sees it, and what was saved and told |
| rpg-api | Orchestrating by key, the one conversion to protos | `TableMoveRequest` → `TableMoveResponse` |
| rpg-dnd5e-web | Rendering the game and the moves offered | `GameTable` → the screen; a click → a move's name and picks |

**The refusals:**

- `play/game` does not roll, does not know a die, coin, a skill or an NPC,
  and does not hold a clock. Whose go arrives as an input (R2, R22). It
  imports nothing from the rulebook; a roll it needs is an opaque key it
  waits on, and the plain result comes back to it (R24).
- The site check does not let a word outside the closed list through, and
  never drops one: it refuses it by name (R12, R20).
- `play/pieces` does not decide whose go it is, what a move costs, or who
  wins. It moves pieces when told and says what each viewer may see (R3, R5).
- A place does not widen for a viewer who asks. A view is built from the
  place's rule for that viewer; the whole truth is the author's read and the
  record's, never a seat's (R3).
- The composition does not move a piece except by a piece verb, and does not
  keep a turn order beside the clock (R1, R5).
- The composition does not charge a cost itself. Every move, a free one
  included, goes through the door (R1, R6).
- The sender does not decide how an NPC plays. It lands a moment and carries
  out the answer as the move a player would make (R1; one-door R1, R2).
- The door does not know a game. It charges a price and runs a rulebook ask;
  the game's pools reach it as a second budget (R6).
- The web does not decide which moves are open, which face scores what, or
  who won. It renders what the server sends (R11).

## Walk one thing through: a die kept in Lady's Favor

Ana and a guard sit at the mess hall table. It is Ana's go.

1. **The author's die.** The site's game states six faces, each with its
   value: "1"→1, "2"→2, "3"→0, "4"→4, "5"→5, "6"→6 (R4). Compiled, the die is
   a source in the game's definition; its faces travel as data, never looked
   up by name at run time.
2. **Whose go.** The game's `Turn` clock, held by the composition, says Ana is
   active. The base game is handed that and offers her `roll`: her cup and
   showing places are empty and her unrolled place holds five pieces.
3. **Ana's intent.** The web sends `roll` with no numbers. The session binds
   her as the member and stamps the server's time; a time from the client is
   never read (R11).
4. **The door.** Her seat grants `roll`. It costs nothing, so the door is
   passed with a nil cost: a free action, charged nothing, refused nothing.
5. **The piece verb.** The kit rolls the five pieces into her cup with faces
   drawn from the run's dice, handed in. A piece is now `{face: "3", value: 0}`;
   the face is the identity that survives every later hop, and the value is
   read off the die's definition, never computed.
6. **Who sees it.** The cup's rule shows faces to its owner only. Ana's view
   holds five faces; every other seat's view holds "a cup is down"; the
   record holds the whole truth with an audience of Ana alone.
7. **Show and keep.** After the beat (R17), `show` reveals the cup into
   showing, seen by everyone. Ana keeps the "3" and the "1": `move` takes the
   two picks into kept and returns the rest to unrolled. Combining adds the
   values in kept: 0 + 1 = 1. Her turn is not over: `turns` ends it only when
   kept holds five.
8. **To the guard.** When Ana is done, the clock passes the go to the guard.
   The composition lands `table-turn`, then after his roll `rolled`, on him
   through the one door, with the notices `showing.3`, `kept`, `dice_left`
   and the rest (one-door "The table as a sender"). His machine picks a row;
   its answer (`keep: best_scores 2`) comes back unread and is carried out as
   the same `keep` move Ana made, through the same door, with the same piece
   verbs.
9. **Settle.** When every seat still in holds five kept, the base game's end
   test holds and the game waits on the totals. The winner rule reads each seat's combined total, lowest wins;
   a tie splits the pot and what does not divide stays in it for the next
   hand (R28). The payout leaves as
   values; the host moves the coins (R19).
10. **To the screen.** The session builds the game as each viewer sees it;
    rpg-api converts it once to `GameTable` (`TableHandSeat.kept` as faces,
    `total` as the server computed it); the web draws the dice and the total.
    It does not add the values.

The thread that survives is the face. The value is stated once, on the
die's definition; the total is derived by combining, in the toolkit, and
nowhere else. What a viewer sees is derived per viewer at every hop and never
stored as a second truth.

## Separations that look like one thing

| Query | Source of truth |
|---|---|
| How many palm uses Ana has left this hand | A score of the game in progress (R5, R6) |
| What a move costs Ana | The door, charging her sheet or the game's pools (R6) |
| What a die shows | A piece in a place (R3, R7) |
| What Ana's Perception roll was | The rulebook, asked by the game; the total is kept as a score (R7) |
| Who wins a game | The base game's winner rule over combined scores (R2) |
| Who wins a fight | The encounter: a fight ends by a decision or by defeat it notices; hit points are on the sheet (R8) |
| The pieces and where they sit | The kit (R3) |
| The order of steps and whose go | The base game and the clock (R1, R2) |
| Lady's Favor as authored | The game's definition (R6) |
| This hand of Lady's Favor | The game in progress (R6) |

**A score is not a payment.** An implementation that keeps the stake as a
score on the player, or charges palm uses off the sheet, gives one number two
owners; a game reloaded mid-hand then disagrees with the wallet. Payment is
the door's; what it buys is the game's score.

**A game's die is not a character's roll.** An implementation that rolls a
Perception check as a piece, or a game's die through the rulebook's d20
chain, lets a status that listens to a character's rolls change a gambling
die, and takes the game's dice out of the place rules that hide them.

**A game is not a fight.** An implementation that runs a food fight as a
game with hit points, or puts a game's end test in the encounter's dissolve,
gives one end two owners. They share the clock, the door, statuses and
grants; they do not share an outcome.

**The base is not the kit.** An implementation that puts a cup in the base
game makes every game without pieces carry one, and one that puts turn order
in the kit gives a deck two clocks.

**A definition is not a game in progress.** An implementation that writes
palm uses back onto the game's definition makes every table share one count,
the mistake ADR-0048 rules out for an item's uses.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| The author writes the game as data, never as code (R1, R12) | A new game adds data, a kit component or a rulebook ask, never a new engine | The author writes every piece, place, step and move; each game the closed words cannot hold waits for a named tool (the author and the kit pay) | A custom package per game, as the dice table is today; a named built-in game with only its numbers set |
| Two layers, pieces outside the base (R2, R3) | Half the keep's games carry no pieces they do not use | Two leaves to join; the composition carries between them (R22) | Pieces in the base game |
| Whose go is the game's turn clock, beside the world's (R1, R31) | A seated creature still hears the world: events and what he learns land from both clocks | Two clocks hold one creature, amending the clock's one-clock rule (rpg-toolkit#2881); an NPC is let go of a hand by being asked, and a player's seat in a fight is still open (design Open 5) | Leaving the world's clock while seated (R13, superseded); the table's own active index |
| Every move through the door, free ones included (R1, R6) | A player's and an NPC's move are one path; costs, statuses and grants apply alike | The door charges coin as a keyed pool on the payer's sheet (R18) and takes the game's pools as a second budget; each paid move is a call to the door | A free side path for moves with no cost |
| Every face states its value (R4) | No game reads a default; a card and a die are the same shape | An author writes six values for a d6; an ace needs a second value or a pattern that says so | Faces that score their pip count unless told |
| A cheat is a defined move from piece verbs (R5) | A new cheat is data; the web keys on a move, not on `kind: turn` | Every move needs verbs written out; the web stops keying on `kind: turn`; a row's words for it wait on R26 | A cheat named by a bare kind |
| Step words are a closed list the site check enforces (R20) | No author writes a program; the studio can show every rule | Arithmetic and comparisons become named components; each new one is a toolkit change | An expression language in the site |
| The game's moments are its own words (R23) | Every NPC row written for the table stands | Each game declares its moments | Generic moments the base game invents |
| The game imports nothing from the rulebook (R24) | A game runs in any rulebook; a roll is a key and a number | Every roll a move needs is a round trip through the composition | The game calling the rulebook's checker itself |

## Edges

- It does not build Hold'em, the drinking contest or the food fight; they are
  written on paper in [lineup.md](lineup.md) (R9).
- It does not decide whether a puzzle shares the base game (R15).
- It does not build simultaneous rounds, a ballot, a group roll, an opposed
  roll or a wall-clock countdown (R16); the roll beat is carried because
  Lady's Favor has it, as a rule of a place (R17).
- Only the pot leaves Lady's Favor (R19); titles, remembered failures and
  statuses wait for the game that brings them.
- It does not settle the spelling of an author's words (R25) or of a row's
  words for a cheat (R26).
- It does not choose a target for a thrown pie; targets are the world's.
- It does not move a game's state off one server's memory; that shortcut
  stands until release (R11).

## Where a change lands

- **The drinking contest.** `play/game` gains nothing if a `round` can run on
  the clock; the composition asks the rulebook for a save (`NewSave`, which
  imposes nothing) per move. Rounds where everyone acts at once land in
  `play/clock` as a new clock kind, which is the finding: the first
  saving-throw game touches the clock.
- **A new cheat (loaded dice).** A move written from piece verbs in the
  game's definition, a status if it changes a roll, and its words in the
  game's sender. No leaf changes.
- **Hold'em's hand ranks.** A named pattern list in `play/pieces`'
  combining. The base game and the composition do not change; a face with
  two values (the ace) is a kit decision (R4 holds).
- **A new NPC answer at a table.** The game's sender alone (one-door
  "Where a change lands").

## Source map

Toolkit paths are on rpg-toolkit `main`; `tp/` is
`rulebooks/dnd5e/tableplay/`, `ses/` is `rulebooks/dnd5e/session/`.

| Concern | Path |
|---|---|
| Today's game in progress: seats, button, kept, pot, settle | `play/tablegame/table.go`, `hand.go`, `pot.go`, `data.go` (`Rules`, `Table`) |
| Today's composition: stakes, guards, cup, watch, palm | `tp/moves.go` (`Deal`, `Roll`, `Keep`, `Show`), `tp/watch.go` (`Watch`, `Turn`, `compare`), `tp/guard.go` (`playOn`) |
| What each viewer sees | `tp/view.go` (`ViewFor`, `ViewOf`, `buildView`) |
| The table as a sender | `tp/tell.go`, `tp/teller.go`, `tp/moments.go`, `tp/answer.go`, `tp/words.go`; `ses/senders.go`, `ses/table_teller.go` |
| A character's roll for the table | `ses/table_checker.go`; `rulebooks/dnd5e/resolution/skill_roll.go` (`RollSkill`) |
| A move from a player, coins in and out | `ses/table_move.go` (`TableMove`, `tableWallets`, `applyWallets`) |
| The site's games and tables | `rulebooks/dnd5e/encounter/dungeonspec/game_tables.go`; `ses/launch.go` (`launchTables`, `gameOf`) |
| The clock | `play/clock/turn.go`, `tick.go`, `transfer.go`; how combat uses it: `rulebooks/dnd5e/encounter/clocks.go`, `dissolve.go` |
| The paying door | `rulebooks/dnd5e/resolution/cost.go` (`Cost`), `resolve.go` (`Input.Budget`); `rulebooks/dnd5e/combat/spend_profile.go`, `pool_source.go` |
| Grantors of moves today | `rulebooks/dnd5e/character/worn_items.go` (`GrantedAbility`), `rulebooks/dnd5e/monster/granted.go`; toolkit `docs/adr/0048-equipment-granted-abilities.md` |
| The new leaves | `play/game`, `play/pieces` (built by the plan's first slices; R22) |
| The wire | rpg-api-protos `dnd5e/api/session/v1alpha2/table.proto`, `act.proto`; `v1alpha1/service.proto` (`TableMove`, `ListTables`) |
| The API's one conversion | rpg-api `internal/handlers/dnd5e/session/tableconv/convert.go`, `v1alpha1/table_move.go` |
| The screen | rpg-dnd5e-web `src/components/session/tables/` (`TablePanel`, `tableState.ts`) |
</content>
</invoke>
