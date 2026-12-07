# One door, sets of words — the NPC machine

## Shape

```mermaid
flowchart LR
    subgraph Senders[Senders: each owns its words]
        World[The world]
        Table[A game table]
        Later[Later: a shop, the world's own list]
    end

    subgraph Creature[The creature]
        View[One view of what he knows and notices]
        subgraph Mind[His machine: mind/machine, mind/behavior]
            Step[Step: transitions fire, state may change]
            List[The firing step picks one of his lists]
            Pick[Weighted pick of one row]
        end
    end

    World -->|a moment: who it is about, what he is handed to notice| Step
    Table -->|a moment| Step
    Later -->|a moment| Step
    View --> Step
    View --> Pick
    Step --> List --> Pick
    Pick -.->|is this row open now? what kind is it for mood?| Senders
    Pick -->|the row's answer, carried unread| Back[Back to the sender that landed the moment]
    Back --> Carry[The sender carries it out by its own rules: its die, who is told, time it costs, what no answer means]

    Side[The table's side door that answers without a step]:::gone
    Named[A state names its play list]:::gone
    Keyed[Word legality keyed by hard-coded list names]:::gone
    Dice[A dice move typed into the generic row]:::gone
    TwoFacts[Two fact doors, one per kind of asker]:::gone
    classDef gone stroke-dasharray: 5 5,color:#999
```

Something a sender owns lands on a creature as a moment. His machine steps, as
it does for anything that lands on him, and the step that fires may pick one
row from one of his lists. The row's answer goes back to the sender that
landed the moment, and the sender carries it out by its own rules. The
machine never reads the answer and knows no rule of any game. The creature
has one view of what he knows and notices, whichever sender lands the moment.
The dashed boxes are the doors and copies this design retires.

The names of a table's moments, notices and answers in this doc are
placeholders. The table names its words when it is built.

## Law

### The door

- A sender lands a moment on a creature. His machine steps: transitions fire
  and his state may change. The firing step may pick one row from one of his
  lists.
- The picked row's answer goes back to the sender that landed the moment, and
  to no other.
- One landing yields at most one answer, to one sender.
- A moment says who it is about. A creature's steps and rows can both test
  what he has noted about that one.

### The sender

- A sender owns its words: its moments, what it hands the creature to notice
  (numbers, and who a moment is about), the answers it understands, whether
  an answer is legal, and how each reads in words.
- A sender owns the die it rolls with, who is told of a pick, what a pick
  costs in time, what "no answer" means, and carrying the answer out.
- Who is told of anything a landing writes, a state change included, is the
  sender's.
- A sender never knows how the creature chose. It receives an answer, or no
  answer.
- A sender answers two questions about a candidate row when the machine asks:
  is this row open now, and what kind is it for mood weighting.
- Any moment may pick. Whether a pick is carried out is the sender's call, by
  its own rules. Selection is not execution (toolkit ADR-0049).
- A pick on a moment whose sender will not carry it out is refused when the
  site is checked, never dropped at run time.

### The machine

- His machine owns his state, which steps fire, which list a step picks, and
  the weighted pick of one row.
- The machine reads no answer and knows no rule of any game. It carries an
  answer as data; only the module that writes an answer reads it.
- No sender's word enters the generic module. A dice-shaped answer typed into
  the generic row is replaced by an answer the machine does not read.
- `play` is not one of the world's acts. It leaves the generic row with the
  table's side door.

### The creature's view

- The creature has one view of what he knows and notices. Every sender's
  moment is read against that same view, for a driven turn, a spoken verdict
  and a table hand alike (encounter-answers R1).
- What a sender hands him to notice is added to the moment; it does not
  replace or narrow his own view.

### Lists and words

- A list of rows states which sender's answers it holds. A list that states
  none is the world's.
- The words on a stated list's rows are that sender's own; a row's weight and
  its conditions stay shared by every sender.
- A step that picks a list on a moment of another sender than the one the
  list states is refused when the site is checked.
- A bundle of rows may state whose words it holds on its own, so a style can
  be checked and read before it is placed.
- Validation, the full and folded read-back, the studio editor and the run
  view take a row's words from that list's sender, never from the list's name.
- A sender supplies the words for its answers in full and folded form. The
  machine cannot explain an answer, so a sender without wording is incomplete.

### The table as a sender

- The table referees and rolls for every seat, records turns, and tells each
  person what they could see.
- An NPC in a seat is told what a player in that seat would be told. Each
  telling to an NPC is a moment that lands on him.
- A style of play is a bundle of rows placed on the NPC, as fighting
  behaviours are. The game holds rules only; it carries no ways of playing.
- His machine is his style: how he plays is his state, and each NPC's machine
  is his own.
- A hand moment wakes his machine, and the step that fires picks the list. No
  state names a list for a sender.
- Moments named so far (placeholders): a hand is dealt; his roll is shown to
  him; he caught someone; someone sat down.
- Notices named so far (placeholders): the count showing of each face, dice
  left, turns left, which roll, kept, the pot, the stake.
- Answers named so far (placeholders): keep (his best N, every die at the best
  K scores, or these faces), turn a die, watch.

### What stays

- The world is a sender. Its own acts (hold, attack, flee, toward, dash, away,
  search, activate, say, fact) stay typed fields of the generic row, declared
  as the world's set, so every reader treats them as it treats any sender's
  words.
- The world keeps its own rule about which of its moments make him act: time,
  turn, seen, barred and approached may act; heard, topic and fact only step
  him.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | One door: a sender lands a moment, his machine steps and the firing step may pick one row from one of his lists, the answer goes back to the sender, the sender carries it out by its own rules (rpg-project#851 rulings 22 and 23) | KirkDiggler | 2026-12-06 |
| R2 | settled | Who owns what: the sender owns its words, die, telling, time, the meaning of no answer and carrying out; the machine owns state, steps, the list a step picks and the weighted pick, reads no answer, and asks the sender whether a row is open now and what kind it is for mood (rpg-project#851 ruling 23). Within this scope: who is told of anything a landing writes, a state change included, is the sender's (the lead's reading of R2 under ruling 24's agreement to the design, recorded on rpg-project#1584 for the operator to overturn) | KirkDiggler | 2026-12-06 |
| R3 | settled | The creature has one view of what he knows and notices, the same whichever sender asks; this carries encounter-answers R1 onto every sender (rpg-project#851 ruling 23) | KirkDiggler | 2026-12-06 |
| R4 | settled | A list says which sender's answers it holds; validation, read-back, the editor and the run view take a row's words from that sender (rpg-project#851 ruling 23) | KirkDiggler | 2026-12-06 |
| R5 | settled | Picking is not acting: any moment may pick, the sender decides whether a pick is carried out, the world keeps its own rule for which of its moments act, and a pick no sender will carry out is refused when the site is checked (rpg-project#851 ruling 23; toolkit ADR-0049) | KirkDiggler | 2026-12-06 |
| R6 | settled | The answer is opaque to the machine; no new sender's word enters the generic module; `behavior.Move` (rpg-toolkit#2831) is to be replaced by the door; rpg-toolkit#2832 and #2833 are evidence, to be rebuilt on the door (rpg-project#851 rulings 22 and 23) | KirkDiggler | 2026-12-06 |
| R7 | settled | The world's own acts stay typed fields of the generic row, declared as the world's set (rpg-project#851 ruling 23) | KirkDiggler | 2026-12-06 |
| R8 | settled | A style is a bundle of rows on the NPC; the game holds rules only; the table referees, rolls for every seat and tells each person what they could see; an NPC's roll wakes his own machine (rpg-project#851 ruling 21) | KirkDiggler | 2026-12-05 |
| R9 | settled | An NPC's machine is his style; each NPC's machine is his own (rpg-project#851 ruling 20) | KirkDiggler | 2026-12-05 |
| R10 | settled | The stakes and his dice are handed to his machine as numbers he notices (rpg-project#851 ruling 19, widened by ruling 21) | KirkDiggler | 2026-12-05 |
| R11 | settled | A moment says who it is about; his rows and steps can test what he has noted about that one; an NPC in a seat is told what a player in that seat would be told, each telling a moment (rpg-project#851 ruling 23, from the caught-cheater case) | KirkDiggler | 2026-12-06 |
| R12 | superseded | Ways of playing on the game: a way carries its own table conditions and his machine picks between ways (rpg-project#851 ruling 17). Replaced by R8 when the operator placed style on the NPC as a bundle, as combat styles are placed | KirkDiggler | 2026-12-04 |
| R13 | superseded | A state names its play list, and the table's side door answers from that list without a step (rpg-project#851 ruling 20's first build, encounter v0.324.0). Replaced by R1 and R8: the roll wakes the machine and the firing step picks the list | KirkDiggler | 2026-12-05 |
| R14 | deferred-until-sorting-is-built | Sorting: a creature's own taste for what counts as "a friend" or "a good roll", arriving as one more thing he notices; room is left for it (rpg-project#851 ruling 22) | KirkDiggler | 2026-12-06 |
| R15 | deferred-until-its-own-story | The world's list of words, a player achievement store, and pieces shared across worlds are a story of their own (rpg-project#851 ruling 22) | KirkDiggler | 2026-12-06 |
| R16 | open | A line said to a creature: a sender through the door, or the conversation road as it stands (Open 1) | — | — |
| R17 | open | Moving the world's acts out of the generic row (Open 2) | — | — |
| R18 | open | Whether a hand at a table takes world time (Open 3) | — | — |
| R19 | open | One landing, one answer: how he both makes a table move and says something to the room (Open 4) | — | — |
| R20 | open | The two machines, and whether a status being given lands as a moment (Open 5) | — | — |
| R21 | open | One condition language for steps and rows (Open 6) | — | — |
| R22 | open | The engine serving row words to the studio (Open 7) | — | — |
| R23 | open | What a seat can answer to a catch (Open 8) | — | — |
| R24 | settled | The `play` row word is not one of the world's acts; it leaves the generic row with the table's side door (rpg-project#851 ruling 24) | KirkDiggler | 2026-12-06 |
| R25 | settled | A list states its sender; a plain list is the world's; a mismatch between a list's stated sender and the moment of a step that picks it is refused; a bundle may state whose words it holds. The opening position ("explicit is the best way to open"), spellings placeholders. Not taken: the engine working out a list's sender from the steps that pick it (rpg-project#851 ruling 25) | KirkDiggler | 2026-12-07 |

## Open

1. **A line said to a creature (R16).** Either a line becomes a sender
   through the door, or it stays as the conversation road leaves it: the
   success and failure rows live on the line, and the speaker's routine only
   hears it. To be brought on its own (rpg-project#851 ruling 23).
2. **The world's acts out of the generic row (R17).** They stay (R7). Moving
   them out is for the day a second rulebook needs acting in the world to mean
   something different.
3. **A hand and world time (R18).** Whether a hand at a table takes world
   time. Left out on purpose by rpg-project#851 ruling 21.
4. **One landing, one answer (R19).** How a creature both makes a table move
   and says something to the room, when one landing yields one answer to one
   sender.
5. **Two machines and a given status (R20).** The effect machine and the NPC
   machine are ruled to stay two (rpg-project#1131, 2026-11-24). How that
   ruling meets the door, and whether a status being given to a creature may
   land on him as a moment, is not settled.
6. **One condition language (R21).** A step's guard and a row's condition
   read what he knows in two vocabularies. The direction, one language for
   both, is agreed; the language is not designed.
7. **Row words served to the studio (R22).** No call serves the row
   vocabulary to the studio, and the studio's copy is kept by hand
   (rpg-dnd5e-web#1557). The direction, the engine serves the words, is
   agreed; how is not designed.
8. **What a seat answers to a catch (R23).** The answers a seat can give when
   he catches someone are not named.
