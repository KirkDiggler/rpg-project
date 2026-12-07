# One door, sets of words: the checked implementation plan

The law is [design.md](design.md); the walkthrough is [README.md](README.md).
This plan translates the agreed design (rpg-project#851 ruling 24) into
slices. It changes no ruling. Where the code needs a decision the design did
not make, the decision is listed under **Architectural gaps** with evidence
and a recommendation, and the slices it blocks say so.

## Header

**Goal.** A creature has one door: a sender lands a moment, his machine steps
and may pick one row from one of his lists, the row's answer goes back to that
sender unread, and the sender carries it out by its own rules. The world goes
through the door unchanged; a game table is the second sender; the table's
side door (`AnswerNow`, the `table` key, `play`, ways on the game, a state
naming a list) is removed.

**Non-goals (cited).** A line said to a creature as a sender (Open 1, R16).
Moving the world's acts out of the generic row (Open 2, R17; R7 keeps them).
Whether a hand takes world time (Open 3, R18): today's behaviour, a hand spends
no world time, is kept. Speech and a table move from one landing (Open 4,
R19). The effect machine (Open 5, R20). One condition language (Open 6, R21):
S5 adds one row word that mirrors the existing guard word and designs nothing
more. The engine serving row words to the studio (Open 7, R22): planned only
as far as the decision. What a seat answers to a catch (Open 8, R23): the
catch moment does not pick in this story. Sorting (R14), the world's list of
words and pieces across worlds (R15).

**Finish line.** Every slice below merged in its repository with its tag
adopted by the next consumer; the four story scenarios shown on a running
stack (S6d acceptance tests and the S9 walk); the playtest slice closed by the
operator. The studio-editor part of scenario 4 is blocked on Open 7 and is
reported as blocked, not done.

**Authority.** Design and walkthrough on branch `design/one-door`
(https://github.com/KirkDiggler/rpg-project/pull/1584), story
https://github.com/KirkDiggler/rpg-project/issues/1583, rulings 19 to 24 on
https://github.com/KirkDiggler/rpg-project/issues/851.

**Constraints that bind every slice.**
- `mind/*` is a primitive: never rulebook-built, never publishes, carries
  words as data (rpg-toolkit `knowledge/decisions.md` 2026-10-27 and
  2026-10-28; `mind/machine/doc.go:34-42`; `mind/behavior/answer.go:11-19`).
- Selection is not execution (toolkit ADR-0049); the encounter owns acting,
  audience and clocks (ADR-0049 `:186-188`).
- Zero values tell the truth; never `(nil, nil)`; Input/Output types on every
  function (rpg-project CLAUDE.md).
- The castle suite `rulebooks/dnd5e/encounter/castletest/` (53 files) passes
  **unedited** in every toolkit slice. The castle content hash
  (`dungeonspec/contenthash_test.go:103`) moves whenever a compiled struct
  gains or loses a field; each move is recorded in that file's `Old:` comment
  convention with the YAML proved byte-identical.
- Test rules (workspace memory, binding on every brief): an absence is
  asserted only after a positive shows the list can hold something; a refusal
  is proven by its reason on a fresh request; every view or record handed to
  one viewer gets a test that fails when the view is widened; nothing rolls on
  a refused move.
- Builders: no `cd`, no EnterWorktree; `go -C <module>` and `git -C`; one
  worktree per slice under `.worktrees/<name>` of the owning repository.

**Inspected baseline.** rpg-toolkit `origin/main` `ff6d270b` (drafts
`origin/feat/table-turn-door` `c361ae61`, `origin/feat/table-mover`
`b7e3bfa9`); rpg-project `origin/design/one-door` `225dbc6`; rpg-api
`origin/dev` `a86782c5`; rpg-api-protos `origin/main` `c5a0ec6`; rpg-dnd5e-web
`origin/dev` `0bd22547`. Pinned probe of the same refs:
`/home/kirk/.claude/jobs/9b75f50e/tmp/probe-one-door.md` (Part B obstacles 1
to 12, Part C key sites). Paths under `rulebooks/dnd5e/encounter/` are written
`enc/`.

**Module facts the order rests on (inspected).**
- `encounter` pins `mind/behavior v0.31.0` (no `Move`) and `mind/machine
  v0.4.0` (`State.Answers`) (`enc/go.mod`).
- `session` pins `encounter v0.320.0`, `rulebooks/dnd5e v0.278.0`,
  `mind/behavior v0.31.0`, `mind/machine v0.3.0` (`session/go.mod`); rpg-api
  dev pins the same encounter/session and `rulebooks/dnd5e v0.278.0`
  (`rpg-api/go.mod`). Latest tags: `encounter/v0.325.0`,
  `mind/behavior/v0.32.0`, `mind/machine/v0.4.0`, `rulebooks/dnd5e/v0.281.0`,
  `session/v0.271.0`.
- `tableplay` lives in the `rulebooks/dnd5e` module, which `encounter` does
  not import (`dungeonspec/ways.go:6-11`: "this module cannot import the
  rulebook that owns the ways"). `session` imports both
  (`session/table_decider.go`). This is why G1 exists.
- rpg-api compiles sites at `internal/sessionworld/sessionworld.go:78`
  (`dungeonspec.Load(raw)`) and reads back at `internal/dungeons/registry.go:603`
  (`readback.Of(raw)`); machine words are served by
  `internal/handlers/dnd5e/authoring/v1alpha1/get_machine_words.go:31-110`.

## Sequence and merge order

Develop outside-in, merge inside-out. Every arrow is "merged and Auto Tag cut
the tag, then the consumer pins it".

```mermaid
flowchart LR
  S1[S1 enc: the world through one door] --> S3a
  S2[S2 mind/behavior v0.33: opaque answer, row judge] --> S3a
  S3a[S3a enc: senders own words; lists say their sender] --> S3b[S3b enc: Land]
  S3b --> S4[S4 enc: one view]
  S4 --> S5b
  S5a[S5a mind/behavior v0.34: row tests noted] --> S5b[S5b enc: noted rows]
  S6a[S6a dnd5e/tableplay: the table's words and tellings]
  S5b --> S6b[S6b enc: side door leaves; non-world lists in the dialect]
  S6a --> S6c
  S6b --> S6c[S6c session: the table tells NPC seats through the door]
  S6c --> S6d[S6d protos + api: senders served and walked]
  S6d --> S7[S7 behavior v0.35 / machine v0.5: play and State.Answers leave; repins]
  S6d --> S8[S8 web: run view reads the sender's words]
  S7 --> S9[S9 playtest]
  S8 --> S9
```

| Order | Slice | Module (tag) | Size | Pins it adopts | Who pins its tag next |
|---|---|---|---|---|---|
| 1 | S1 | encounter | M | none | S3a (same module) |
| 1 (parallel) | S2 | mind/behavior v0.33.0 | S | none | S3a |
| 2 | S3a | encounter | M-L | mind/behavior v0.33.0 | S3b |
| 3 | S3b | encounter | M | none | S4 |
| 4 | S4 | encounter | S | none | S5b |
| 4 (parallel) | S5a | mind/behavior v0.34.0 | S | none | S5b |
| 5 | S5b | encounter | S-M | mind/behavior v0.34.0 | S6b |
| any time after S2 | S6a | rulebooks/dnd5e | L | none | S6c |
| 6 | S6b | encounter | L | none | S6c, S6d |
| 7 | S6c | session | M | encounter S6b, dnd5e S6a, mind/behavior v0.34.0, mind/machine v0.4.0 | S6d |
| 8 | S6d | rpg-api-protos then rpg-api | M | protos S6d, session S6c, encounter S6b, dnd5e S6a, mind/* as session | S8 (protos), stack |
| 9 | S7 | mind/behavior v0.35.0, mind/machine v0.5.0, then encounter, session, api pin bumps | S | the two mind tags | session, api |
| 9 (parallel) | S8 | rpg-dnd5e-web | M | protos S6d | — |
| 10 | S9 | playtest | — | the stack at S7 + S8 | — |

**Reorder from the brief, and why.** The brief put the table sender, then the
session wiring, then removal. Here the encounter's removal (S6b) lands
**before** the session switches (S6c), because the switch removes `Decider`
and ways from `tableplay`; if the encounter still compiled ways and `play`
rows when the session stopped reading them, a site with ways would load and
silently lose its guards' style, which fails open. S6b turns those words into
refusals by name first. The `mind/*` field removals (S7) come last because the
encounter must stop writing `Play` and reading `State.Answers` before the
fields can go. S3 and S5 are each split in two because each needs a separate
module tag before the encounter can pin it.

**Development dependencies vs merge dependencies.** S6a depends on nothing
new and can be developed any time; S6b and S6c can be developed against
local `replace` directives once S6a and S5b exist, but merge only against
released tags (rpg-project CLAUDE.md "Local-stack integration PRs stay
draft"). Builders never pin a pseudo-version on main.

**rpg-api adoption carries other lanes.** rpg-api dev is on encounter
v0.320.0; S6d adopts every encounter tag since (v0.321.0 to the S6b tag), not
only this story's. The S6d brief lists the intermediate tags' run records so
the reviewer reads them.

## As built: what the merged slices changed against this plan

The contracts below S4 are written against these facts; where an earlier
section of this plan says otherwise, this section wins. Tags so far:
`mind/behavior` v0.33.0 (S2, rpg-toolkit#2834), v0.34.0 (S5a, #2839);
`encounter` v0.325.1 (S1, #2835), v0.326.0 (S3a, #2836), v0.327.0 (S3b, #2837).
S4 is open as rpg-toolkit#2841. Closure notes: rpg-project#1585 to #1590.

| # | As built (encounter v0.327.0 unless named) | Planned as | Slices it binds |
|---|---|---|---|
| B1 | The door function is `landMoment(m, mo moment, *landWith{facts, temper, die, judge, answer})` (`enc/moment.go:72-127`); a `moment` carries `picks` and `stepStands` from its `BeatWord`. The completion step (`enc/behavior_work.go:198`) still observes outside it | `land(m, mo, facts, die, picks)` | S4, S5b |
| B2 | `LandInput` is `{Creature, Sender, Moment, About, Notices, Die, Audience}` (`enc/land.go:27-47`); `LandOutput` is `{Answered, Answer}`. There is **no `Open`** and **no `CommitWithoutRow`** on it | both per landing | S6a, S6c |
| B3 | "Is this row open now" and "kind for mood" are methods of the `Sender` (`Open(row, facts)`, `Kind(row)`), which is the `behavior.RowJudge` of its lists. Openness can read only the row and his facts, so anything the table knows that decides openness reaches it as a notice in `facts.Numbers` | a per-landing `Open` closure | S6a, S6c |
| B4 | "No answer means his step stands" is declared on the moment: `BeatWord.StepStands` (and `BeatWord.Sender`); every world moment declares false; the encounter passes it to `DecideInput.CommitWithoutRow` (mind/behavior v0.33.0) | `LandInput.CommitWithoutRow` | S6a, S6c, S6d |
| B5 | `Sender.CheckRow(*CheckRowInput{Key, Index, Row})` is asked about LEAF rows only; the encounter checks groups (weight, nesting, shape) and asks the sender about each leaf inside. The world's group check is an exported optional `GroupChecker` with one implementor, to be made private in S6b if nothing else implements it | `CheckRow(row)` | S6a, S6b |
| B6 | `Sender.Words(*RowWordsInput{Row, Who, Actor})` returns a clause that follows the creature: lower case, a verb phrase, no subject, no trailing stop, in full and folded. A non-world sender's words are checked for every real row at bind (`checkSenderWords`); a row it cannot say, says empty or says in another shape is refused by that reason. The world is exempt | `Words(row, who)` any sentence | S6a |
| B7 | A state entered through a landing has its outcomes, as when the world moves him, told only to the landing's audience (the lead's reading, recorded on rpg-toolkit#2837 for the operator to overturn) | not stated | S6c |
| B8 | `Land` refuses (`ErrBadLanding`, nothing rolled or written): the world as sender, an undeclared moment, a non-member creature or `About`, a notice the sender does not declare by exact name, a landing inside a landing, a creature **down** or **off the world's clock** (in a fight) | fewer refusals | S6a, S6c |
| B9 | Every landing writes a record-only decide trace naming how it went (answered, no open row, no step picked, no routine); the sender is told only whether there was an answer | not stated | S6c, S8 |
| B10 | Senders reach the encounter as `SetupInput.Senders []Sender` and `LoadEncounterInput.Senders []Sender`; a `SenderSet` (`NewSenderSet`, `WorldSender()`) is what readers take; `readback.OfWith(&OfInput{Raw, Senders SenderSet})` **already exists** (S3a). Not yet built: `dungeonspec.LoadWith`, `MachineWordsWith` | all three in S6b | S6b, S6c, S6d |
| B11 | `When.Noted` and `Facts.NotedAbout` are in mind/behavior v0.34.0; pinning it moves the castle content hash from the pin alone (aca6cca… → a4878fa…), and read-back must word `noted` | as planned | S5b |
| B12 | Carried forward by the S3b closure: the session must take due statuses after a landing and pass the senders to both setup and load; the API must serve `StepStands` and give the public behaviour check the senders' naming moments | not stated | S6c, S6d |

**Decided after the as-built read (2026-12-07).** The lead decided D1 and D2
in principle; the mechanisms below are this plan's, read from the code.

**D1. The table's sender is built from the games it referees.** Not a
singleton: `tableplay` exposes a constructor taking the games (each game's
rules, plain data), and the sender declares its notices exactly from those
dice (`showing.1` to `showing.<sides>` of each game) and can judge a face or
a count against a real die. Two levels of legality:
1. *From a row alone*, for a list or bundle judged unplaced: shape, and
   possible on SOME game the site has.
2. *Per seat*, where the creature's game is known.

*How the site check and the studio's check reach level 2 without the
encounter importing the dice rules (recommended, option (a) refined).* The
check already knows, as authored data and with no `tableplay` import, which
game each creature sits at (`seatedAt` in `gameTableValues`,
`dungeonspec/game_tables.go:272-327`) and which definitions each creature
uses (`behaviorSourceOf`, as `playWordsOf` reads them, `game_tables.go:499-535`).
And the sender, being built from the compiled tables, already knows each
seat's member and game (`CompiledGameTable.Seats[].Member`, `.Game`,
`game_tables.go:242-265`). So the reader needs to tell the sender only *whose*
rows these are, a generic fact every reader has, never an opaque "where":
- `encounter.CheckRowInput` gains `Creature MemberID`: the member these rows
  belong to; empty when a list or bundle is judged unplaced (level 1). The
  table sender looks the creature's seat up itself; a creature seated at no
  table is judged at level 1.
- `encounter.CheckBehaviorsInput` gains `Senders []Sender` and `Creature
  MemberID` (B12 already owes it the senders). `dungeonspec` passes both at
  its per-creature check (`dungeonspec/behaviors.go:478`, reached from
  `roomBehaviorInput` per placement, `single_room_compile.go:253`) and passes
  no creature at its per-definition check (`behaviors.go:358`). The
  encounter's member setup passes `in.ID` (`enc/field.go:1266`), so a run
  judges as the site check did.
- Option (b), the session refusing the launch, is not taken: the studio's
  check would not see the refusal, and the studio loads what runs.

*The chicken and egg (recommended: a factory, not a second parse).*
`dungeonspec.LoadInput` and `readback.OfInput` take `SendersFor func(tables
[]CompiledGameTable) ([]encounter.Sender, error)` (the existing `OfInput.Senders`
set stays for a fixed set and tests). `CompileSingleRoom` calls it once, after
the tables are compiled and before behaviours are lowered: `gameTablesOf`
(`game_tables.go:573`) moves ahead of the per-placement behaviour lowering
(`single_room_compile.go:253`, today after `mintMemberIDs` at `:361` and
`gameTablesOf` at `:394`). The move is safe because a seat must name a
placement by its authored id (`game_tables.go:304`), and an authored id is
the member id (`members.go:44-47`). The same compiled tables then go into
`Compiled.GameTables`, which the session reads at launch and restore
(`session/launch.go:543`) to build the runtime senders with the same function,
`session.SendersFor`. A second parse is not taken: there is no cheap
games-only reader today (`Decode`/`DecodeSingleRoom` decode the whole site),
and a host building senders from authored seats would repeat member-id
minting outside the compiler. `MachineWordsWith` takes `SendersFor(nil)`:
moments do not depend on the games.

**D2. A seat whose creature cannot act folds (the lead's call, listed for the
operator's review: it is what a player sees).** *Today, a bug this closes:*
the table plays a seated guard whatever his creature's state. `playOn`
(`tableplay/guard.go:105-187`) never asks, `tableDecider` asks `AnswerNow`,
which checks neither down nor the clock (`enc/answernow.go:63-124`), and the
session never calls the table's own `FoldSeat` (`tableplay/tools.go:84`) or
`Unseat` (`tools.go:148`), which exist for exactly this. So a guard who is down
or in a fight keeps rolling and keeping best-two, told to the table as if he
were there. *Contract:* before every guard roll the table tells him `turn`, as
a player is told the turn passing to him (`StepTurn`, `tableplay/steps.go:29`).
`Land` refuses a down or in-fight creature (B8) and, from S6b, wraps that
refusal in `encounter.ErrCannotStep` beside `ErrBadLanding`. The session's
teller answers `Told{CannotAct: true}`, and the table folds his seat for the
hand through the path `FoldSeat` uses (`w.table.Fold`, `w.record`; the cup on
his seat cleared). Nothing is rolled for him; the turn passes; the fold is
told to the table as any fold is (`StepFolded`). *At the deal (the lead's
call, also for the operator's review):* a seat whose creature cannot act is
not dealt in. Before his stake is taken, the table tells each guard seat
`dealing` ("a hand is being dealt to you"); a `Told{CannotAct: true}` keeps
him out of that hand: no stake, no dice, and a new `not_dealt` step told to
every seat. The table's `sat_out` step is not reused: it is a player's
standing ask, ended only by `sat_in` (`tableplay/sitting.go:258-294`), so a
reader would keep him out until a `sat_in` that never comes. He keeps his seat
and his purse either way, and is dealt in again at the first deal where he
can act. The pot is the stakes of those dealt in plus the carry. Not taken:
`Unseat` for good (a downed creature may get up; removing him for good is a
consequence an author may want later, among what could happen, not a
default); dealing him in to fold each hand (he would pay a stake every hand
while down). Today a guard is already left out silently when his purse does
not cover the stake (`tableplay/moves.go:84-87`); that stays as it is.

**D3. The completion step goes through the door (S7).** `completeBehaviorWork`
(`enc/behavior_work.go:165-215`) observes one instance on its completion beat
outside `landMoment`. S7 routes it through `landMoment` as an observe-only
world moment addressed to that instance (`landWith` gains `instance string`,
because `landMoment` today steps every instance), with the behaviour unchanged.

## Architectural gaps

Each names what it blocks. None reopens a settled ruling. Dispositions
recorded 2026-12-07 on the plan's acceptance:

| Gap | Disposition | Unblocks |
|---|---|---|
| G1 | **Taken as recommended, the lead's call**, listed for the operator's review: internal signatures, easy to change, and it keeps the dependency direction the workspace law requires (the encounter never imports a rulebook's game). Changes no Law line. | S6b–S6d (G1 half) |
| G2 | **Answered by the design**, taken as recommended. Law, "The door": "His machine steps: transitions fire and his state may change"; Law, "The sender": a sender owns "what 'no answer' means". | S6c |
| G3 | **Answered by the design**, taken as recommended. Law, "The sender": a sender owns "who is told of a pick"; the lead reads the state change a landing causes as part of what that landing writes, now stated in design.md under "The sender" ("Who is told of anything a landing writes, a state change included, is the sender's"), inside R2's scope, for the operator to overturn. | S3b |
| G4 | **Ruled 2026-12-07 as recommended** (rpg-project#851 ruling 25, https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7475875046): a list states its sender, `<name>: { from: <sender>, rows: [...] }`; a plain list is the world's; a mismatch between a list's stated sender and the moment of a step that picks it is refused; a bundle may state whose words it holds. The opening position; spellings stay placeholders. Design R25. | S6b, S6c, S6d |

**G1. Where a non-world sender's words reach the site check, the read-back
and the served machine words.** *Evidence:* the encounter module cannot
import `tableplay` (`dungeonspec/ways.go:6-11`; `enc/go.mod` has no
`rulebooks/dnd5e`); the site is compiled and read back by rpg-api through
`dungeonspec.Load(raw)` and `readback.Of(raw)`, which take no senders; the
design says readers take words from the list's sender (Law, "Lists and
words") but not how the reader is given the sender. *Consequence:* a public
signature change in `dungeonspec`, `readback` and `encounter.MachineWords`,
and rpg-api starts passing a set. *Recommendation:* the encounter defines the
`Sender` contract (S3a); the session, which imports both, exports
`session.Senders() []encounter.Sender` built from `tableplay`; the encounter
takes the set in `SetupInput.Senders` and `LoadEncounterInput.Senders`;
`dungeonspec` gains `LoadWith(*LoadInput{Raw, Senders})` and `readback` gains
`OfWith(*OfInput{Raw, Senders})` with the old one-argument forms meaning "the
world only"; `encounter.MachineWordsWith(senders)` serves each sender's
moments. rpg-api passes `session.Senders()` at its three call sites. Not
taken: the encounter importing `rulebooks/dnd5e` (reverses a dependency
direction and puts a sender's import into the readers). *Blocks:* S6b, S6c,
S6d.

**G2. Whether his step commits when the list it picks has no open row.**
*Evidence:* `Composer.Decide` keeps the requesting instance's blob on a
no-candidate hold (`mind/behavior/composer.go:311-316`), so his state does
not change; this is the world's retry rule for `time`. The design's Law says
"His machine steps: transitions fire and his state may change. The firing
step may pick one row", and "a sender owns what no answer means"; it does not
say whether "no row" un-fires the step. *Consequence:* a guard who is dealt a
hand with no open row either moves to `wary` or stays `calm`; the S6c
scenario assertions depend on it. *Recommendation:* for a non-world sender
the step commits (his state follows the moment; the sender reads "no
answer"); the world keeps its retry rule as its own meaning of no answer. S2
builds the switch (`DecideInput.CommitWithoutRow`, default = today) so the
decision is one field the sender sets. *Blocks:* S6c's assertions only.

**G3. Who is told of the state change a sender's moment causes.**
*Evidence:* today a step's state beat goes to the subject audience
(`enc/machine.go:747-781`); `AnswerNow` writes record-only
(`enc/answernow.go:119`); the draft had to add `silentSteps` so asking did
not broadcast a guard's state (`enc/tableturn.go:117-120 @ c361ae61`). The
design gives the sender "who is told of a pick", not of a state change.
*Consequence:* without a ruling, a guard at a table moving `calm → wary`
either shows in every onlooker's story or in nobody's. *Recommendation:* the
sender's audience governs everything its landing writes (state, role-state
and answered beats); a landing with no audience writes record-only entries;
the world's own landings keep today's audiences. *Blocks:* S3b's audience
contract and test.

**G4. How an author writes a list's sender and a non-world answer in a row.**
*Ruled (R25, rpg-project#851 ruling 25): as recommended below, plus a bundle may state its sender. Kept as the record of the ask.*
*Evidence:* lists are written `table: { <name>: [rows] }` with typed world
words per row (`dungeonspec/readback/testdata/fold-play-site.yaml:74-96`);
the design says a list says its sender and the table names its own words
(design "placeholders"); the reviewer's note says the dialect writes an
opaque payload canonically. *Consequence:* author-facing syntax.
*Recommendation:* a list may be written `<name>: { from: <sender>, rows:
[...] }`; the bare list form stays and means the world; in a row of a
non-world list, every key that is not one of the shared row keys (`weight`,
`when`, `say`, `loudness`, `activity`, `use`, `rows`, `as`, `params`) is
handed to that sender's `Decode`, which returns the canonical payload or a
refusal sentence. So a table row reads `- { keep: { best: 2 }, weight: 3 }`.
*Blocks:* S6b's dialect half, and so S6c and S6d.

*What an author would write, before and after (the recommendation).* A
world list, today and after, is unchanged:

```yaml
table:
  time:
    - { attack: enemy, weight: 3 }
    - { hold: {} }
```

A gambler's table list. Before (the side door, retired by R24): a state names
a list and its rows say `play:` a way the game defines:

```yaml
states:
  sober: { play: steady, transitions: [ ... ] }
table:
  steady: [ { play: careful } ]
```

After: the list says it holds the table's answers, a step picks it on a
table moment, and each row says the table's answer in the table's words:

```yaml
states:
  sober:
    transitions:
      - on: rolled
        do: [ { pick: keep-hand } ]
table:
  keep-hand:
    from: table
    rows:
      - { when: [ { number: { name: showing.3, at_least: 2 } } ], keep: { faces: [3] }, weight: 3 }
      - { keep: { best: 2 } }
```

The words `rolled`, `keep`, `faces`, `best` and `showing.3` are the table's
placeholders (design "The table as a sender"); the question is only the shape:
`from:` on the list, and the table's own keys on the row.

**Open, not blocking (listed so nobody resolves them inside a slice).**
- Open 3 (R18): a hand spends no world time, as today. No slice changes it.
- Open 4 (R19): neither the gambler nor the caught-cheater scenario needs a
  table move and speech from one landing; `LandOutput` carries one answer.
- Open 8 (R23): the `caught` moment does not pick (`Picks: false`), so a pick
  on it is refused at the site check (S3b rule) until a ruling names a seat's
  answers.
- Open 7 (R22): blocks only the studio editor in scenario 4 (S8 says so).

## What the design asks that today's code cannot do as written

1. Readers taking a sender's words need the sender handed to them (G1); the
   design is silent on registration, and the module graph forbids the direct
   import.
2. "His state may change" on a pick with no open row conflicts with the
   composer's retry rule (G2).
3. A `caught` moment told inside the table verb cannot read a note the
   session leaves after the verb (`session/table_move.go:629` `noteOf` runs on
   the returned steps; the knowledge run `2026-12-04-a-caught-turn-leaves-a-note.md`
   records the order). So the catching guard moves to `wary` on the `caught`
   moment itself, not on what he noted; the guard at the other table, who was
   told later, can test the note on `sat`. Scenario 2 holds either way; it is
   recorded here so no slice tries to reorder the note into the verb.
4. The generic module still fills the world's meaning of "no answer" (the
   hold, `mind/behavior/table.go:1814-1816`). It stays, as one of the world's
   typed acts (R7); a non-world sender reads `Entry == -1` as no answer
   (S2 contract).

## Obstacles from the probe, each with its owner

| # | Obstacle (probe Part B) | Removed by | Or stays, because |
|---|---|---|---|
| 1 | No beat for a non-world ask | S3b (a sender's moments join the vocabulary), S6a (the table's moments) | — |
| 2 | Pick authority is a fixed list | S3b: a transition may pick on a moment whose sender declares `Picks`; the world's list (`machinewords.go:424-471`) and its `seen` upgrade (`wakebeats.go:543`) stay as the world's own rule (R5, design "What stays") | — |
| 3 | The rows are not the machine's | S6b removes `AnswerNow`'s state-named rows | Speak's option rows stay: Open 1 |
| 4 | A Decide-path pick is executed, not returned | S1 (`land` returns the pick; the world executes it after), S3b (`Land` returns the answer to its sender) | — |
| 5 | Decide always judges under `time` | S2 (no-row meaning is the sender's switch; host rows judged by the sender), S3a (a list is judged by its sender's rules, not as `time`) | Decide still rolls internally under `KeyTime`; the key is not a word any reader sees for a non-world list |
| 6 | Word legality keyed by hard-coded list keys | S3a (legality from the list's sender), S6b (the 15 `table` sites go) | the ~20 `success`/`failure` sites stay: Open 1; the 7 `time` sites stay: `time` is the world's moment and `KeyTime` is the module's one key (A5) |
| 7 | Two fact doors | S4 | — |
| 8 | The die differs per door | S3b: `LandInput.Die` is the sender's | Speak's verb die stays: Open 1. A different die per sender is the design (R2) |
| 9 | Audience differs per door | S3b (sender's audience, G3) | world audiences stay as the world's telling |
| 10 | Clock and act | S3b: `Land` opens no act and spends no clock; the sender owns time | Open 3 |
| 11 | Who the answer is "to" | S1 (`moment.about` replaces `behaviorOpportunity.subject`), S3b (`LandInput.About`, answer returned to the caller) | — |
| 12 | Timed wake for a non-timed ask | S3b: a non-world sender's moment must be non-timed (registration refuses `Timed`); test that a sleeping machine still steps | — |

**Hard-coded key sites (probe Part C), by slice.**
- `table` (15 sites, 11 files): `enc/answernow.go:72`; `enc/answer.go:776-788`;
  `enc/behavior.go:153,163`; `enc/table.go:280,296`;
  `dungeonspec/grammar.go:1265,1365,1381`; `dungeonspec/behaviors.go:1152,1184`;
  `dungeonspec/single_room_site.go:358`; `dungeonspec/game_tables.go:526`;
  `dungeonspec/compile.go:1607`; `readback/routines.go:87`. **All in S6b.**
- `play` (word, not key): `enc/answer.go:776`; `enc/answernow.go:128-134`;
  `readback/routinewords.go:375` and its folded twin in `shortwords.go`;
  `dungeonspec/grammar.go:1108-1110`, `ways.go:12`, `game_tables.go:410-420,551`,
  `readback/game_ways.go:142`, `spec.go:1919` → **S6b**;
  `mind/behavior/answer.go:138-149` and the temper note `table.go:1044-1045`
  → **S7**.
- `time` (7 sites: `mind/behavior/table.go:182`, `enc/table.go:273`,
  `enc/machine.go:792-797`, `mind/behavior/composer.go:295`,
  `tabledriver.go:99-103`, `dungeonspec/spec.go:1132`, `Pick`'s hold): **stay**.
- `success`/`failure` (~20 sites, 12 files, probe Part C): **stay** (Open 1).

## Tasks

### S1: The world's moments land through one door

**Delivers:** Law "The door" lines 1, 2 and 4 (first half) for the world;
R1, R7; obstacles 4 and 11 inside the encounter. Nothing observable changes.
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter`: the world as a sender.
**Prerequisites:** none.
**Files:**
- create `enc/door.go`: `SenderName`, `SenderWorld`, the internal `moment`
  and `landed` types, `(*Encounter).land`.
- modify `enc/behavior.go`: `behaviorOpportunity` (`:276-286`) becomes the
  world's construction of a `moment`; `selectDecision` (`:296-346`) calls
  `land` and keeps `driver.Act`, `IntentForAnswer` and `workFor` after it.
- modify `enc/wakebeats.go`: `react` (`:518-568`) calls `land` with
  `picks=false` for observe-only beats; `reactAsOpportunity` (`:576-591`) is
  unchanged in policy.
- modify `enc/machine.go` (`stepMachine :711`, `runBehaviorOpportunity :734`)
  and `enc/clocks.go` (`runTurnIntents :577`, `runIntents :619`,
  `:697-700` where `subject` names the `to` of a say) to carry `moment.about`.
- test: create `enc/door_internal_test.go`.
**Interfaces (internal, consumed by S3b):**
```go
type SenderName string
const SenderWorld SenderName = "world"

type moment struct {
    sender  SenderName
    on      machine.Beat
    event   any            // wakeEv / tickEv as today
    now     uint64
    about   MemberID       // who the moment is about; "" for nobody
    notices map[string]int // what the sender hands him; nil for the world
}

type landed struct {
    instance string
    pick     *behavior.PickOutput // nil: nothing picked (observe, or no step picked)
    steps    []behavior.InstanceStep
    outcomes []behavior.InstanceOutcome
}

// land steps his machine on the moment and, when picks is true, lets the
// firing step pick. It executes nothing.
func (e *Encounter) land(m *memberRecord, mo moment, facts Facts, die behavior.Die, picks bool) (landed, error)
```
**Behavior:** identical to today for every world beat. `land` calls
`composer.Observe` when `picks` is false and `composer.Decide` when true,
then `behaviorStepped(m, steps, mo.about, mo.now)`. The world's carrying out
(`IntentForAnswer`, `executeTurnIntent`, `answerTime`, budget `pay`/`forgiveOwed`,
pick beat audience) stays in the world's code after `land` returns.
**Tests:**
- `TestLandReturnsThePickWithoutExecutingIt`: a member with a `time` list
  `[{attack: enemy}]` and an enemy in reach; call `land` on a `time` moment
  with `picks=true`; assert `pick.Answer.Attack != nil`, the member's cell
  and the enemy's hit points are unchanged, and the record has no new
  `time:<seq>` act. Fails before: no function returns a pick unexecuted.
- `TestLandOnAnObserveOnlyBeatPicksNothing`: positive first, a `heard` beat
  with a `to:` transition moves state; then `pick` is nil.
- [ ] Write the two tests; confirm they fail to compile before `land` exists.
- [ ] Refactor; run focused and suite checks.
- [ ] No docs to move; add the run record.

**Verification:**
`go -C rpg-toolkit/.worktrees/<wt>/rulebooks/dnd5e/encounter test -race ./...`
passes; `git -C rpg-toolkit/.worktrees/<wt> diff --stat origin/main -- rulebooks/dnd5e/encounter/castletest rulebooks/dnd5e/encounter/dungeonspec/contenthash_test.go`
prints nothing (castle unedited, hash unchanged: no compiled struct moved).
**Completion evidence:** the two new tests pass; the castle and every
existing encounter test pass unedited.
**Done means:** the gate guards play exactly as before and every world beat
reaches his machine through one function that returns what he picked.

### S2: The generic row carries an answer it never reads

**Delivers:** Law "The machine" lines 2 and 3, "The sender" line 4 (the two
questions); R2, R6; obstacle 5 (switch only). Replaces rpg-toolkit#2831.
**Owner:** rpg-toolkit, `mind/behavior`.
**Prerequisites:** none.
**Files:** modify `mind/behavior/answer.go` (add `Host`, refuse it on a
group, validate it), `mind/behavior/table.go` (`PickInput`, `judge`,
`Temper.factor` for host rows), `mind/behavior/composer.go` (`DecideInput`,
`Decide`); create `mind/behavior/judge.go`; delete `mind/behavior/move.go`
and `mind/behavior/move_test.go` (`Move`, `Keep`, `ErrBadMove`) and the
`Move` field and its `Validate` call; test `mind/behavior/host_test.go`,
`mind/behavior/composer_test.go`.
**Interfaces (produced; consumed by S3a, S3b):**
```go
// Answer
// Host is a sender's answer, carried whole and never read here: its schema,
// words and meaning belong to the module that wrote it. One outcome word.
// Omitted when empty.
Host json.RawMessage `json:",omitempty"`

// RowJudge is a sender's two answers about a host row (design: is this row
// open now; what kind is it for mood). Typed (world) rows never reach it.
type RowJudge interface {
    Open(row *Answer, facts Facts) bool
    Kind(row *Answer) string // "" (loads at 100) or one of AsWords
}

// PickInput.Judge RowJudge   // nil: every host row is open when its when holds, and loads at 100
// DecideInput.Judge RowJudge
// DecideInput.CommitWithoutRow bool // false (today): a step whose list has no open row keeps his blob
```
**Behavior:** a host row is a candidate when its `when` all hold and
(`Judge == nil` or `Judge.Open`); its load is `Weight × factorAs(Judge.Kind)`
(100 when `Judge` is nil). A typed row ignores `Judge`. `Validate` refuses
`Host` that is not valid JSON, is `null`, or sits on a group, wrapping a new
`ErrBadHost`. `DecideOutput` documents: `Pick.Entry == -1` is "no row"; the
`Hold` answer on it is the world's reading. With `CommitWithoutRow` the
selected instance's step commits on a no-row pick.
**Tests:**
- `TestAHostRowIsPickedAndCarriedUnread`: row `Host: {"b":1,"a":[2]}` is the
  only row; `Pick` returns it; `bytes.Equal` to the input.
- `TestAHostRowIsAbsentWhenTheJudgeSaysClosed`: positive first (judge open:
  one candidate); judge closed: zero candidates and `ErrSilent` on a non-time
  key; verdict row says ineligible.
- `TestAHostRowLoadsByTheKindTheJudgeNames`: temper `attack: 200`, two host
  rows weight 1, kinds `attack` and `""`: `Of == 300`.
- `TestATypedRowIgnoresTheJudge`: judge closed for everything; an `attack`
  row with a foe in reach is still a candidate.
- `TestHostMustBeJSON`: `{`, `null` and a group carrying `Host` are refused
  with `ErrBadHost`; `{"keep":1}` passes.
- `TestDecideKeepsTheStepWithoutARowUnlessAsked`: positive first (row open:
  state moves); row closed, default: `StateOf` unchanged, `Pick.Entry == -1`;
  row closed, `CommitWithoutRow`: `StateOf` moved.
- `TestNothingRollsWhenNoRowIsOpen`: counting die; closed judge: zero rolls.
- [ ] Tests first; [ ] implement; [ ] delete `move.go`; [ ] run record.

**Verification:** `go -C rpg-toolkit/.worktrees/<wt>/mind/behavior test -race ./...`;
`git -C rpg-toolkit/.worktrees/<wt> grep -n -E '\b(Move|Keep|ErrBadMove)\b' -- mind/behavior`
prints nothing. Tag: Auto Tag cuts `mind/behavior/v0.33.0` (read the tag with
`git tag --points-at <merge sha>`).
**Completion evidence:** tag exists; no consumer breaks (no module pins
v0.32.0: `git grep 'mind/behavior v0.32' -- '*go.mod'` is empty at baseline).
**Done means:** the generic row has one slot for any sender's answer and no
table word.

### S3a: A sender owns its words; a list says its sender

**Delivers:** Law "Lists and words" lines 1 to 3 for validation and both
read-back wordings; "What stays" line 1 (the world declared as a set); R4,
R7; obstacles 5 and 6 (world half).
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter` and its `dungeonspec/readback`.
**Prerequisites:** S1, S2 tagged.
**Files:**
- `enc/go.mod`: `mind/behavior v0.31.0 → v0.33.0`.
- create `enc/sender.go`: the `Sender` contract, `RowWords`, `worldSender`.
- modify `enc/behavior.go`: `BoundBehavior` gains `Lists`; bind
  (`newBehaviorRuntime :88-192`) judges each list by its sender.
- modify `enc/answer.go`: `validateEntry` (`:756-817`) keeps the shared
  checks (weight, loudness, group shape, `when` words, selector rules) and
  asks the list's sender for word legality; the world's word legality for
  `time` moves into `worldSender.CheckRow` unchanged in wording.
- move the world's row wording out of `readback/routinewords.go` (`rowWords
  :346-455`) and `readback/shortwords.go` (`shortRow :52-140`, the word part
  only) into `worldSender.Words`; `readback` composes the generic `when`
  wording (`whenWords`, `shortWhen`, which stay) with the sender's words.
- `dungeonspec/contenthash_test.go`: hash moves (the row gained `Host`).
**Interfaces (produced; consumed by S3b, S5b, S6b, S6c):**
```go
// Sender is everything a reader or the site check asks of the owner of a
// list's answers. The world is one; a game table is another.
type Sender interface {
    Name() SenderName
    Moments() []BeatWord        // the moments it lands (world: machineBeatWords)
    Notices() []string          // number names it may hand (world: none)
    Decode(raw []byte) (json.RawMessage, error) // the dialect hands it a row's own keys as JSON; canonical bytes back (world: refuses, its words are typed)
    CheckRow(row *behavior.Answer) error        // is this answer legal in its lists
    Kind(row *behavior.Answer) string           // mood kind for RowJudge
    Words(in *RowWordsInput) (*RowWords, error) // the answer's words, full and folded
}
type RowWordsInput struct{ Row *behavior.Answer; Who string }
type RowWords struct{ Full, Folded string }

// BoundBehavior
Lists map[behavior.AnswerKey]SenderName `json:"lists,omitempty"` // absent: the world's
```
**Behavior:** every list of a bound routine is judged by its sender's
`CheckRow` plus the shared checks; a list with no entry in `Lists` is the
world's; read-back asks the list's sender for a row's words. For world-only
sites (every site today) every sentence, refusal and compiled byte except the
hash is unchanged.
**Tests:**
- Existing goldens unedited: `go -C …/encounter test ./dungeonspec/readback/...`
  (fold and full read-back testdata) and `./castletest/...`.
- `TestAListWithNoSenderIsTheWorlds`: a routine with no `Lists` binds;
  `BehaviorData` JSON has no `"lists"` key (saves made before S3a load).
- `TestAWorldListRefusesFleeByTheWorldsRule`: fresh bind of `time: [{flee:
  true}]` refused; the error text equals today's ("`flee` answers a social
  verdict, not time").
- `TestReadBackTakesARowsWordsFromItsListsSender`: with a test sender
  registered in the test (`cards`) whose `Words` returns `Full: "plays a
  card"`, a cards list reads back with that text; positive first (the world
  row in the same routine reads back as today).
- `TestTheCastlesContentHashIsPinned` (existing): constant updated, previous
  value recorded as `Old:` with the reason "mind/behavior v0.33.0 adds
  Answer.Host".
- [ ] Tests; [ ] move the wording; [ ] pin; [ ] run record.

**Verification:** `go -C rpg-toolkit/.worktrees/<wt>/rulebooks/dnd5e/encounter test -race ./...`;
`git -C rpg-toolkit/.worktrees/<wt> diff --stat origin/main -- rulebooks/dnd5e/encounter/castletest rulebooks/dnd5e/encounter/dungeonspec/readback/testdata`
prints nothing.
**Done means:** every reader gets a row's words from the list's sender, and
the castle's read-back reads word for word as before.

### S3b: Any sender lands a moment and gets its answer back

**Delivers:** Law "The door" all four lines for any sender; "The sender"
lines 1 to 6; "Lists and words" line 3 (a sender without wording is
incomplete); R1, R2, R5, R11 (first half); obstacles 1, 2, 4, 8, 9, 10, 11,
12. Supersedes rpg-toolkit#2832.
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter`.
**Prerequisites:** S3a; G3 (answered by the design).
**Files:** create `enc/land.go` (public `Land`), test `enc/land_test.go` with
an in-test `cards` sender; modify `enc/encounter.go` (`SetupInput.Senders`,
`NewEncounter :865`), `enc/data.go` (`LoadEncounterInput.Senders`,
`LoadEncounter :3100`), `enc/machinewords.go` (`BeatWord.Sender`; vocabulary
built from every sender's moments), `enc/behavior.go` (the pick rule at
`:117-141` generalised), `enc/answer.go` (`answeredBeatBody :492` gains
`sender`, `moment` and the sender's folded words).
**Interfaces (produced; consumed by S4, S5b, S6c):**
```go
type LandInput struct {
    Creature MemberID
    Sender   SenderName
    Moment   machine.Beat      // one of that sender's Moments
    About    MemberID          // who the moment is about; "" for nobody
    Notices  map[string]int    // added to his view for this landing only
    Die      dice.Roller       // the sender's die; required only when a row is eligible
    Audience []MemberID        // who is told what this landing writes; nil: the record only (G3)
    Open     func(answer json.RawMessage) bool // this landing's "is this row open now"; nil: open
    CommitWithoutRow bool      // G2: the sender's meaning of no row
}
type LandOutput struct {
    Answered bool            // false: no answer
    Answer   json.RawMessage // the row's Host, unread; nil when !Answered
}
func (e *Encounter) Land(in *LandInput) (*LandOutput, error)

// SetupInput.Senders, LoadEncounterInput.Senders []Sender  // the world is implicit
// BeatWord.Sender SenderName                               // "" in machineBeatWords means the world
```
**Behavior:** `Land` refuses (each by its own sentence, wrapping
`ErrBadLanding`): an unknown sender, a moment that sender does not declare, a
non-member, a blank notice name. It builds his facts from his view (S4 makes
this the one view; until then `factsFor`), adds `Notices` to
`Facts.Numbers`, builds `wakeEv{Subject: About}` so a guard's `noted:` reads
the one named, calls `land(picks = moment.Picks)` with a `RowJudge` over
`Open` and the sender's `Kind`, writes state/role-state/answered entries to
`Audience` (nil: record only), opens no act and spends no clock. A creature
bound to no routine, or whose step picks nothing, returns `Answered: false`
with no roll and no error. The answered record carries roll, of, entry,
routine, list, sender, moment and the sender's folded words.
Registration refuses: a second `world`; one moment word declared by two
senders; a `Timed` moment from a non-world sender; a blank notice name.
The pick rule at bind: `pick: L` on beat `B` is legal only when `B` is a
moment with `Picks` of the sender `L` says it holds; a list the bound routine
picks whose rows the sender cannot word (`Words` errors) is refused.
**Tests:**
- `TestALandedMomentStepsHisMachineAndPicksFromTheListItsStepNames`
  (positive): recipe `calm --dealt--> wary, pick: hand`; `hand` from `cards`
  with one host row; `Answer` equals the row's bytes; `StateOf == wary`.
- `TestTheAnswerIsNotCarriedOutByTheWorld`: after the landing, cell, hit
  points and acts unchanged; the next world `time` step picks from `time`.
- `TestOneLandingYieldsOneAnswer`: two routines both pick on `dealt`; one
  answer; the second routine's progress is kept (`Deferred`), one answered
  entry in the record.
- `TestAGuardsNotedReadsTheOneTheMomentNames`: positive: she is named and he
  holds `cheated` about her: the guarded transition fires; named someone
  else: it does not.
- `TestAPickOnAMomentItsSenderDoesNotCarryOutIsRefused`: positive first
  (`pick` on `dealt` binds); `pick` on `peeked` (`Picks: false`) is refused,
  error text names the moment and "is not carried out by cards".
- `TestAWorldMomentCannotPickASendersList`: `on: time, pick: hand` refused
  by its reason.
- `TestASendersListRefusesTheWorldsWords`: positive (host row binds); `hold`
  row in `hand` refused by `cards.CheckRow`'s reason.
- `TestNoticesAreAddedToHisViewNotInPlaceOfIt`: row `when: [{status: drunk},
  {number: {name: pot, at_least: 40}}]`; drunk and pot 40: picked; not drunk,
  pot 40: not eligible.
- `TestTheSenderSaysWhoIsTold` (G3; widening mutant): `Audience: [p1]`, p2
  in sight of the guard: p1's story holds the answered and state entries, p2's
  holds neither; `Audience: nil`: neither does.
- `TestASleepingMachineStillStepsOnASendersMoment`: `WakeIn` armed for round
  10, landing at round 2: the step fires.
- `TestNothingRollsWhenTheSenderClosesEveryRow`: counting die, `Open`
  returns false: zero rolls, `Answered: false`.
- `TestLandRefusesByReason`: unknown sender, unknown moment, non-member,
  blank notice, nil die with an eligible row (`ErrNoRoller`): each on a fresh
  encounter, each asserting its sentence.
- `TestRegistrationRefuses`: the four registration refusals, by sentence.
- `TestALandingSurvivesSaveAndLoad`: land (state → wary), `ToData`,
  `LoadEncounter` with the same senders: `StateOf == wary`; loading without
  `cards` is refused, naming the list and the sender.
- `TestTheLandedPickIsOnTheRecordWithItsArithmetic`: answered entry has
  `roll`, `of`, `entry`, `sender: cards`, `moment: dealt`, the folded words.

**Verification:** encounter suite and castle unedited as in S3a.
**Done means:** any sender given to the encounter can land a moment on a
creature and receives his row's answer, unread, and the world plays as before.

### S4: One view of what he knows, for every door

**Delivers:** Law "The creature's view" both lines; R3 (encounter-answers
R1); obstacle 7.
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter`.
**Prerequisites:** S3b.
**Files:** modify `enc/facts.go` (`factsFor :123-197` replaced by one
projection through `buildMonsterView` (`enc/clocks.go:2384`) with his current
budget on his current clock, then `factsFromView :255`); callers:
`enc/answer.go:207` (Speak's verdict), `enc/answernow.go:92` (until S6b),
`enc/land.go` (S3b), `enc/machine.go:117-140` (the guard's lazy status read).
**Interfaces:** `func (e *Encounter) viewFacts(m *memberRecord) (Facts, error)`
(internal); every door calls it.
**Behavior:** a table, verdict or landing row now sees `HitPoints`, `Threat`,
`CanActivate` and budget-aware `CanAttack`/`CanMove` as a driven turn does.
Verdict rows cannot carry `when` (`answer.go:790-793`) and their words
(`flee`, `fact`, `say`) are not gated, so no spoken answer changes.
**Tests:**
- `TestOneViewForEveryDoor`: same creature, same round: the facts a `time`
  pick reads and the facts a landing reads are equal (compare with
  `Threat` and `Numbers` cleared).
- `TestAHitPointsRowHoldsOnASendersMoment`: positive (3 of 10 hit points,
  row `hit_points: {at_most: 50%}` picked); full hit points: not eligible.
  Fails before (no `HitPoints` in `factsFor`).
- `TestHisViewIsHisOwn` (widening): `fact: vault-code` known to guard B only;
  a row `when: [{fact: vault-code}]` is eligible on B's landing and not on A's.
- Existing, unedited: `castletest/castle_speech_test.go`,
  `castletest/gate_on_tellings_test.go`, every `answer*_test.go`.

**Verification:** as S1. **Done means:** a row means the same thing whoever
asks him.

### S5a: A row can test what he noted about the one a moment names (machine side)

**Delivers:** Law "The door" line 4 second half, rows; R11 (rows); the
generic half.
**Owner:** rpg-toolkit, `mind/behavior`.
**Prerequisites:** S2 tagged.
**Files:** `mind/behavior/table.go` (`When.Noted`, `Facts.NotedAbout`,
`conditions()`, `Validate`, `holds`); test `mind/behavior/noted_test.go`.
**Interfaces:**
```go
// When
// Noted holds when he has noted this topic about the one the moment is
// about (Facts.NotedAbout). A moment that names nobody holds nothing.
Noted Name `json:",omitzero"`
// Facts
NotedAbout []Name `json:",omitempty"` // topics he holds about the moment's one; nil when it names nobody
```
**Tests:** `TestANotedRowHoldsOnlyForATopicHeldAboutTheOneNamed` (positive
`["cheated"]` holds; `["owes"]` does not; nil does not);
`TestNotedIsOneCondition` (`noted` with `fact` in one `When` is refused by
the existing one-condition rule).
**Verification:** module tests; tag `mind/behavior/v0.34.0`.
**Done means:** the generic row can ask a question about a named topic
without knowing what any topic means.

### S5b: Rows test what he noted about the one a moment names (encounter side)

**Delivers:** R11 rows; walkthrough step 6.
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter` and `dungeonspec`.
**Prerequisites:** S4 (rpg-toolkit#2841), S5a tagged (`mind/behavior/v0.34.0`, B11).
**As built that binds it:** B1 (the facts reach `landMoment` through
`landWith.facts`, for world moments and `Land` alike), B11 (the pin alone
moves the hash aca6cca… → a4878fa…; read-back owes `noted` its words).
**Files:** `enc/go.mod` → `mind/behavior v0.34.0`; `enc/facts.go` (the one
view fills `NotedAbout` from his own holdings about `moment.about`, the same
holder query `recognizes` (`enc/recognition.go:613`) asks); `enc/answer.go`
`validateWhenWords` (a `noted` row is legal only in a list every picking
moment of which `Names`, mirroring `guardWordsOf` `enc/machine.go:411`);
`dungeonspec/grammar.go` (row `when: [{noted: <topic>}]`); `readback`
(`whenWords`/`shortWhen`: full "if he has noted `cheated` about the one the
moment is about", folded "noted cheated about them"); hash moves.
**Tests:**
- `TestARowTestsWhatHeNotedAboutTheOneTheMomentNames` (world moment `seen`,
  so it ships useful before the table): positive, he holds `cheated` about
  her and sees her: the `noted` row is picked; seeing someone else: not
  eligible.
- `TestANotedRowOnAMomentThatNamesNobodyIsRefused`: positive (list picked on
  `seen` binds); picked on `time`: refused, naming `time` and "names nobody".
- `TestWhatHeNotedIsHisOwn` (widening): B holds the topic, A does not: A's
  row false.
- `TestTheDialectWritesNoted` and `TestNotedReadsBackFullAndFolded`.
- castle unedited; `castleContentHash` updated with `Old:` ("When.Noted").
**Done means:** a guard's row, not only his step, can ask whether he has
noted something about the one in front of him.

### S6a: The table's words and tellings (the rules side of the second sender)

**Delivers:** Law "The table as a sender" lines 1 to 8; R8, R10, R11 (each
telling a moment), R12/R13 retired in tableplay. Supersedes rpg-toolkit#2833.
**Owner:** rpg-toolkit, `rulebooks/dnd5e` (`tableplay`).
**Prerequisites:** none (no new import; `tableplay` stays free of `mind/*`
and of the encounter).
**Files:**
- create `tableplay/teller.go` (`Teller`, `Telling`, `Told`),
  `tableplay/answer.go` (the table's answer type, `DecodeAnswer`, canonical
  encoding, `AnswerWords`, `AnswerOpen`), `tableplay/moments.go` (moment and
  notice words with full and folded text).
- modify `tableplay/guard.go` `playOn` (`:105-187`): `dealt` told before his
  first roll of a hand (replaces the `kept == 0` watch decision at `:143`);
  `rolled` told to him alone after the roll goes under the cup (replaces
  `decider.Way` at `:125`), its answer drives turn and keep; no answer: keep
  by `guardPicks` (best-two), no turn, no watch.
- modify `tableplay/watch.go` (`guardWatches :370`, `guardTurns :410`) to
  take the decoded answer instead of a `Way`; `tableplay/sitting.go`
  (`record :55`) tells `sat` to each seated guard about the sitter and
  `caught` to each guard among a caught turn's `StepNote.Holders` about the
  turner.
- delete `tableplay/decider.go`, `tableplay/ways.go` and their tests
  (`decider_test.go`, `ways_*_test.go`), `Game.knowsWay`/`picksFor` and
  `WayDef` on the game's settings (`settings.go`).
**Interfaces (produced; consumed by S6c):**
```go
type Moment string // placeholders: the table names its words here
const (MomentDealing Moment = "dealing"; MomentDealt Moment = "dealt"; MomentTurn Moment = "turn"; MomentRolled Moment = "rolled"; MomentCaught Moment = "caught"; MomentSat Moment = "sat")

type Telling struct {
    Member  string          // the guard seat told
    Table   string
    Moment  Moment
    About   string          // who it is about; "" for nobody (dealt, rolled)
    Numbers map[string]int  // a fresh map per telling: HandedNumbers()
    Asks    bool            // the table will carry out an answer to this telling
}
type Told struct {
    Answer    json.RawMessage // nil: no answer
    CannotAct bool            // D2: the seat's creature cannot act (down, or in a fight): at `dealing` he is not dealt in; at `dealt` or `turn` he folds for the hand
}
type Teller interface{ Tell(ctx context.Context, in *Telling) (*Told, error) }

// Answer is the table's answer (placeholders): exactly one keep form, an optional turn, an optional watch.
type Answer struct {
    Keep  *Keep  `json:"keep,omitempty"`  // {best:N} | {best_scores:K} | {faces:[...]}
    Turn  string `json:"turn,omitempty"`  // "worst"
    Watch bool   `json:"watch,omitempty"`
}
func DecodeAnswer(raw []byte) (json.RawMessage, error) // canonical bytes; refusal sentence wraps ErrBadAnswer
func AnswerWords(raw json.RawMessage) (full, folded string, err error) // B6: clauses, lower case, no subject, no stop
func AnswerOpen(raw json.RawMessage, numbers map[string]int) bool    // B3: openness from the answer and the handed numbers only
func Moments() []MomentWord

// D1: the sender's words are built from the games the table referees.
type Words struct{ /* the games by id, and each seat's game by member */ }
func NewWords(in *NewWordsInput) (*Words, error) // NewWordsInput{Games: map[string]GameRules; Seats: map[string]string /* member → game id */}
func (w *Words) Notices() []string                                   // exact: pot, stake, kept, dice_left, turns_left, roll, best_showing, showing.1..showing.<sides> of every game
func (w *Words) CheckRow(raw json.RawMessage, member string) error   // level 1 when member is "" or seated nowhere (shape; possible on SOME game); level 2 against his seat's game
```
Notices (from the draft `tableplay/mover.go:85-100 @ b7e3bfa9`): `pot`,
`stake`, `kept`, `dice_left`, `turns_left`, `roll`, `best_showing`, and
`showing.<face>` declared face by face from each game's `sides` (D1). Moments:
`dealing` is told to each guard seat before his stake is taken, and `turn`
before every roll he makes, as a player is told the turn passing to him (D2);
neither picks.
**D2 at the deal:** `Deal` (`tableplay/moves.go:59-123`) tells each guard seat
`dealing` before the stakes are taken (`:101-108`); a `Told{CannotAct: true}`
leaves him out of `in2` (no purse change, no dice) and records a new
`StepNotDealt` (`not_dealt`, `Seat` set, told to every seat). If fewer than
two seats are then dealt in, the deal is refused as today (`ErrNotEnoughSeats`).
**D2 in the play loop:** a `Told{CannotAct: true}` at `dealt` or `turn` folds
his seat for the hand through `FoldSeat`'s path (`w.table.Fold`, `w.record`,
his cup cleared; `tableplay/tools.go:84-118`); nothing is rolled for him and
the turn passes. Either way he keeps his seat and purse and is dealt in again
at the next deal where he can act.
**As built that binds it:** B2 and B3 (no per-landing openness: the table
decides openness from the answer and the numbers it handed, so the uses of a
turn cheat left this hand travel as the `turns_left` notice and `AnswerOpen`
reads it); B4 (`dealt` and `rolled` declare `Picks: true, StepStands: true`;
`caught` and `sat` declare `Names: true, Picks: false`; none is `Timed`);
B5 (the answer legality is asked of leaf rows only); B6 (every answer form
has a clause in full and folded, checked per row at bind); B8 (a notice is
refused unless declared by exact name, and one telling is never made inside
another).
**Behavior:** `AnswerOpen` at `rolled`: a `turn` answer is open only while
`turns_left` is above zero; keep and watch are open. An answer that does not
decode, or that `AnswerOpen` rejects, ends the verb with `ErrBadAnswer`
before any die rolls. A nil `Teller` means no seat answers
(best-two, as every guard has played since the table began).
**Tests:**
- `TestTheDefaultHandIsUnchanged`: existing `golden_hand_test.go` with
  `testdata/default-hand.golden.json` **unedited**, run with a nil `Teller`.
- `TestAGuardWatchesWhenHisAnswerToTheDealSaysSo`: positive (answer
  `{"watch":true}`: a `watched` step); no answer: none.
- `TestAGuardKeepsByHisAnswerToHisRoll`: rolled faces `[3,3,5,1,6]`, answer
  `{"keep":{"faces":[3]}}`: kept `[3,3]`; the telling carried
  `showing.3 == 2`, `dice_left == 5`.
- `TestHisRollIsToldToHimAlone` (widening): the `rolled` step's `Told` is
  `[guard]`; a player seat's view never holds the guard's unshown faces.
- `TestATurnIsClosedWithNoUsesLeft`: positive (`turns_left` 1: `AnswerOpen`
  true); `turns_left` 0: false; a fake teller answering `turn` anyway: `ErrBadAnswer`, roller
  call count unchanged.
- `TestAnAnswerTheTableCannotReadEndsTheVerbBeforeAnyRoll`.
- `TestACatchIsToldToTheGuardWhoCaughtNamingTheTurner`: positive (a guard
  in `Holders` is told `caught` about her); a guard not in `Holders` is not.
- `TestSomeoneSatDownIsToldToEveryGuardSeated`.
- `TestASeatThatCannotActIsNotDealtIn` (D2): positive first (an able guard
  told `dealing` is dealt in: his purse falls by the stake, the pot holds it);
  a teller answering `CannotAct` at `dealing`: he is not in the hand, his
  purse is unchanged, no die is rolled for him, a `not_dealt` step is told to
  every seat, and the pot equals the stakes of those dealt in plus the carry;
  at the next deal, able again, he is dealt in.
- `TestASeatThatCannotActFoldsAndNothingRolls` (D2): positive first (an able
  guard told `turn` rolls and keeps); a teller answering `CannotAct` at
  `turn`: a `folded` step told to the whole table, roller call count
  unchanged, the turn passes, his stake stays in the pot; at `dealt`: the same.
- `conservation_test.go` gains a seat not dealt in and a seat folded at its
  turn: coins over purses, wallets, pot and carry are unchanged.
- `TestTheNoticesAreTheGamesOwnFaces` (D1): a 6-sided and a 4-sided game:
  `showing.6` declared, `showing.7` not; `CheckRow` of `keep: {faces: [6]}`
  passes for a member at the 6-sided table, is refused for one at the
  4-sided table naming the die, and passes at level 1 (some game has a 6).
- `TestEveryAnswerFormHasWordsFullAndFolded`; `TestDecodeIsCanonical`
  (reordered keys give identical bytes).

**Verification:** `go -C rpg-toolkit/.worktrees/<wt>/rulebooks/dnd5e test -race ./tableplay/...`;
`git … grep -n -E 'Decider|WayDef|\bWay\b' -- rulebooks/dnd5e/tableplay` empty.
Tag: `rulebooks/dnd5e` minor.
**Done means:** the table tells each guard what a player in his seat would be
told and carries out his answer by its own rules, with no ways on the game.

### S6b: The side door leaves; a non-world list in the author's file

**Delivers:** Law "The machine" line 4 (`play` leaves), "The table" lines 3
and 5 (no ways on the game; no state names a list), "Lists and words" lines
1 and 2 for non-world senders; R13, R24; obstacles 3, 6 (the 15 `table`
sites).
**Owner:** rpg-toolkit, `rulebooks/dnd5e/encounter` (+ `dungeonspec`, `readback`).
**Prerequisites:** S5b; G1 (taken, the lead's call); G4 (ruled, R25).
**As built that binds it:** B5 (groups are the encounter's; the exported
`GroupChecker` becomes the world's private call here unless something else
implements it), B10 (`readback.OfWith` and its `SenderSet` already exist;
this slice adds `dungeonspec.LoadWith` and `MachineWordsWith` only).
**D1 here:** `CheckRowInput.Creature`; `CheckBehaviorsInput.Senders` and
`.Creature`, passed by `dungeonspec/behaviors.go:478` (per creature) and not
by `:358` (per definition); `enc/field.go:1266` passes `in.ID`;
`LoadInput.SendersFor` and `OfInput.SendersFor`; `gameTablesOf` moved ahead
of behaviour lowering in `CompileSingleRoom` (`single_room_compile.go:253,
:394`). **D2 here:** `Land`'s down and off-clock refusals
(`enc/land.go` `checkLanding`) also wrap a new `ErrCannotStep`.
**R25 in the dialect:** a list states its sender (`<name>: { from: <sender>,
rows: [...] }`), a plain list is the world's; a bundle may state its own
sender, and a bundle that states one is checked and read back before it is
placed and is refused when used in a list of another sender; a step that
picks a stated list on another sender's moment is refused at the site check
(the encounter's bind rule from S3b, now reached from the author's file).
**Files:**
- delete `enc/answernow.go` and its tests; `enc/table.go`: remove
  `AnswerTable`, `TableKeys = []AnswerKey{AnswerTime}`; `enc/answer.go`
  `validateEntry`: the `play` and `table` branches go; `enc/behavior.go`: the
  state-named list check (`:117-128`) and `playLists` (`:149-172`) go;
  `answerRows`/`answerSource` go.
- `dungeonspec`: delete `ways.go` (`BuiltInWays`), `table_numbers.go` (the
  mirror of `HandedNumbers`, now the sender's `Notices`); `game_tables.go`
  ways (`:410-420, :526, :551`); `grammar.go` `play` (`:1108-1110`) and
  `table` key (`:1265, :1365, :1381`); `behaviors.go:1152,1184`;
  `single_room_site.go:358`; `compile.go:1607`; `spec.go` `play` row field
  and state `answers:`; add `retired_words.go` entries: `play` on a row,
  `answers` on a state, `ways` on a game, each saying where it went ("a style
  is a bundle of the table's rows on the NPC").
- `dungeonspec`: list `from:` and a non-world row's keys → `Sender.Decode`
  (G4); `LoadWith` (G1).
- `readback`: delete `game_ways.go`, `ways.go` and their tests; `routines.go:87`.
- `enc/machinewords.go`: `MachineWordsWith(senders)` (G1).
- delete fixtures/tests: `dungeonspec/play_test.go`, `state_play_test.go`,
  `readback/testdata/fold-play-site.yaml` (rewritten as a `from: <test
  sender>` fixture), the game-ways read-back tests.
**Interfaces:** as G1's recommendation; `Sender.Decode` from S3a.
**Tests:**
- `TestPlayIsRefusedByNameWithWhereItWent`,
  `TestAStateNamingAListIsRefusedByName`, `TestWaysOnAGameAreRefusedByName`:
  each a fresh compile, each asserting its sentence.
- `TestAListFromASenderDecodesItsRowsByThatSendersWords` (test sender in the
  dungeonspec test package): positive; the compiled row's `Host` equals the
  sender's canonical bytes.
- `TestASendersListRefusesAWorldWord`.
- `TestASiteWithASendersListLoadsOnlyWithThatSenderGiven`: `Load(raw)`
  refused naming the list and the sender; `LoadWith` with it: loads.
- `TestReadBackSaysASendersRowInItsWords` (full and folded).
- `TestASeatedCreaturesRowsAreJudgedAgainstHisSeat` (D1, test sender built
  from tables): positive (his seat's game allows the row: compiles); the same
  definition on a creature at another table whose game does not: refused at
  his `behaviors` path, by the sender's reason; unplaced definition: level 1.
- `TestTheSendersAreBuiltFromTheSitesTables`: `SendersFor` is called once,
  with the compiled tables equal to `Compiled.GameTables`.
- `TestLandSaysWhenTheCreatureCannotStep` (D2): positive (an able guard
  lands); down: `errors.Is(err, ErrCannotStep)` and `ErrBadLanding`, the
  sentence names "down"; in a fight: the same, naming the fight; an undeclared
  moment is `ErrBadLanding` and not `ErrCannotStep`.
- `TestABundleStatesWhoseWordsItHolds`: positive (a `from: <test sender>`
  bundle reads back unplaced in that sender's words); used in a world list:
  refused by its reason.
- `TestAStepPickingAStatedListOnAnotherSendersMomentIsRefused`: positive
  (picked on the stated sender's moment: compiles); on `time`: refused,
  naming the list, its sender and the moment.
- `TestTheSideDoorIsGone`: `git grep -n -E 'AnswerNow|AnswerTable|BuiltInWays|playLists'`
  in the module prints only `retired_words.go` lines (run in verification).
- castle unedited; hash may move if the compiled game loses its ways field:
  recorded with `Old:`.
**Done means:** the table's side door, `play`, ways on the game and a state
naming a list are refused by name, and a list from another sender compiles
and reads back in that sender's words.

### S6c: The table tells NPC seats through the door (session wiring)

**Delivers:** Law "The table as a sender" lines 2, 4 and 5 end to end;
scenarios 1 and 2 in the session; R8, R9, R11.
**Owner:** rpg-toolkit, `rulebooks/dnd5e/session`.
**Prerequisites:** S6a and S6b tagged; G2 (answered by the design: the table declares `StepStands: true` on its picking moments, see "As built").
**Files:**
- `session/go.mod`: encounter → S6b tag; `rulebooks/dnd5e` → S6a tag;
  `mind/behavior v0.34.0`; `mind/machine v0.4.0`.
- create `session/senders.go`: `tableSender` (implements `encounter.Sender`
  over `tableplay.Moments`, `HandedNumbers`, `DecodeAnswer`, `AnswerWords`;
  `Open(row, facts)` = `tableplay.AnswerOpen(row.Host, facts.Numbers)`;
  `CheckRow` judges a leaf row's `Host` only; `Kind` returns `""`),
  built per site (D1, below).
- create `session/table_teller.go`: `tableTeller` implements
  `tableplay.Teller` by `enc.Land(&encounter.LandInput{Creature, Sender:
  "table", Moment, About, Notices: Numbers, Die: the verb's dice seam,
  Audience: the step's told members (record only when the step is record
  only)})`. No openness or no-row field is passed: openness is the sender's
  `Open` (B3) and "his step stands" is declared on the moment (B4, G2). A
  refusal that `errors.Is(err, encounter.ErrCannotStep)` returns
  `Told{CannotAct: true}`; any other refusal ends the verb (D2).
- `session.SendersFor(tables []dungeonspec.CompiledGameTable)
  ([]encounter.Sender, error)` builds `tableSender` from `tableplay.NewWords`
  (D1); launch and restore call it with `dungeon.GameTables`
  (`session/launch.go:543`).
- after every landing the session takes the creature's due statuses, as it
  does after a world step (B12); a state entered through a landing has its
  outcomes told to the landing's audience (B7).
- delete `session/table_decider.go`, `table_decider_test.go`,
  `table_guard_ways_test.go`.
- modify `session/launch.go` (`:476` `NewEncounter`; the restore path's
  `LoadEncounter`): pass `SendersFor(dungeon.GameTables)`; drop the ways mapping.
- modify `session/table_move.go` (`:268, :286`, and the other verbs passing a
  `Decider`): pass `Teller: tableTeller{…}`.
- migrate `session/testdata/table-games-site.yaml` and the ways fixtures to
  bundles of `from: table` lists.
**Tests:**
- `TestAGamblerKeepsByHisRollFromABundleOnHim` (scenario 1): a gambler with
  `use: threes-gambler` (rows `- { when: [{number: {name: showing.3,
  at_least: 2}}], keep: {faces: [3]} }`, `- { keep: {best: 2} }`), recipe
  `on: rolled → pick: hand`; scripted dice with two 3s: kept the threes;
  with one 3: the first row is not eligible and he keeps best-two. Asserts
  `git grep` of `mind/` for table words is empty (run in verification).
- `TestACaughtCheaterIsWatchedForAtTheNextDeal` (scenario 2a): she turns, the
  guard beats the cheat; `caught` about her lands and steps him `calm → wary`;
  at the next deal his `wary` state picks `watch-hand` and a `watched` step
  is in the record. Positive first for the absence: a second guard who did
  not beat the cheat stays `calm` and does not watch.
- `TestAGuardAtAnotherTableWhoWasToldWatchesForHerWhenSheSitsDown` (scenario
  2b): a witness tells guard 2 `cheated` about her (existing telling); she
  sits at table 2; `sat` about her fires his `noted: cheated` transition; at
  the deal he watches. A guard who was not told stays `calm`.
- `TestAGuardWithNoRowsPlaysAsEveryGuardAlwaysHas`: the existing player-path
  pin (`session/table_playerpaths_test.go:23`,
  `testdata/player_paths_cup_watch_turn_spot.sha256`) for sites with no table
  lists are unchanged: no landing rolls a die when nothing is eligible.
- `TestTheRolledMomentTellsNobodyElse` (widening): the guard's `rolled`
  landing writes no entry any player's story holds.
- `TestAHandSavedMidwayResumesWithHisState`: deal (guard → `wary`), save,
  reload, roll: his pick reads `wary`.
- `TestAVerbThatFailsAfterALandingSavesNothing`: scripted roller error after
  the `dealt` landing; reload: guard `calm`.
- `TestTheSameSaveReplaysTheSameHand`: two replays of one save with the same
  dice give byte-identical records (die order).
- `TestAGuardWhoCannotActSitsOutTheDeal` (D2, the bug this closes): positive
  first (an able guard is dealt in and plays); down at the deal: every seat is
  told `not_dealt`, his purse is unchanged, no die rolled for him (dice stream
  position unchanged), the pot is the others' stakes plus the carry; in a
  fight: the same; up again at the next deal: dealt in.
- `TestAGuardWhoCannotActFoldsHisSeat` (D2): dealt in, then down when his
  turn comes: a `folded` step every seat is told, no die rolled for him, the
  hand goes on, coins conserved; in a fight: the same.
- `TestAStateEnteredAtTheTableIsToldOnlyToTheTablesAudience` (widening, B7):
  a state with an outcome entered on `dealt`: the seats told the deal hold it,
  a player across the room does not.
- `TestEveryLandingLeavesItsTrace` (B9): a landing with no routine and one
  with no open row each leave a record-only trace; no player's story holds it.
- Existing, unedited: `table_record_audience_test.go`,
  `table_step_audience_internal_test.go`, `table_sight_internal_test.go`,
  `table_note_test.go`, `table_cheat_test.go`.
**Verification:** `go -C rpg-toolkit/.worktrees/<wt>/rulebooks/dnd5e/session test -race ./...`.
**Done means:** an NPC at a table plays from his own machine, told what a
player would be told, and a caught cheater is watched for at that table and
at another whose guard was told.

### S6d: Senders served and walked (protos, then rpg-api)

**Delivers:** scenarios 1 and 2 on a running stack; scenario 4 read-back
half; the table's moments in the studio's machine words.
**Owner:** rpg-api-protos (`dnd5e/api/authoring/v1alpha1/service.proto`),
rpg-api.
**Prerequisites:** S6c tagged.
**Files:**
- protos: `BeatWord` (machine words message, `service.proto:697-750`) gains
  `string sender` and `bool step_stands` mirroring `encounter.BeatWord.Sender`
  and `.StepStands` (B4, B12); merge so CI publishes bindings.
- rpg-api: `go.mod` pins (session S6c, encounter S6b, `rulebooks/dnd5e` S6a,
  `mind/behavior v0.34.0`, protos); `internal/sessionworld/sessionworld.go:78`
  → `LoadWith(&LoadInput{Raw, SendersFor: session.SendersFor})`; `internal/dungeons/registry.go:603` →
  `readback.OfWith(&OfInput{Raw, SendersFor: session.SendersFor})` (exists since S3a, B10; `SendersFor` from S6b); `get_machine_words.go:31-110` →
  `MachineWordsWith(session.SendersFor(nil))` and map `Sender` and `StepStands`;
  the public behaviour check is given the senders' naming moments (B12).
- rpg-api tests: migrate
  `internal/integration/session/table_guard_machine_acceptance_test.go` and
  `testdata/table-guard-machine-site.yaml` to a `from: table` list; create
  `internal/integration/session/table_caught_cheater_acceptance_test.go` over
  `testdata/table-games-walk.yaml` extended with a second table and a
  watching guard.
**Tests:** `TestTheCaughtCheaterIsWatchedForAtBothTables` (acceptance, the
event stream each player receives); `TestAGamblerKeepsByHisRoll`
(acceptance); `TestMachineWordsServeTheTablesMoments` (handler: `dealt` with
`sender: table`; positive first that the world's `time` is served with
`sender` empty or `world`); `TestReadBackOfATableListSaysTheTablesWords`.
**Verification:** `make -C rpg-api/.worktrees/<wt> pre-commit` and
`make -C rpg-api/.worktrees/<wt> test-integration`; `scripts/dev-env.sh up`
on the laptop stack; the walk on :3030.
**Done means:** on the running stack a player can turn a die, be caught, and
be watched for at the next deal and at another table, and the studio's read-back
shows the guards' table rows in the table's words.

### S7: `play` and `State.Answers` leave the generic modules; repins

**Delivers:** Law "The machine" lines 3 and 4 fully (no sender's word in
`mind/*`); R24 complete; D3 (no path into his machine bypasses the door).
**Owner:** rpg-toolkit `mind/behavior`, `mind/machine`; then pin bumps.
**Prerequisites:** S6b merged (the encounter no longer writes `Play` or reads
`State.Answers`).
**Files:** `mind/behavior/answer.go` (`Play` and its doc), `table.go` temper
note `:1044-1045`; `mind/machine/recipe.go:43-51` (`State.Answers`),
`compile.go:114-120`, `answers_test.go` (delete). Then `enc/go.mod`
(both pins; hash moves, `Old:` recorded), `session/go.mod`, rpg-api `go.mod`.
D3: `enc/moment.go` `landWith` gains `instance string` (step only that
instance); `completeBehaviorWork` (`enc/behavior_work.go:198`) calls
`landMoment` with the completion beat as an observe-only world moment for
`work.Instance`, in place of its direct `composer.Observe`; behaviour unchanged.
**Tests:** module tests; encounter castle unedited; `git grep -n -E
'\bPlay\b|Answers' -- mind/` prints nothing. D3: every `behavior_work*_test.go`
and the recorded-roller replays pass unedited; `git grep -n 'composer.Observe('`
in `enc/*.go` (not tests) prints only `enc/moment.go`.
**Done means:** the generic modules hold no table word and no list named for
a sender. Pin bumps skip the review round (rpg-project CLAUDE.md).

### S8: The run view reads the sender's words (web)

**Delivers:** scenario 4 run-view half; the parts of rpg-dnd5e-web#1554 that
survive. The editor half is **blocked on Open 7 (R22)**.
**Owner:** rpg-dnd5e-web, `src/concepts/encounter-studio/`.
**Prerequisites:** S6d on the stack.
**Files:** from #1554, keep and rebase onto dev: `runTimeline.ts` (a state
change on the timeline), `machineView.ts` (the current-state mark),
`spokenTo.ts`; drop `gameWays.ts`, `tableAsk.ts` and every reader of
`game-way`, `play`, `plays from`, `list === 'table'`; create
`answeredRow.ts`: an `answered` record entry names `routine`, `list`,
`entry`, `sender` and carries the sender's folded words; the run view shows
those words and links the row's read-back sentence from the `ReadBack`
(`routine.row` statements), with no branch on the sender.
**Tests (vitest):** `answeredRow.test.ts` (an entry from `sender: table` and
one from `world` render through the same path; positive first);
`runTimeline.test.ts` (state change shown); a guard test that
`git grep -n -E "game-?way|'play'|plays from" src/concepts/encounter-studio`
is empty.
**Verification:** `npm --prefix rpg-dnd5e-web/.worktrees/<wt> run ci-checks`
and `npm --prefix … run test:run` under Node 22 (two script tests fail on the
laptop's Node 22.16; the CI gate is the record, workspace memory).
**Done means:** the studio's run view shows what a guard answered at the
table in the table's own words, the same way it shows a world pick.

### S9: Playtest

The operator's checklist on :3030 (story #1583 scenarios):
- [ ] A gambler keeps the threes when he rolls two of them, and plays best-two otherwise.
- [ ] Turn a die in front of a guard who beats the cheat: at the next deal he watches.
- [ ] Sit at the other table after a witness told its guard: he watches for you.
- [ ] Walk the castle gate as before: the gate guards behave exactly as they did.
- [ ] Open the studio on the walk site: the guards' table rows read in the table's words; the run view shows each answer.

## Requirement coverage

| Design Law line (design.md) | Slice | Proof |
|---|---|---|
| A sender lands a moment; machine steps; firing step may pick | S1 (world), S3b (any), S6c (table) | `TestLandReturnsThePickWithoutExecutingIt`; `TestALandedMomentStepsHisMachineAndPicksFromTheListItsStepNames` |
| The answer goes back to the sender that landed it, to no other | S3b | `TestTheAnswerIsNotCarriedOutByTheWorld`; `TestAWorldMomentCannotPickASendersList` |
| One landing, at most one answer, to one sender | S3b | `TestOneLandingYieldsOneAnswer` |
| A moment says who it is about; steps and rows test what he noted | S1/S3b (steps), S5b (rows) | `TestAGuardsNotedReadsTheOneTheMomentNames`; `TestARowTestsWhatHeNotedAboutTheOneTheMomentNames` |
| A sender owns its words (moments, notices, answers, legality, words) | S3a contract, S6a table | `TestReadBackTakesARowsWordsFromItsListsSender`; `TestEveryAnswerFormHasWordsFullAndFolded` |
| A sender owns die, telling, time, no-answer, carrying out | S3b, S6a, S6c | `TestTheSenderSaysWhoIsTold`; `TestNothingRollsWhenTheSenderClosesEveryRow`; S6c scenario tests |
| A sender never knows how he chose | S3b | `LandOutput` carries only `Answered` and `Answer` (review checks the type) |
| A sender answers "open now" and "kind for mood" | S2, S3b, S6a | `TestAHostRowIsAbsentWhenTheJudgeSaysClosed`; `TestAHostRowLoadsByTheKindTheJudgeNames`; `TestATurnIsClosedWithNoUsesLeft` |
| Any moment may pick; carrying out is the sender's call | S3b | `Picks` per sender moment; `TestALandedMoment…` |
| A pick no sender will carry out is refused at the site check | S3b, S6b | `TestAPickOnAMomentItsSenderDoesNotCarryOutIsRefused` |
| Machine owns state, steps, list, weighted pick | already true: `mind/behavior/composer.go:265-321` | castle unedited |
| Machine reads no answer; carries it as data | S2 | `TestAHostRowIsPickedAndCarriedUnread` |
| No sender's word in the generic module; dice answer replaced | S2 (`Move`), S7 (`Play`, `State.Answers`) | S2 and S7 `git grep` checks |
| `play` leaves with the side door | S6b, S7 | `TestPlayIsRefusedByNameWithWhereItWent` |
| One view, for every sender | S4 | `TestOneViewForEveryDoor`; `TestHisViewIsHisOwn` |
| A sender's notices are added, not replacing his view | S3b, S4 | `TestNoticesAreAddedToHisViewNotInPlaceOfIt` |
| A list says which sender's answers it holds | S3a (compiled), S6b (dialect, G4) | `TestAListWithNoSenderIsTheWorlds`; `TestAListFromASenderDecodesItsRowsByThatSendersWords` |
| Validation, read-back, editor, run view take words from the sender | S3a (validation, read-back), S6b/S6d (table read-back), S8 (run view); editor: **blocked, Open 7** | readback goldens unedited; `TestReadBackSaysASendersRowInItsWords`; `answeredRow.test.ts` |
| A sender without wording is incomplete | S3b | bind refuses a list whose rows its sender cannot word |
| The table referees, rolls for every seat, records turns, tells each what they could see | already true: `tableplay/steps.go` `Told` (`:94`), `guard.go:154-166`; kept in S6a | `TestHisRollIsToldToHimAlone`; session audience tests unedited |
| An NPC seat is told what a player would be; each telling a moment | S6a, S6c | `TestSomeoneSatDownIsToldToEveryGuardSeated`; S6c scenario 2 tests |
| A style is a bundle of rows; the game holds no ways | S6a, S6b, S6c | `TestWaysOnAGameAreRefusedByName`; `TestAGamblerKeepsByHisRollFromABundleOnHim` |
| His machine is his style; each NPC's machine his own | already true: one composer per member (`enc/behavior.go:79-86`) | S6c scenario 2a's second guard stays calm |
| A hand moment wakes his machine; the firing step picks; no state names a list | S6c, S6b, S7 | `TestAStateNamingAListIsRefusedByName` |
| Moments, notices, answers named (placeholders) | S6a | S6a tests name each |
| The world is a sender; its acts stay typed, declared as its set | S1, S3a (`worldSender`) | castle unedited; `TestAWorldListRefusesFleeByTheWorldsRule` |
| The world keeps its rule on which moments act | already true: `machinewords.go:424-471`, `wakebeats.go:543`; kept in S1/S3b | castle unedited |

**Story scenarios.**

| Scenario (#1583) | Made true by | Shown by |
|---|---|---|
| 1. A gambler whose rows react to his roll, styled by a bundle, no table word in `mind/*` | S2, S6a, S6c, S7 | `TestAGamblerKeepsByHisRollFromABundleOnHim`; S6d `TestAGamblerKeepsByHisRoll`; S7 grep; S9 |
| 2. The caught cheater at this table and another | S3b, S5b, S6a, S6c | S6c scenario 2 tests; S6d acceptance; S9 |
| 3. Gate guard unchanged; castle tests unedited | every toolkit slice | `encounter/castletest` unedited in each PR's diff; S9 |
| 4. Read-back, editor and run view show a new sender's rows with no per-sender code | S3a, S6b, S6d (read-back), S8 (run view); editor **blocked on Open 7** | `TestReadBackSaysASendersRowInItsWords`; `answeredRow.test.ts`; S9 |

## Provider/consumer seams

| Provider (task, module) | Consumer (task, file:line where called) | Contract | Availability | Proof |
|---|---|---|---|---|
| S1 `land` (encounter) | S1 `enc/behavior.go:314` (Decide in `selectDecision`), `enc/wakebeats.go:534` (`react`'s Observe); S3b `enc/land.go` | `(m, moment, facts, die, picks) → landed`; executes nothing | same module, same PR | castle unedited; `TestLandReturnsThePick…` |
| S2 `Answer.Host`, `RowJudge`, `CommitWithoutRow` (mind/behavior v0.33.0) | S3a `enc/answer.go` (`validateEntry`), S3b `enc/land.go` (DecideInput) | opaque bytes; `Open(row, facts)`, `Kind(row)`; `Entry == -1` is no row | tag before S3a pins | S2 tests; S3b `TestNothingRolls…` |
| S3a `Sender` (encounter) | S3a `readback/routinewords.go` (`rowWords` call site) and `shortwords.go` (`shortRow`); S3b registration; S6c `session/senders.go` (implements) | `Name, Moments, Notices, Decode, CheckRow, Kind, Words` | S3a tag | `TestReadBackTakesARowsWordsFromItsListsSender`; S6c compile |
| S3b `Land` (encounter) | S6c `session/table_teller.go` (`Tell` calls `enc.Land`) | `LandInput → LandOutput{Answered, Answer}`; no `(nil, nil)` | S3b tag via S6b pin | S3b tests; S6c scenario tests |
| S3b `SetupInput.Senders`, `LoadEncounterInput.Senders` | S6c `session/launch.go:476` and the restore call of `LoadEncounter` | `[]Sender`, world implicit | S6b tag | `TestALandingSurvivesSaveAndLoad`; `TestAHandSavedMidwayResumesWithHisState` |
| S4 `viewFacts` (encounter) | `enc/answer.go:207`, `enc/land.go`, `enc/machine.go:117-140` | one projection | same module | `TestOneViewForEveryDoor` |
| S5a `When.Noted`, `Facts.NotedAbout` (v0.34.0) | S5b `enc/facts.go` (fills), `dungeonspec/grammar.go` (writes) | topic names; nil = names nobody | tag before S5b | S5b tests |
| S6a `Teller`, `Telling`, `Told` (dnd5e) | S6a `tableplay/guard.go:125,143`, `tableplay/sitting.go:55` (calls); S6c `session/table_teller.go` (implements) | per telling; nil `Answer` = no answer | S6a tag | S6a fake-teller tests; S6c scenario tests |
| S6a `DecodeAnswer`, `AnswerWords`, `Moments`, `HandedNumbers` | S6c `session/senders.go` (`tableSender`) | canonical bytes; full/folded | S6a tag | `TestDecodeIsCanonical`; S6d read-back test |
| S6b `LoadWith`, `MachineWordsWith` (G1); S3a `OfWith` (B10) | S6d `rpg-api internal/sessionworld/sessionworld.go:78`, `internal/dungeons/registry.go:603`, `get_machine_words.go:31` | `Senders` given; one-arg forms = world | S6b tag | S6d handler and acceptance tests |
| S6c `session.Senders()` (G1) | S6d the same three rpg-api sites | `[]encounter.Sender` | S6c tag | S6d tests |
| S6d proto `BeatWord.sender` | S6d rpg-api `get_machine_words.go:64` region; S8 web (reads it when Open 7 builds the editor) | string, empty = world | protos merge first | `TestMachineWordsServeTheTablesMoments` |
| S6b answered entry fields (`sender`, `moment`, folded words) | S8 `answeredRow.ts` | record JSON fields, read generically (`RecordRow` fields, as `tableAsk.ts` reads today) | stack after S6d | `answeredRow.test.ts` |

Shared files and ordering: S1, S3a, S3b, S4, S5b and S6b all edit
`enc/behavior.go` and `enc/answer.go`; they are strictly sequential, one open
PR at a time. S6a touches only `rulebooks/dnd5e/tableplay` and can run beside
them.

## Risks and their tests

| Risk | Test that catches it | Slice |
|---|---|---|
| Save/load mid-hand loses or duplicates his step | `TestALandingSurvivesSaveAndLoad`; `TestAHandSavedMidwayResumesWithHisState`; `TestAVerbThatFailsAfterALandingSavesNothing` | S3b, S6c |
| Die order changes replays or existing hands | `TestTheDefaultHandIsUnchanged` (golden unedited); `TestAGuardWithNoRowsPlaysAsEveryGuardAlwaysHas` (player-path pins unchanged); `TestTheSameSaveReplaysTheSameHand`; `TestNothingRolls…` | S6a, S6c, S3b |
| "Asking tells nobody" lost when generalised to "the sender owns who is told" | `TestTheSenderSaysWhoIsTold` (widening mutant); `TestTheRolledMomentTellsNobodyElse`; session audience suites unedited | S3b, S6c |
| The composer judges a sender's list as `time` (obstacle 5) | `TestASendersListRefusesTheWorldsWords`; `TestDecideKeepsTheStepWithoutARowUnlessAsked` | S2, S3b |
| A timed-wake rule skips a non-timed moment (obstacle 12) | `TestASleepingMachineStillStepsOnASendersMoment`; registration refuses a `Timed` non-world moment | S3b |
| The one view changes a spoken answer | `castle_speech_test.go`, `gate_on_tellings_test.go` unedited | S4 |
| A content-hash move hides a real compile change | each move recorded with `Old:` and the YAML proved byte-identical | S3a, S5b, S6b, S7 |
| rpg-api adopts unrelated encounter changes (v0.321 to S6b) | S6d brief lists those tags' run records; `make test-integration` | S6d |

## Paused artifacts

| Artifact | What happens | When |
|---|---|---|
| rpg-toolkit#2831 (`behavior.Move`, merged as mind/behavior v0.32.0) | replaced: S2 deletes `Move` and adds `Host`; nothing pinned v0.32.0 | S2 merges; comment on #2831 pointing to the S2 PR |
| rpg-toolkit#2832 (draft `TableTurn`) | superseded by `Land` | close with a pointer when S3b merges |
| rpg-toolkit#2833 (draft `tableplay.Mover`) | superseded by `Teller` | close with a pointer when S6a merges |
| rpg-toolkit#2821 (session: guard's roll as two lines; ways) | the session adopts the cup through the S6a pin; its ways tests go | close with a pointer when the S6c PR opens |
| rpg-api#1360 (guards roll under the cup) | carried by S6d's pins and acceptance tests | close with a pointer when the S6d PR opens |
| rpg-dnd5e-web#1554 | survives: state change on the timeline, current-state mark, spoken-to; goes: `gameWays.ts`, `tableAsk.ts`, anything reading `game-way` or "plays from" | close with a pointer when the S8 PR opens |
| rpg-dnd5e-web#1556 (state play lists) | nothing survives (ruling 21) | close now |
| rpg-dnd5e-web#1557 (row form bug) | unchanged; belongs with Open 7 | — |

## Plan checks, findings and disposition

- Every task's tests agree with its prescribed change: checked; S4's proof
  needs a sender moment, so S4 follows S3b.
- Every consumed capability is produced by a named prior task or exists at
  baseline: checked against the seam table. `Land` before S6c, `Sender`
  before S6c's adapter, `Teller` before the session.
- Persistence: `BoundBehavior.Lists` is saved inside `BehaviorData`
  (omitted when empty, so old saves load); the encounter's restore takes the
  senders (S3b). Events: the answered and state entries use the existing
  record and audience path. Generated bindings: one proto field (S6d).
  Fixtures and removal of replaced paths: listed per slice.
- Placeholders: the table's words are placeholders by the design; the
  implementer names them in S6a and they are shown on that PR.
- Finding: the brief's order put removal last; moved before the session
  switch (fail-closed). Finding: S3 and S5 split by module tag. Finding: the
  `caught` ordering against the note (item 3 above).

## Slice issues to open

Each is a sub-issue of rpg-project#1583. Titles, then bodies in the story
skill's order. "Plan" means this file's section of the same name.

### one-door S1: the world's moments land through one door, and nothing changes
1. Story: #1583, S1.
2. Outcome: every world beat reaches a creature's machine through one encounter function that returns what he picked, and the castle plays exactly as before.
3. Rests on: F1 `selectDecision` calls `composer.Decide` at `enc/behavior.go:314`; F2 `react` calls `composer.Observe` at `enc/wakebeats.go:534`; F3 `behaviorOpportunity.subject` at `enc/behavior.go:276-286`; F4 the castle content hash at `dungeonspec/contenthash_test.go:103`.
4. Path: plan, "S1".
5. Tests: `TestLandReturnsThePickWithoutExecutingIt`, `TestLandOnAnObserveOnlyBeatPicksNothing` (fail to compile before).
6. Done means: `go -C …/rulebooks/dnd5e/encounter test -race ./...` passes; the castletest and contenthash diff is empty.
7. Leave alone: the world's audiences, budgets, acts and pick rule; Speak's verdict; any compiled struct.
8. From build-slice: worktree, run record, one review round.
9. Report: rests-on line, gap report and run record on the PR.
10. PRs: —

### one-door S2: the generic row carries an answer it never reads
1. Story: #1583, S2. 2. Outcome: `mind/behavior` has `Answer.Host`, a sender's row judge and a no-row switch, and no table word. 3. Rests on: F1 `Move` at `mind/behavior/move.go:28-51`; F2 `Decide` rolls under `KeyTime` at `composer.go:294-297` and keeps the blob on no candidate at `:311-316`; F3 `judge`/`affords`/`Temper.factor` in `table.go`; F4 no module pins v0.32.0. 4. Path: plan, "S2". 5. Tests: the seven named there. 6. Done means: module tests pass; `git grep` for `Move|Keep|ErrBadMove` in `mind/behavior` is empty; tag `mind/behavior/v0.33.0`. 7. Leave alone: typed world words and their eligibility; `Play` (S7). 8–10 as S1.

### one-door S3a: a sender owns its words; a list says its sender
1. Story: #1583, S3a. 2. Outcome: validation and both read-back wordings take a row's words from its list's sender, and the castle reads back word for word. 3. Rests on: F1 `validateEntry` `enc/answer.go:756-817`; F2 `rowWords` `readback/routinewords.go:346`, `shortRow` `readback/shortwords.go:52-140`; F3 `BoundBehavior` `enc/behavior.go`; F4 mind/behavior v0.33.0 tagged. 4. Path: plan, "S3a". 5. Tests: plan, "S3a". 6. Done means: encounter tests pass; readback testdata and castletest diffs empty; hash moved with `Old:`. 7. Leave alone: `success`/`failure` keys (Open 1); `table` key (S6b). 8–10 as S1.

### one-door S3b: any sender lands a moment and gets its answer back
1. Story: #1583, S3b. 2. Outcome: `Encounter.Land` lets any registered sender land a moment and returns the picked row's answer unread. 3. Rests on: F1 S3a's `Sender`; F2 `Picks`/`Names`/`Timed` on `BeatWord` `enc/machinewords.go:420-480`; F3 the bind pick rule `enc/behavior.go:117-141`; F4 timed skip `mind/behavior/composer.go:359`; F5 `wakeEv` `enc/wakebeats.go:168`; F6 G3 answered: the sender's audience governs every entry a landing writes. 4. Path: plan, "S3b". 5. Tests: plan, "S3b". 6. Done means: as S3a. 7. Leave alone: the world's executor; the table (in-test `cards` sender only). 8–10 as S1.

### one-door S4: one view of what he knows, for every door
1. Story: #1583, S4. 2. Outcome: every door reads his facts from one projection. 3. Rests on: F1 `factsFor` `enc/facts.go:123-197`; F2 `factsFromView` `:255`; F3 `buildMonsterView` `enc/clocks.go:2384`; F4 `when` refused under a verdict `enc/answer.go:790-793`. 4. Path: plan, "S4". 5. Tests: plan, "S4". 6. Done means: as S1. 7. Leave alone: Speak's rows and die. 8–10 as S1.

### one-door S5a: a row can test a topic he noted about the moment's one (mind/behavior)
1. Story: #1583, S5a. 2. Outcome: `When.Noted` and `Facts.NotedAbout` in the generic module. 3. Rests on: F1 `When` one condition rule `table.go:665-696`. 4. Path: plan, "S5a". 5. Tests: plan. 6. Done means: tag `mind/behavior/v0.34.0`. 7. Leave alone: the guard's condition words (Open 6). 8–10 as S1.

### one-door S5b: rows test what he noted about the one a moment names (encounter)
1. Story: #1583, S5b. 2. Outcome: a guard's row can ask whether he noted a topic about the one a moment names. 3. Rests on: F1 `recognizes` `enc/recognition.go:613`; F2 `guardWordsOf` `enc/machine.go:411`; F3 v0.34.0 tagged. 4. Path: plan, "S5b". 5. Tests: plan. 6. Done means: as S3a. 7. Leave alone: guard `noted:` spelling. 8–10 as S1.

### one-door S6a: the table's words and tellings
1. Story: #1583, S6a. 2. Outcome: the table tells each guard what a player in his seat would be told and carries out his answer; no ways on the game. 3. Rests on: F1 `playOn` `tableplay/guard.go:105-187` (`decider.Way` `:125`, watch `:143`); F2 `guardWatches`/`guardTurns` `tableplay/watch.go:370,410`; F3 `Step.Told`, `StepNote` `tableplay/steps.go:94-120`; F4 the draft's notices `tableplay/mover.go:85-100 @ b7e3bfa9`. 4. Path: plan, "S6a". 5. Tests: plan. 6. Done means: tableplay tests pass with the default golden unedited; tag `rulebooks/dnd5e`. 7. Leave alone: `play/tablegame`; any import of `mind/*` or the encounter. 8–10 as S1.

### one-door S6b: the side door leaves; a non-world list in the author's file
1. Story: #1583, S6b. 2. Outcome: `AnswerNow`, `table`, `play`, ways and state-named lists are refused by name; a `from:` list compiles and reads back in its sender's words. 3. Rests on: the 15 `table` sites and the `play` sites listed in the plan; F-G1 taken (lead's call); F-G4 ruled (R25, rpg-project#851 ruling 25). 4. Path: plan, "S6b". 5. Tests: plan. 6. Done means: as S3a plus the side-door grep. 7. Leave alone: `success`/`failure`. 8–10 as S1.

### one-door S6c: the table tells NPC seats through the door
1. Story: #1583, S6c. 2. Outcome: guards at tables play from their own machines; the caught cheater is watched for at both tables. 3. Rests on: F1 `table_decider.go` and its callers `session/table_move.go:268,286`; F2 `NewEncounter` `session/launch.go:476`; F3 S6a and S6b tags; F4 G2 answered: the table's picking moments declare `StepStands: true` (encounter v0.327.0 `BeatWord.StepStands`). 4. Path: plan, "S6c". 5. Tests: plan. 6. Done means: session tests pass; the audience suites unedited. 7. Leave alone: the cup and sight rules. 8–10 as S1.

### one-door S6d: senders served and walked (protos, rpg-api)
1. Story: #1583, S6d. 2. Outcome: on the stack, the gambler and the caught cheater play, and the studio reads the table's rows in its words. 3. Rests on: F1 `sessionworld.go:78`, `registry.go:603`, `get_machine_words.go:31-110`; F2 the S6c tag; F3 the encounter tags since v0.320.0. 4. Path: plan, "S6d". 5. Tests: plan. 6. Done means: `make pre-commit` and `make test-integration` pass; :3030 walk. 7. Leave alone: any game logic in the API. 8–10 as S1.

### one-door S7: play and State.Answers leave the generic modules
1. Story: #1583, S7. 2. Outcome: no table word and no sender-named list in `mind/*`. 3. Rests on: S6b merged. 4–10: plan, "S7"; pin bumps skip review.

### one-door S8: the run view reads the sender's words (web)
1. Story: #1583, S8. 2. Outcome: the run view shows each answer in its sender's words through one path; the editor waits on Open 7. 3. Rests on: #1554's files; the answered entry's fields (S6b). 4–10: plan, "S8".

### one-door playtest
The S9 checklist above.

— mini-game agent, on behalf of KirkDiggler (opus)
