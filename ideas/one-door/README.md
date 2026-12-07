# One door, sets of words

[The NPC machine: one door, sets of words (rpg-project#1583)](https://github.com/KirkDiggler/rpg-project/issues/1583) gives a creature
one way to be asked anything: a sender lands a moment on him, his machine steps
and may pick a row, and the row's answer goes back to the sender. It reuses the
machine (`mind/machine`), the composer and weighted pick (`mind/behavior`), the
existing telling and noting, and the world's own acts as they are. It does not
introduce a second machine, a game-shaped word in the generic module, or a
side door per sender. [The design](design.md) states R1–R27; the rulings
behind it are on [rpg-project#851](https://github.com/KirkDiggler/rpg-project/issues/851).
The table's moments, notices and answers are named in the design's "The table
as a sender".

## Component shape

```mermaid
flowchart TB
  subgraph Senders[Senders]
    W[The world: encounter]
    T[A game table: tableplay's words, through the session's adapter]
  end
  subgraph Enc[Encounter]
    V[The creature's one view: facts he knows and notices]
  end
  subgraph Mind[mind/machine + mind/behavior]
    S[Step: guards read the moment and his view; state may change]
    L[The firing step names one of his lists]
    P[Weighted pick of one row]
  end
  subgraph Readers[Readers of words]
    C[Site check: validation]
    R[Read-back, full and folded]
    E[Studio editor]
    U[Run view]
  end
  W -->|moment: kind, who it is about, notices| S
  T -->|moment| S
  V --> S
  V --> P
  S --> L --> P
  P -->|row open now? kind for mood?| W
  P -->|row open now? kind for mood?| T
  P -->|answer, unread| W
  P -->|answer, unread| T
  W -->|world's words| Readers
  T -->|table's words| Readers
```

Forward, a moment flows from a sender into the machine and a row comes out.
Back, the answer returns to the sender that landed the moment, and each
reader asks the list's sender what its rows say.

## Ownership and contracts

| Component | Owns | Input → output |
|---|---|---|
| A sender (the world, and a game table) | Its moments, its notices, its answer set and which answers are legal, the words for each answer, the die, who is told, the time a pick costs, what no answer means, carrying the answer out | A happening in its own rules → a moment landed on one creature; an answer or no answer → its own effects and tellings |
| `mind/machine` | His state, which transitions fire | A moment and his view → a step: state changes, and at most one named list |
| `mind/behavior` (composer and pick) | The weighted pick of one row from the named list | The list's rows, his view, the sender's die, the sender's two answers per row → one row, or none |
| The creature's view (encounter) | What he knows and notices, one projection for every sender | His holdings and the moment's notices → the facts his guards and rows read |
| A list of rows | Which sender's answers it holds | Authored rows → rows the site check judges by that sender's rules |
| Readers: site check, read-back, editor, run view | Showing and judging rows | A list and its sender → each row's words, full and folded, and its refusals. The studio editor's row words are still a hand copy (Open 7) |
| The session | Building the table's sender from the site's compiled game tables, at load, launch and restore; a words-only sender for serving vocabulary with no site | Compiled game tables → senders; a table's telling → a landing on each NPC seat |

**The refusals:**

- The machine does not read an answer, and does not hold a rule of any game.
  A game word in `mind/*` is the wrong placement, whatever the game (R6).
- A sender does not reach into the machine to learn how he chose. It gets a
  row's answer or no answer (R2).
- A sender does not build its own view of the creature. Its notices are added
  to the moment; what he knows comes from the one view (R3).
- A reader does not decide a row's words from the list's name. It asks the
  list's sender (R4).
- The table does not carry ways of playing. A style is a bundle of rows on the
  NPC (R8, R12).
- No state names a list for a sender. The step that fires picks the list (R1,
  R13).
- A pick on a moment its sender will not carry out does not survive the site
  check; it is never quietly dropped at run time (R5).

## Walk one thing through: the caught cheater

A player turns a die at a dice table. A guard in another seat is watching.

1. **The table sees a die turned, and a seat catches it.** How the table
   decides a catch is the table's own rule and is not part of the machine.
2. **The table lands `caught` on the watching guard, naming her.** The moment
   carries who it is about. `caught` only steps him: what a seat can answer to
   a catch is not named (Open 8), so a step that picks on it is refused when
   the site is checked.
3. **His machine steps.** His state changes (from calm to wary, say) on the
   `caught` moment itself, not on a note. The guard who beat the cheat also
   holds the table's caught topic about her, by sight; a state entered on
   `caught` may note her as a cheat for him too (`give` about the one named).
4. **The table tells each seat what it could see.** Each NPC seat's telling is
   a moment on that NPC. The table's landings have no audience, so his state
   change is written to the record only.
5. **Next deal.** `dealt` lands on the guard. The step that fires picks his
   list that states the table, and a row that holds because of his state
   answers `watch`. `dealt` names nobody; a row tests what he noted about the
   one a moment names on a moment that names someone and picks.
6. **The answer, a table word, goes back to the table.** The machine carries
   it unread. The table carries it out by its own rules, with its own die.
7. **Someone tells another guard.** Any carrier that gives a topic can tell
   him: a creature who knows it, or a line said to him that gives the topic
   about her (even her own). The listener notes it about her.
8. **She sits down at another table.** `sat` lands on the guards of the
   table she sits at, naming her, and on no other table's. A step guarded by
   `noted:` about the one named moves him to wary; at that table's next
   `dealt` his rows watch. A guard who was told nothing is not moved.

The thread that survives every hop is her identity: the table names her on
the moment, the creature's view holds what he noted about her, and his rows
test it. The table's words (the answer, its telling) never pass through the
machine as anything but data. Carrying what he noted across encounters is the
out-of-scope story (R15).

## Separations that look like one thing

| Query | Source of truth |
|---|---|
| Did he pick a row? | His machine (step and weighted pick) |
| Is the pick carried out? | The sender that landed the moment, by its own rules |
| What did this sender hand him to notice? | The moment |
| What does he know? | The creature's one view, the same for every sender |

**Picking is not acting.** An implementation that executes every pick inside
the machine, or that refuses to let a moment pick because it is not a turn,
merges the two; the world's rule of which moments act is the world's policy,
not the machine's (R5).

**A sender's notices are not his view.** An implementation that builds a
second fact door per sender lets the same row read true for one asker and
false for another; a table hand and a driven turn must see the same creature
(R3).

The world's journal of what happened and a player's receipts are separate
things; the receipts store is out of scope (R15).

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| Every sender comes through one door (R1) | One way to step, pick and explain a creature, whoever asks | A new sender pays a small contract every time: moments, notices, answers, words, the two row questions | A side door per sender, built in an afternoon |
| The answer is opaque to the machine (R6) | No game's word enters `mind/*`; a new game adds no machine code | The machine cannot explain an answer, so a sender's wording is required (the sender pays) | A typed answer per game in the generic row (`behavior.Move`) |
| The world's acts stay typed (R7) | The gate guards and the castle keep working as they are | The generic row holds one sender's words as typed fields, declared as the world's set | Moving every act out first, which puts the gate guards at risk |
| One view of what he knows (R3) | A row means the same thing whoever asks | Table and verdict rows start seeing what a driven turn sees; a row that held under one door can change (the author pays in a re-read) | Keeping a separate fact door per asker |
| One landing, one answer, to one sender (R1) | The sender that asked is the one that carries it out | He cannot both play and speak to the room from one landing (Open 4) | Several answers to several senders from one landing |
| Each sender owns its die (R2) | Every roll belongs to the rules that use it | Saved runs replay differently once each sender owns its die (the record pays) | One die for every pick |

## Edges

- It does not settle how a row names its cheat (Open 9; R26 rules that it
  does).
- It does not decide whether a line said to a creature is a sender (Open 1),
  whether a hand takes world time (Open 3), or what a seat answers to a catch
  (Open 8).
- It does not move the world's acts (Open 2). `play` is not one of them and
  not a field of the generic row (R24).
- It does not design sorting (R14) or carry anything across worlds (R15).
- It does not change the effect machine (Open 5).
- It leaves the two condition vocabularies as they are until one language is
  designed (Open 6), and the studio's word list as a hand copy until the engine
  serves words (Open 7).

## Where a change lands

- **A new sender (a shop, say).** The sender's module supplies: its moments,
  each saying who it is about; what it hands him to notice; its answer set and
  which answers are legal; each answer's words, full and folded; the two row
  questions (open now, kind for mood); its die; who is told; what a pick costs
  in time; what no answer means; for each moment, whether it picks, whether it
  names who it is about, and whether his step stands with no answer; and
  carrying the answer out. Its moment words must not collide with another
  sender's. The session builds it from what the site compiled. Lists that hold
  its answers say so. Nothing changes in `mind/*`, and the readers gain no code
  of their own for it.
- **A new table answer (a new way to keep).** The table's module alone: the
  answer, its legality, its words, and carrying it out. The machine and the
  readers are untouched.
- **A new thing he can know (how a creature sorts friends, R14).** The
  creature's view gains one more thing he notices; every sender's moment sees
  it at once.

## Source map

Where each piece lives. Toolkit paths are on rpg-toolkit `main`; `enc/` is
`rulebooks/dnd5e/encounter/`.

| Concern | Path |
|---|---|
| The machine: host supplies the vocabulary, Step returns a value | `mind/machine/doc.go` |
| The generic row; a sender's answer carried unread (`Host`) | `mind/behavior/answer.go` |
| The sender's row judge (open now, kind for mood) | `mind/behavior/judge.go` |
| Decide and Observe; no-row meaning switch | `mind/behavior/composer.go` |
| The sender contract, the world as a sender, registration | `enc/sender.go`; words checked at bind `enc/sender_words.go` |
| The door every moment goes through | `enc/moment.go` (`landMoment`) |
| `Land`: a sender's moment, its refusals, its trace | `enc/land.go` |
| The world's moments, which pick | `enc/machinewords.go` |
| One view of what he knows | `enc/facts.go` (`viewFacts`) |
| A list's rows written to the record once | `enc/tablebeat.go` |
| Retired words and their sentences | `enc/retired.go`; dialect `enc/dungeonspec/retired_words.go`; row refusal `enc/answer.go` (`validateRowFor`) |
| Lists stating their sender in the dialect | `enc/dungeonspec/rowlist.go` |
| Read-back of row words | `enc/dungeonspec/readback/routinewords.go`, `shortwords.go` |
| The table's words: moments, notices, answers, legality | `rulebooks/dnd5e/tableplay/moments.go`, `answer.go`, `words.go` |
| The table as a sender; words-only sender for serving | `rulebooks/dnd5e/session/senders.go` |
| The table telling NPC seats | `rulebooks/dnd5e/session/table_teller.go`, `table_move.go` |
| The API's one place for senders (load, read-back, served words) | rpg-api `internal/sessionworld/senders.go` |
| The studio's hand copy of row words | rpg-dnd5e-web `src/concepts/world-building/answerVocabulary.ts` |
| The run view: landings, the whole list with the picked row marked | rpg-dnd5e-web `src/concepts/encounter-studio/MachinePicks.tsx`, `ListRows.tsx`, `answeredRow.ts` |
