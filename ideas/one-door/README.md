# One door, sets of words

[The NPC machine: one door, sets of words (rpg-project#1583)](https://github.com/KirkDiggler/rpg-project/issues/1583) gives a creature
one way to be asked anything: a sender lands a moment on him, his machine steps
and may pick a row, and the row's answer goes back to the sender. It reuses the
machine (`mind/machine`), the composer and weighted pick (`mind/behavior`), the
existing telling and noting, and the world's own acts as they are. It does not
introduce a second machine, a game-shaped word in the generic module, or a
side door per sender. [The design](design.md) states R1–R24; the rulings
behind it are on [rpg-project#851](https://github.com/KirkDiggler/rpg-project/issues/851).
The names of a table's moments, notices and answers here are placeholders.

## Component shape

```mermaid
flowchart TB
  subgraph Senders[Senders]
    W[The world: encounter]
    T[A game table: the table's own module]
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
| A sender (the world today; a game table next) | Its moments, its notices, its answer set and which answers are legal, the words for each answer, the die, who is told, the time a pick costs, what no answer means, carrying the answer out | A happening in its own rules → a moment landed on one creature; an answer or no answer → its own effects and tellings |
| `mind/machine` | His state, which transitions fire | A moment and his view → a step: state changes, and at most one named list |
| `mind/behavior` (composer and pick) | The weighted pick of one row from the named list | The list's rows, his view, the sender's die, the sender's two answers per row → one row, or none |
| The creature's view (encounter) | What he knows and notices, one projection for every sender | His holdings and the moment's notices → the facts his guards and rows read |
| A list of rows | Which sender's answers it holds | Authored rows → rows the site check judges by that sender's rules |
| Readers: site check, read-back, editor, run view | Showing and judging rows | A list and its sender → each row's words, full and folded, and its refusals |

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
Each link is marked against today's code (pinned in the source map):
**exists**, **changes** or **new**.

1. **The table sees a die turned, and a seat catches it.** How the table
   decides a catch is the table's own rule and is not part of the machine.
   *New: the table as a sender.*
2. **The table lands "he caught her" on the watching guard, naming her.**
   The moment carries who it is about. Naming a subject on a moment exists for
   the world's beats, where a step's guard can test `noted:` about the one a
   beat names. *Changes: any sender's moment names its subject; the caught
   moment is new.*
3. **His machine steps.** His state may change (from calm to wary, say), and
   the firing step may pick a row from one of his lists. Stepping and the
   weighted pick exist. *Changes: a step may pick on a moment from any sender,
   and the list is judged by that sender's rules, not as `time`.*
4. **The row's answer, a table word, goes back to the table.** The machine
   carries it unread. On main no path hands a picked row back to the one who
   asked; a picked row is executed inside the world's turn. *New.*
5. **The table carries it out and tells each seat what it could see.** The
   table rolls with its own die and decides its own telling. Each NPC seat's
   telling is a moment on that NPC. *New.*
6. **Next deal.** "A hand is dealt" lands on the guard. His rows watch because
   of his state, or because of what he has noted about her. Picking a list by
   state exists. A row testing what he has noted about the one a moment names
   does not: today only a step's guard can. *New for rows (R11).*
7. **Someone who saw it tells someone.** A creature who saw the catch tells
   another, and the listener notes it about her. Telling and noting exist.
   *Exists.*
8. **She sits down at another table.** "She sat down" lands on that table's
   guard, naming her. His guard or row tests what he has noted about her: a
   cheat. *New moment; the noting it reads exists.*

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

- The design does not name the table's words; the ones here are placeholders.
- It does not decide whether a line said to a creature is a sender (Open 1),
  whether a hand takes world time (Open 3), or what a seat answers to a catch
  (Open 8).
- It does not move the world's acts (Open 2). `play` is not one of them; it
  leaves the generic row with the table's side door (R24).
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
  in time; what no answer means; and carrying the answer out. Lists that hold
  its answers say so. Nothing changes in `mind/*`, and the readers gain no code
  of their own for it.
- **A new table answer (a new way to keep).** The table's module alone: the
  answer, its legality, its words, and carrying it out. The machine and the
  readers are untouched.
- **A new thing he can know (how a creature sorts friends, R14).** The
  creature's view gains one more thing he notices; every sender's moment sees
  it at once.

## Source map

Today's code, as read by the pinned probe. Toolkit main `ff6d270b`;
`enc/` is `rulebooks/dnd5e/encounter/`.

| Concern | Path |
|---|---|
| The machine: host supplies the vocabulary, Step returns a value | `mind/machine/doc.go:34-42 @ ff6d270b` |
| Row words carried as data, per-key legality left to the caller | `mind/behavior/answer.go:11-19, 31-34 @ ff6d270b` |
| The row (`behavior.Answer`), including `Play` and `Move` | `mind/behavior/answer.go:35-217 @ ff6d270b`; `mind/behavior/move.go:28-51 @ ff6d270b` |
| Decide: preview, first firing step wins, rolled under `time` | `mind/behavior/composer.go:265-321 @ ff6d270b` |
| Observe refuses a firing pick | `mind/behavior/composer.go:212-215 @ ff6d270b` |
| Selection is not execution | `docs/adr/0049-behavior-is-a-composer.md:108-130, 186-188 @ ff6d270b` |
| Selecting a decision, then executing it in the world | `enc/behavior.go:296-346 @ ff6d270b`; `enc/clocks.go:619-797 @ ff6d270b` |
| Which world beats may pick | `enc/machinewords.go:423-480 @ ff6d270b`; bind refusal `enc/behavior.go:117-141 @ ff6d270b` |
| Reacting to a beat; only `seen` upgraded to act | `enc/wakebeats.go:518-591 @ ff6d270b` |
| A completion beat steps the machine after execution | `enc/behavior_work.go:165-203 @ ff6d270b` |
| A conversation line's verdict rows | `enc/option.go:725-917 @ ff6d270b`; `enc/answer.go:198-267 @ ff6d270b` |
| The table's side door and the state-named list | `enc/answernow.go:63-191 @ ff6d270b` |
| Word legality keyed by list names | `enc/answer.go:708-845 @ ff6d270b`; list keys `enc/table.go:273-309 @ ff6d270b` |
| Two fact doors | `enc/facts.go:123-197` (`factsFor`) and `enc/facts.go:255-345` (`factsFromView`) `@ ff6d270b` |
| A guard testing `noted:` about the one a beat names | `enc/machine.go:157-192 @ ff6d270b` |
| Row conditions (`behavior.When`) | `mind/behavior/table.go:444-617 @ ff6d270b` |
| Read-back of row words, by hand | `enc/readback/routinewords.go:251-455 @ ff6d270b`; `enc/readback/shortwords.go:52-140 @ ff6d270b` |
| Machine words served to the studio; no row vocabulary | `dnd5e/api/authoring/v1alpha1/service.proto:127-134 @ c5a0ec6` (rpg-api-protos); `internal/handlers/dnd5e/authoring/v1alpha1/get_machine_words.go:31-110 @ a86782c5` (rpg-api) |
| The studio's hand copy of row words | `src/author/answerVocabulary.ts @ 0bd22547` (rpg-dnd5e-web) |
| Draft table door (evidence) | `enc/tableturn.go:73-160 @ c361ae61` (rpg-toolkit#2832) |
| Draft table mover (evidence) | `rulebooks/dnd5e/tableplay/mover.go @ b7e3bfa9` (rpg-toolkit#2833) |
