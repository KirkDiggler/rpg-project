# Plan: Lady's Favor rebuilt on the base game

A working document, not law. It derives the slices of
[rpg-project#1605](https://github.com/KirkDiggler/rpg-project/issues/1605)
from [the design](design.md) and [the walkthrough](README.md). Each slice's
issue body is written to be built from alone; this page is the check that
the slices add up to the design.

## Header

**Goal and scope.** Lady's Favor runs on the two new leaves (`play/pieces`,
`play/game`), on a `play/clock` Turn, with its stake paid in coin at the door,
its moves offered by the game, the palm cheat a move defined in the game, and
an author writing the whole game in the site. It plays the same (R21).
Not in scope: Hold'em, the drinking contest, the food fight, puzzles, the
missing tools (R16), deck and supply sources, patterns and best subset, a
studio form for writing a game.

**Finish line.** Every slice below merged inside-out with released tags;
rpg-api `dev` and rpg-dnd5e-web `dev` on those tags; the walk site's mess
hall table written in the authored words; the operator plays Lady's Favor on
the laptop stack and ticks the playtest slice. Operator-owned before their
slices: the spelling of an author's words (R25, blocks S14) and a row's words
for a cheat (R26, blocks nothing here: today's rows keep working, R23).

**Authority.** Design R1–R26 (`ideas/base-game/design.md` on
`design/base-game`, rpg-project#1608); rpg-project#851 rulings 27, 28, 29;
the story's "Calls the lead is proceeding on" (R16, R17, R19–R23); the
one-door design (`ideas/one-door/design.md`) for the table as a sender.

**Constraints.** `play/*` depends only on `core`, takes no context, returns
values and never publishes (toolkit `CLAUDE.md`). The game imports nothing
from the rulebook (R24). Every face states its value (R4). Server
authoritative, the web derives nothing (R11). The table's moments, notices
and answers, and every existing NPC row, keep working unchanged (one-door,
R23). New compiled fields omit when empty. Each toolkit PR touches one
nearest-`go.mod` module. Builders follow `.agents/skills/build-slice/SKILL.md`.

**Inspected baseline (2026-12-08).** rpg-toolkit `origin/main` 0186093f
(`rulebooks/dnd5e` v0.283.1, `resolution` v0.99.0, `encounter` v0.332.1,
`session` v0.275.1, `play/tablegame` v0.2.0, `play/clock` v0.2.0);
rpg-api `origin/dev` feab7759; rpg-api-protos `origin/main`;
rpg-dnd5e-web `origin/dev`. The probe of the table as built is in the case
file on rpg-project#1608.

**Module graph that shapes the order.** `rulebooks/dnd5e` (holds `combat`,
`character`, `monster`, `tableplay`) is imported by `resolution`, which is
imported by `session`. So `tableplay` cannot call the door directly: it
declares a seam (`Door`, beside today's `Checker`, `Teller`, `Roller`) and
`session` implements it over `resolution`. `encounter` does not import
`rulebooks/dnd5e`.

## Where it stands (2026-12-08)

**As of 2026-12-10** (the story's status table is the record: https://github.com/KirkDiggler/rpg-project/issues/1605):
- **On the operator's stack:** Lady's Favor on the base game, through S18 and watching the next hand. rpg-api `dev` pins `rulebooks/dnd5e` v0.284.0 and session v0.276.0 (rpg-api#1374).
- **Merged since the last pass:**
  - S8a (`session/v0.275.3`) and S8b (`v0.275.4`); S8c (rpg-api#1371); S12 (rpg-api#1370); S13 (web#1566);
  - S17 (rpg-toolkit#2883, rpg-api#1372);
  - S18a (`rulebooks/dnd5e/v0.283.10`), S18b (`session/v0.275.6`), S18c (protos#478), S18d (web#1567), S18e (rpg-api#1373), S18f toolkit (`rulebooks/dnd5e/v0.284.0`, `session/v0.276.0`), S18g (`session/v0.275.7`);
  - S19a (`resolution/v0.100.0`), S19b (`play/game/v0.2.0`), S19b2 (`play/game/v0.3.0`), S19c (`rulebooks/dnd5e/v0.285.0`), S19d (`v0.285.1`), S19e (`session/v0.276.1`);
  - the blessed-payer fix (rpg-toolkit#2899, `resolution/v0.100.1`; its session half, rpg-toolkit#2898, is open).
- **Toolkit only, for the carry-out batch:** the drinking contest, S19a to S19e.
- **Open:**
  - S10 (deferred);
  - S14 (waits on spelling, R25);
  - S15;
  - the playtest (S16);
  - S18f's remainder (a newcomer between hands);
  - S19f (rewritten on requests; built after S20d).
- **Requests is a go** (rulings 35, 36): S20a to S20e and the rewritten S19f, filed as rpg-project#1649 to #1653 and #1648.

Merged on rpg-toolkit `main`:

| Slice | PR | Tag | Changed from this plan in review, and why |
|---|---|---|---|
| S1 `play/pieces` | rpg-toolkit#2864 | `play/pieces/v0.1.0` | `MoveInput.At`. No verb takes pieces out of a place inside its shown-after wait (`ErrTooSoon`), because a `Move` out of a cup could otherwise show faces early. A zero time is `ErrBadTime`. `Rest == From` and `To == From` are refused, because they destroyed pieces. Milestones carry hidden faces and are for the host only. |
| S2 `play/game` and its amendment | rpg-toolkit#2865 | `play/game/v0.1.0` | It runs its steps and hands (R27, R28). When nobody is still in, the hand ends at once. A repeat that cannot go on goes to the hand wait (`RepeatCouldNotGoOn`). Counts apply only to the step they were handed in for. `Check` refuses: a turns or round step with no on-turn move; a settle with no winner or tie rule; a per-player `Into` or `From`; a repeat `Until` other than players-left or a shared reaches. `Offered` lists nothing while an ask is open. A sitting-out player keeps carried scores (`Seated` in the save). A missing count in `Advance` is `ErrInvalidData`. |
| S3 coin as a pool | rpg-toolkit#2866 | `rulebooks/dnd5e/v0.283.2` | `combat.CoinPool`. A monster's wallet is `omitzero`. `poolLeftIn` is shared by the live sheet and the read-only ledger. |
| S4 `resolution.Pay` | rpg-toolkit#2867 | `rulebooks/dnd5e/resolution/v0.99.1` | `PayOutput.UsedUp`; `checkBudgetHasCost` is shared. |
| S5a `handplay` | rpg-toolkit#2868 | `rulebooks/dnd5e/v0.283.3` | Added in review: the pot verbs `AddToPot`, `TakeFromPot` and `CallOff{Stake}`, so S5b can carry a fine, an award and a call-off; a viewer-scoped `ViewFor` over `pieces.ViewFor` with a widening test (`TestNoViewIsWiderThanItsPlace`); `Check` refuses a `setup` step; a seat that has only paid is not done; a ready hand shows nothing rolled; `TestSeededHandsMatchTablegame` (250 seeds) beside the parity test. `handplay` re-implements the game's Done tests because `play/game` has no read of "is this player's go done": filed as rpg-toolkit#2869. |

| S5b `tableplay` on `handplay` | rpg-toolkit#2870 | `rulebooks/dnd5e/v0.283.4` | Kept: the inputs and the refusal sentences; `rulesOf` builds the authored game from them. Added: `handplay.AddToScore` (a re-made watch roll is the game's score) and `ToDataBetweenHands` (no per-hand state saved between hands; `play/game` resets only at the next hand, rpg-toolkit#2872). The old shape is caught by a read-only `table` key. **The one accepted change in play:** a player who leaves or is unseated in a verb that goes on to play a guard is told nothing more and is not scored (the old table read the seats as they were at the start of the verb). |
| S6 session pin | rpg-toolkit#2873 | `rulebooks/dnd5e/session/v0.275.2` | 15 test reads of the old table, one field rename, and one test made to play a real turn; no non-test code. |
| S7a the Door and stakes | rpg-toolkit#2874 | `rulebooks/dnd5e/v0.283.5` | The `Door` gained `Holds` (each guard's coin, read once per verb, so step views show purses), and a Pay is provisional until the verb returns (the host applies it only on a nil error). A guard the Door refuses makes no turn. Guards' `Purses` left the table, and an old sitting with `purses` is refused by name. The differential ran 1000 seeds × 120 ops with 0 divergences. `session` does not compile against this tag (`DealInput.Wallets`); S8 catches it up. |

| S7b offers | rpg-toolkit#2875 | `rulebooks/dnd5e/v0.283.6` | `OfferedMove` carries `NotBefore`, the server instant a show is taken from; an offered move is accepted and a move not offered is refused, tested over seeds. |
| S7c guards and one record | rpg-toolkit#2876 | `rulebooks/dnd5e/v0.283.7` | A guard's move is the player's move. The game's scores are the only record (`<name>-made` for a cheat made). `WatchRolls` keeps only the working `Worsen` needs. "Watching" is read from the game in one helper. |

| S11a a cheat's dice and faces | rpg-toolkit#2877 | `rulebooks/dnd5e/v0.283.8` | A cheat's offer carries `Pieces` and `Faces`, from one rule, `turnTargets`. |
| S4b pools need no turn | rpg-toolkit#2878 | `rulebooks/dnd5e/v0.283.9` | The operator's ruling 30 (design R29): a cost that names only pools is paid out of a fight. `movesNothing` now walks the struct too. |
| S11 the wire | rpg-api-protos#476 | v0.1.310 | `TableMoveOffer`, `TableOffers` as `GameTable.offers = 13`, `as_of = 14`, enum `TableMoveSend`. Offers and `as_of` ride only on the two per-viewer answers, never on a step's table; a client re-reads its tables after a step. |

**Nothing a player does reaches the new gate rule until S8 lands.** rpg-api still runs `rulebooks/dnd5e` v0.283.4. And a player's own abilities are stopped by the ability path's "not in combat" answer before the gate is asked (the reviewer of rpg-toolkit#2878), so the rule's first real caller is the table's Door.

**A seated player in free roam has no lent round at the table.** The world clock lends a full round only to the verbs that act in the world (`session/worldround.go` `readyForClock`/`lendWorldRound`, called from `activate.go:200`, `attack.go:272`, `cast.go:305` and `offers.go`). No table verb lends one. So the Door sees a seated player as not in a fight, and pays his stake only because a stake names only coin (R29). A table cost that named an action would be refused, which is design R30.

**S8 is cut in three:**
- S8a: the session is the Door and runs on the newest table, proved by a differential against `session` v0.275.2;
- S8b: what a player reads (coin words, every new refusal's sentence, the offers in the two per-viewer answers);
- S8c: rpg-api and the stack, including S12b.

S8a and S8b are unseen; S8c is seen.

**Since then (2026-12-08):** the resolution pin merged (rpg-toolkit#2879, `rulebooks/dnd5e/resolution/v0.99.2`), and S12a (rpg-api#1370, `dev` 2b8db8a9: protos v0.1.310 and `as_of`). S8a is in review (rpg-toolkit#2880). Ruling 31 (design R31) withdrew S9.

**Ruling 32 (design R32):** a fight breaking out at a table calls the hand off for everyone, with refunds, and no hand is dealt while it lasts. It replaces the four-part question in `seat-in-a-fight.md`. S8a merged (rpg-toolkit#2880).

**Ruling 33 (design R33):** the pause under the cup is for every seat, which reverses ruling (A) (R34, superseded). It is built as S18a–S18f.

**The toolkit side of the table is done** as far as it goes without the operator. What waits on him:
- the ruling on paying a pool outside a fight (rpg-project#1612), which unblocks S4b and then S8;
- the spelling of an author's words and a row's cheat words (R25, R26, [spelling.md](spelling.md)), which unblocks S14.

S10 is deferred until a second game rule listens on a roll: a status would remove only one disadvantage source and keep the worsen path. S11a (which dice and faces a cheat may turn) and S11 (protos, with `as_of`) can go now. S12a (the server's now) can go now; S12b waits on S8. S13 waits on S12b to merge.

Toolkit issues filed from the reviews: rpg-toolkit#2869 (`play/game` has no read of "is this player's go done", so `handplay` copies the Done tests), #2871 (a voided hand cannot be reached through any table verb; the void code is dead in real play), #2872 (`play/game` resets per-hand state only at the next hand, so `handplay` copies it for the save). rpg-api is being pinned to the rebuilt table now (`rulebooks/dnd5e` v0.283.4, `session` v0.275.2) as a playable checkpoint, ahead of S12.

Found while building them:

- **Combat's gate refuses every non-free payment from a sheet with no action economy** (`combat/gate.go`, `!l.InCombat()`). So a seated player who is not in a fight cannot pay a stake. It is with the operator on rpg-project#1612. The lead recommends option (a): a cost that names only pools needs no turn. That is S4b, filed only on that ruling. S8 waits on it; S7 does not.
- **A guard shows his roll at once, but S1 as merged refuses that inside the cup's wait.** A guard rolls under his cup and shows in the same verb (`tableplay/guard.go`), and the merged kit refuses taking pieces out of a place inside its wait. With the beat on the cup (R17), a guard's show is refused. Either the beat stays the table's rule on a player's own show (the cup's wait 0, R17 reversed for this game), or guards wait out the beat, which needs a wall-clock tool (R16). This is the lead's call, and it blocks S5b.
- **The beat is ruled (A)** (rpg-project#1625): the cup's wait is 0 for Lady's Favor, the beat stays the table's rule on a player's own show, and guards show at once. Design R17's lead call is revised for this game.
- **S5b keeps `tableplay`'s inputs.** `Game.Rules tablegame.Rules`, `Cheat` and the refusal sentinels stay, and S5b builds the authored game from them in `tableplay` (`rulesOf`). So session's non-test code compiles unchanged against S5b's tag, and S6 shrinks to a pin move plus five test lines that read the saved shape. S14 replaces the inputs with the authored rules. The golden hand's saved `data` moves and its `story` must not.
- **rpg-api is pinned to the rebuilt table** as a playable checkpoint (rpg-api PR 1369: `rulebooks/dnd5e` v0.283.4, `session` v0.275.2), ahead of S12. It stays there until S8 brings `session` past S7a.
- **S7b is cut again**, into S7b (offers, with the offered-is-accepted test) and S7c (a guard's watch and cheat on the player's path, and the second record leaving). Builders on this code have twice written tests after the code, so every brief from S7b on is built red then green in the history: each step is a `test(red):` commit with the failing line pasted, then the fix.
- **S8 waits on the operator's ruling on rpg-project#1612 and on S4b**, and on the lead's call on a stored sitting (every saved sitting carries `purses`). The recommendation is to refuse it by name with a sentence that says to start a new run. A cut that lets S8 go before the ruling needs a second payment path for players, so it is not recommended.
- **S7 is cut in two.** S7a is the `Door` seam, every stake at the game's pay wait, a cheat's use from the game's budget, and guard coin off the table. S7b is offers (with a test that what the table offers it accepts), a guard's moves through the player's path, and one record: `Watch`, `Turns` and `Turned` leave, the scores are the record, and the roll calculation `Worsen` needs stays as `WatchRolls`. Each is proved by the S5b reviewer's differential against the previous tag. Neither waits on S4b. `session` does not compile against S7a's tag; S8 is the slice that catches it up, and S8 waits on S4b.
- **S5 is too large for one builder**, and is cut in two. S5a builds the game on the leaves inside an internal package, `tableplay/internal/handplay`, beside `tablegame`. A parity test there proves it emits `tablegame`'s events for the same hand. S5b swaps `tableplay`'s verbs onto it behind the same signatures. Each leaves `main` green with every existing `tableplay` test passing. The cut sits where the new code can be proved against the old before anything depends on it.
- **Lessons every later brief carries:**
  - lint runs inside the module (`golangci-lint run ./...`; the root `make lint` does not reach nested modules);
  - a new package or module is drawn in its knowledge map;
  - a struct field that must vanish when empty is `omitzero` (`omitempty` for slices and maps);
  - a refusal test sees the positive first and is seen to fail before the fix;
  - a pin move comes first and alone, with the whole suite run locally, because a go.mod-only change runs no tests in CI.

## Sequence

```mermaid
flowchart LR
  S1[S1 play/pieces: merged] --> S5a
  S2[S2 play/game: merged] --> S5a
  S3[S3 coin as a pool: merged] --> S4[S4 resolution.Pay: merged] --> S4b[S4b pools need no turn: on the operator's ruling] --> S8
  S5a[S5a handplay beside tablegame] --> S5b[S5b tableplay swapped onto handplay: after the guard-beat call]
  S5b --> S6[S6 session on the rebuilt table]
  S5b --> S7a[S7a Door and stakes: merged] --> S7b[S7b offers] --> S7c[S7c guards on the player's path; one record] --> S8
  S3 --> S7
  S7 --> S8[S8 session: the table's door; guard coin on sheets]
  S6 --> S8
  S8b --> S17[S17 a fight calls the hand off]
  S8 --> S10[S10 watching is a status: scout first]
  S8 --> S11[S11 protos: moves offered] --> S12[S12 rpg-api] --> S13[S13 web renders offers]
  S12 --> S14[S14 an authored game in the site: waits on R25]
  S14 --> S15[S15 retire play/tablegame]
  S9 --> S16
  S10 --> S16
  S13 --> S16
  S15 --> S16[S16 walk site and playtest]
```

Develop outside-in, merge inside-out. Each consumer develops on the
provider's pushed pseudo-version as a draft and re-pins to the tag before it
is ready. Tags: `play/pieces/v0.1.0` (S1), `play/game/v0.1.0` (S2),
`rulebooks/dnd5e` minor bumps at S3, S5, S7, S10, `resolution` at S4,
`encounter` at S9 and S14, `session` at S6, S8, S9, S10, S14. A PR that only
moves pins runs no tests in CI (`test-changed` sees no Go change); its
builder runs the module's whole suite locally and pastes the result.

| Slice | Repo / module | Seen by player or author? |
|---|---|---|
| S1 | toolkit `play/pieces` (new) | unseen |
| S2 | toolkit `play/game` (new) | unseen |
| S3 | toolkit `rulebooks/dnd5e` (`combat`, `character`, `monster`) | unseen |
| S4 | toolkit `rulebooks/dnd5e/resolution` | unseen |
| S4b | toolkit `rulebooks/dnd5e` (`combat`), then `resolution` | unseen |
| S5a | toolkit `rulebooks/dnd5e` (`tableplay/internal/handplay`) | unseen |
| S5b | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S6 | toolkit `rulebooks/dnd5e/session` | unseen (the walk checks play unchanged) |
| S7a | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S7b | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S7c | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S8 | toolkit `rulebooks/dnd5e/session` | unseen |
| S9 | withdrawn (ruling 31) | — |
| S17 | toolkit `rulebooks/dnd5e/session` | **seen**: a fight at the table calls the hand off and refunds everyone |
| S10 | toolkit `rulebooks/dnd5e`, `session` (scout first) | unseen |
| S11 | rpg-api-protos | unseen |
| S12 | rpg-api | unseen |
| S13 | rpg-dnd5e-web | **seen** |
| S14 | toolkit `encounter` (`dungeonspec`), `session`; rpg-api fixtures | **seen** by the author |
| S15 | toolkit (delete `play/tablegame`) | unseen |
| S16 | walk site, playtest | **seen** |

Seen slices wait for the operator's look on :3030 before merge; unseen slices
merge after one independent review.

## Rules this work leans on, and what each assumed

A trial for rpg-project#1633: for each seam the remaining work touches (S8b, S8c, S13, S14, S15, a player's seat in a fight, the playtest, and the next two games), the piece's own law, read from its own code and docs at rpg-toolkit `main` fac4f7e3, rpg-api-protos v0.1.310 and rpg-project `main`.

| Piece | The law we lean on | Where it is written | Standing | Condition that produced it | Holds at a table? |
|---|---|---|---|---|---|
| Clock: one clock per entity | An entity belongs to at most one clock | `docs/ideas/play/clock/design.md` R6 | **proposed** (doc status PROPOSED), enforced only in `Transfer` | A member is either free roaming or fighting | **Does not hold.** Amended by design R31 (rpg-toolkit#2881): a seated creature is on the game's turn clock and the world's. Known; no slice depends on R6 now. |
| The one door, `Land` | A creature down, or off the world's clock, is not stepped by any sender | `encounter/land.go:200-212`; one-door design "The door" | settled (one-door R1, R2) | Off the world's clock meant in a fight | **Holds** under R31: a seated creature stays on the world's clock, so the table's moments land. An NPC in a fight answers "cannot act" and is let go (R31). No finding. |
| Encounter fight bubbles | Never two bubbles; a fight takes its members off the world's clock | `encounter/clocks.go:159`, `Transfer` doc at `:3360-3375` | how the code behaves (policy "one bubble per encounter") | One fight at a time | **Unknown for a player's seat.** A player pulled into a fight leaves the world's clock, and the table does not ask a player whether he can act. To settle it, read `tableplay`'s deal and turn for a player seat when `ClockOf` says `turn`; the review of rpg-project#1616 is observing it (#1617). Walked across: a player mid-hand is attacked. Either his hand waits on him (the table stalls for everyone), or the table folds him as it folds an NPC (he loses his stake). |
| Session pending sheets and commit | A verb's writes land only through `commit`; an error returns before it, and the scope is dropped | `session/write.go:306` (`m.commit`), `:1316` (`replaceMonsterSheet` writes the scope's copy) | how the code behaves, with doc comments | Load, act, save per verb | **Holds.** The Door's provisional pay (`tableplay/door.go`) rests on it; S8a's review (rpg-toolkit#2880) checks it on the real path. Walked across: a stake paid, then a teller error, leaves every wallet as it was. |
| Free roam's lent round | A world action is lent one fresh round; nothing else is | `session/worldround.go:15-65`; rpg-project `ideas/free-roam-actions/design.md` R1 | settled (free-roam R1) | Only world verbs (activate, attack, cast) price a turn | **Holds for Lady's Favor**, whose costs name only coin and uses (R29). **Does not hold for a game whose move costs an action** (the drinking contest's drink, the food fight's throw): no table verb lends a round, so the gate refuses an action out of a fight (R30). Ways: (a) a table verb is lent a round as a world action is (cost: a drink costs one round of the world, free-roam R1, which suits a world that runs); (b) a game's moves name no action out of a fight (cost: the food fight's "one action's flow" cannot be priced). Decide in that game's story, not here. |
| Grants | An item's or a creature's kit grants an ability; the ability's pools belong to the instance | toolkit `docs/adr/0048-equipment-granted-abilities.md` (Accepted); `character/worn_items.go`, `monster/granted.go` | settled (ADR-0048) | An ability is an `actions.Definition` the door runs | **Holds** for the game's uses as the instance's pool (`gameBudget`, S7a). A game's move is not an `actions.Definition`; it is an offer. That holds until a game move must cost an action (see the lent round). No finding for this story. |
| Effects and statuses on sheets | A status imposes advantage or disadvantage on a holder's check through `AbilityCheckChain` | `rulebooks/dnd5e/effects/attach.go:135-157` | how the code behaves; no condition uses the check branch yet (`conditions/helped.go:30-34`) | Statuses come from spells and features during play | **Unknown for a guard** (S10 deferred). Read `resolution`'s `attachChecker` for a monster's effects before the drinking contest needs a status such as drunk. |
| Intel (what a creature knows) | One current holding per observer, subject and topic; the latest wins | `docs/ideas/play/intel/design.md` R6 | **proposed** | A creature learns a fact and keeps the newest | **Holds**, no finding: the caught topic is one holding, and a second catch refreshes it. |
| The record and its audiences | An entry's audience is fixed when it is appended; a reader sees only what it was in | `docs/ideas/play/record/design.md` (R6 seq, R11 id), `session/table_record_audience_test.go` | **proposed** (doc), pinned by tests | Who was there is decided at the time | **Holds**, no finding: a spectator who walks into sight is told from the next step (`session/table_sight_internal_test.go`). |
| The wire: per-viewer answers versus steps | Offers and `as_of` ride only on the two per-viewer answers, never on a step's table | `rpg-api-protos` `dnd5e/api/session/v1alpha2/table.proto:69-82` | settled (the merged contract, PR 476) | A step is shared by every viewer | **Holds.** Cost, already known: a client re-reads its tables after each step. S8b and S8c follow it. |
| The web renders, derives nothing | The client sends references and renders protos | rpg-project `CLAUDE.md` "What the foundation is"; design R11 | settled | The server is authoritative | **Holds** with three named exceptions left to the client as pacing and sequencing (S13: the grace after a turn, a keep queued behind a show, retry policy). |
| The site compiler and retired words | A retired key is refused by name; it is never dropped | `encounter/dungeonspec/retired_words.go`; one-door design "The machine" | settled (one-door R24 pattern) | A word's meaning moved | **Holds** for S14's retired game words. **Finding:** the read-back has no words for a game (`dungeonspec/readback/` reads no `games:`), so an authored game has no full or folded read-back for the studio. S14 does not plan one. |
| The studio's watch view of a run | The studio shows a run's landings and the list with the picked row | one-door walkthrough source map (`MachinePicks.tsx`, `ListRows.tsx`) | how the code behaves | Machines are watched as they pick | **Holds**, no finding for this story. The table's landings show there already. |
| `play/game` and `play/pieces` themselves | Rulebook-free leaves; whose go is handed in; every face states its value | `docs/ideas/play/game/design.md`, `.../pieces/design.md` | **proposed** (both docs PROPOSED) beside design R2, R3, R22 | This story | **Holds.** Leaning on our own proposed docs is the risk this trial names; their laws are this design's R-rows, which are settled. |
| Guards play inline inside a player's verb | A guard's whole go runs inside whichever verb passed him the turn (`Deal`, a `Keep`, a `Leave`, a `FoldSeat`) | `tableplay/guard.go:94-106` (`finish`, `playOn`) | how the code behaves | Nothing a player does needs to happen between two guards' goes | **Does not hold for watching.** A player can watch only from the moment he gets control, after every guard ahead of him has played (the operator's finding, 2026-12-08; `watch-before-your-go.md`). A guard has no earlier chance either: he watches at `dealt`, his own go. Ways: (a) watch the next hand, chosen between hands and rolled at the deal (small); (b) the deal waits for every player (a stall without a deadline); (c) guards' goes step in time (the wall-clock tool). Walked across: with the button on guard-1, the player's `Deal` returns after both guards have rolled and palmed, so his watch catches neither. |
| `play/tablegame` (S15 retires it) | A dice game's state with verbs | `docs/ideas/play/tablegame/design.md` | **proposed** | The first dice table | **Holds**, no finding: nothing but `tableplay`'s inputs, sentinels and parity tests import it. |

Count: 16 rows. Does not hold: 3 (with guards playing inline, found in play) (clock R6, already ruled; the lent round, for the next games). Unknown: 2 (a player's seat in a fight; a guard holding a status). Findings the plan did not already have: the lent round for an action-costing game, and the missing read-back of an authored game.

### What these pieces could carry that we are not using

- **Both clocks (R31):** the world's events and what a seated creature learns reach him mid-hand. A guard told of an alarm can leave the table through his own machine, not only through "cannot act".
- **The record's audiences:** a spectator in sight is already told public steps. A hand's result could become a record a tavern can retell later (who won big), as a topic others learn.
- **Intel:** gamblers could note more than a catch, such as "she always watches" or "she palms when behind", so an NPC's rows adapt over hands from what he has seen, with no new machine.
- **Statuses:** the walk site's gambler already plays wild when told he has had a drink. The drinking contest's drunk status could be the same fact, imposing disadvantage on his checks and switching his table style. That joins two games through one status.
- **Grants:** an item could grant a table move: loaded dice granting a cheat, or a lucky coin whose charges pay a use. An item's pools already pay through the same Door budget path (`resolution.Pay`'s `UsedUp`).
- **Fight bubbles:** the food fight could hand its turn order to a fight bubble if it turns real, since a game's turn clock and a fight's are the same kind.
- **The lent round:** lending a table verb a world round would let a game price a move in actions, as world actions are priced. That makes "one action's flow" for a thrown pie expressible.

## Requirement coverage

| Requirement | Slices | Proof |
|---|---|---|
| R1 who is in is a clock | S5a, S5b | S5a `TestTheTurnPassesByTheClock` |
| R1 a listening rule is a status | S10 | S10 `TestWatchingIsAStatusThatPutsHisPalmAtDisadvantage` |
| R2 base holds steps, moves, scores, end, winner, tie; values only | S2 | S2 suite; `TestTheModuleRequiresOnlyCore` |
| R27 the base game runs its steps; every wait is a value | S2 amendment, S5a, S5b | S2 `TestLadysFavorPlaysThroughItsStepsAlone`, `TestAMoveOfAnotherStepIsNotOffered`; S5a or S5b `TestTheTableDrivesTheGamesSteps` |
| R28 hand after hand; per-hand resets, the pot's remainder kept | S2 amendment, S5a, S5b | S2 `TestNextHandResetsPerHandAndKeepsTheRest`; S5 existing carry tests (`result_test.go` `TestATieListsEveryWinnerAndTheCarry`) stay green |
| R3 pieces, sources, places with a seeing rule, combining | S1 | S1 `TestViewFor*`, `TestSum*` |
| R4 every face states its value | S1, S6, S14 | S1 `TestSumAddsTheStatedValues`; S6 `TestGameOfStatesEveryFacesValue`; S14 `TestAGameWhoseFaceHasNoValueIsRefusedByName` |
| R5 piece verbs; palm uses turn unseen with its count | S1, S5 | S1 `TestTurn*`; S5a or S5b `TestPalmIsTheGamesMoveAndTurnsAPieceInTheCup` |
| R6 scores in the game in progress; cost at the door; a game grants moves | S2, S7 | S2 `TestScoresBelongToTheGameNotTheDefinition`; S7 `TestPalmPaysOneUseFromTheGamesBudget`, `TestTheViewOffersTheSeatItsMoves` |
| R7, R24 a character's roll is an ask by opaque key | S2, S5 | S2 `TestAMoveWithAnAskWaitsAndTheAnswerSetsTheScore`; S5a or S5b `TestWatchAsksTheCheckerThroughTheGamesKey` |
| R11 web derives nothing | S11, S12, S13 | S13 `tableState.test.ts` "offers only what the server offered" |
| R12, R20 the author writes the game in closed words, refused by name | S2, S14 | S2 `TestCheckRefusesAWordOutsideTheListByName`; S14 dialect tests |
| R31 a seated creature stays on the world's clock; an NPC is let go by being asked | S5b, S7c (as built) | the cannot-act tests (`tableplay/cannot_act_test.go`, `session/table_scenarios_test.go` `TestAGuardInAFightFoldsHisSeat`) |
| R14 palm a move in the game, a row uses it by name | S5 | S5 `TestAGuardRowThatTurnsUsesThePalmMove` (today's `turn: worst` rows unchanged) |
| R17 the beat is a place rule, time handed in | S1, S5 | S1 `TestRevealBeforeShownAfterIsRefusedTooSoon`; existing cup tests stay green |
| R18 coin at the door | S3, S4, S7, S8 | S3 `TestCoinIsAPoolTheWalletAnswers`; S4 `TestPayChargesCoinFromTheSheet`; S8 `TestAStakeIsPaidAtTheDoor` |
| R19 only the pot leaves, as values | S7, S8 | S7 `TestSettlePaysTheWinnersAsWalletChanges`; S8 `TestAGuardsWinningsLandOnHisSheet` |
| R21 plays the same | S5–S8, S16 | the tests named "stays green" below; S16 playtest |
| R22 two sibling leaves | S1, S2 | each module's go.mod requires only `core` |
| R23 the table's moments stand | S5, S7 | `sender_test.go`, `table_teller*_test.go` stay green untouched |
| one-door: NPC moves are the same move through the door | S7 | S7 `TestAGuardsKeepGoesThroughTheSameMoveAsAPlayers` |

Explicit deferrals with authority: R15, R16, R25 (spelling, operator), R26
(row words, operator), Hold'em, the drinking contest, the food fight (R9,
R10). Not in scope and not deferred by any ruling: a studio form for writing
a game; the lead is asked (report).

## Provider/consumer seams

| Provider | Consumer | Contract | Availability | Proof |
|---|---|---|---|---|
| S1 `play/pieces` | S5 `tableplay` | `Rules`, `Board`, `Roll/Move/Turn/Reveal/ViewFor/Sum`, `BoardData`, `LoadBoard`; faces as indexes into `Source.Faces`; `NoFace = -1` | tag `play/pieces/v0.1.0` | S5 builds on it; S5 cup tests |
| S2 `play/game` (with its amendment) | S5, S14 | `Definition` (steps with `Moves`, `Cost`, `Do`, `From`), `Check`, `New`, `Next() Wait`, `Offered`, `Apply`, `Answer`, `Advance`, `Paid`, `SetUp`, `Settle`, `NextHand`, `EndHand`, `Add`, `Fold`, `Score`, `GameData`, `Load`; counts handed in by name; whose go handed in as `Active` | tag `play/game/v0.1.0` | S2 end-to-end test; S5 hand tests |
| `play/clock` v0.2.0 (exists) | S5 | `Turn.SetOrder/End/Remove`, `TurnData`, `LoadTurn` | released | S5 `TestTheTurnPassesByTheClock` |
| S3 `combat.CoinPool`, sheets answer it | S4, S7, S8 | key `"coin"`, amounts in copper; `Character.PoolLeft/SpendPool`, `Monster.PoolLeft/SpendPool`; `monster.Data.Wallet` | dnd5e tag | S4 tests |
| S4 `resolution.Pay`, `resolution.CanPay` | S8 | `PayInput{Character|Monster, Cost *Cost, Budget combat.PoolSource}` → dirty sheets | resolution tag | S8 tests |
| S7 `tableplay.Door`, `View.Offered`, `OfferedMove` | S8, S12 | `Door{CanPay, Pay}` over `PayAsk`; `OfferedMove{Name, Sends, AtLeast, Skill, UsesLeft}` | dnd5e tag | S8, S12 tests |
| S6, S8 session | S12 rpg-api | `Manager.TableMove`, `Manager.Tables` unchanged signatures; `tableplay.View` gains `Offered` | session tags | rpg-api acceptance tests |
| S11 protos `TableMoveOffer`, `GameTable.offered = 13` | S12, S13 | field names below | protos release | S12 tableconv test; S13 tests |
| S14 dialect | S16 walk site | the authored game words (spelling per R25) | encounter + session tags | S16 site loads |

Shared files and ordering: S5 and S7 both rewrite `rulebooks/dnd5e/tableplay`
and run in order. S6 and S8 both touch `session/launch.go` and
`session/table_move.go` and run in order. S14 deletes the translation S6 adds.

## What happens to every test that pins today's behaviour

| Tests | Fate |
|---|---|
| `play/tablegame/*_test.go` (34) | Stay green untouched until S15 deletes the module with its tests. |
| `tableplay/golden_hand_test.go` (`TestAHandWithTheDefaultIsStepForStepAsOnMain`), `sender_test.go` `TestTheOrderOfDrawsIsFixed`, `session/table_teller_wiring_test.go` `TestThePickIsTheSixthDrawFromTheVerbsOwnDice` | The draw-order pins. S5 and S7 keep the order (roll, then each ask; a payment draws no die) and expect them green. If a draw moves, the slice re-records it deliberately (R21) and says so in its PR. |
| `tableplay` tests that build `tablegame.Rules` (`helpers_test.go`, `guard_internal_test.go` `TestGuardPicks`, `keep_internal_test.go`, `data_test.go` `TestSettingsRulesKeepTheLeafsKeys`) | S5b rewrites their fixtures to the authored definition; assertions unchanged, except `TestSettingsRulesKeepTheLeafsKeys`, deleted with `tablegame.Rules` and replaced by `TestTheGameKeepsItsDefinition`. |
| `tableplay/turn_count_test.go` `TestAnOldTurnedListLoadsAsOneTurnEach`, `session/table_limit_test.go` `TestASittingSavedWithTheOldTurnedListLoadsAndPlaysOn` | Pin an older save shape. Deleted in S5b and S6 with that shape; replaced by `TestASittingInTheOldShapeIsRefusedByName`. |
| `tableplay` purse and wallet tests (`deal_test.go` cover cases, `conservation_test.go`, `tools_test.go` `TestFine*`, `TestUnseatAGuardKeepsItsPurseRecorded`, `hand_test.go` `TestGuardWinsAndIsPaidIntoThePurse`) | S7 rewrites them for coin on sheets: same rules, coins read from the `Door` and payouts as `WalletChange`. |
| Every other `tableplay` test (cup, watch, turn count, sender, view flags, notes, results, cannot act, sitting, tools) | Stay green; only their fixture helper changes in S5b. S5a changes no existing test. |
| `session/table_*_test.go` (132) | Stay green through S6 and S8, except the old-shape test above; fixtures that write a site keep today's words until S14, which rewrites their site text. |
| rpg-api `tableconv/convert_test.go`, `v1alpha1/table_move_test.go`, `v1alpha2/convert_act_test.go` | S12 rewrites fixtures that build `tablegame` types; assertions unchanged; adds the offers case. |
| rpg-api `internal/integration/session/table_*_acceptance_test.go` (13), `sessionworld/senders_test.go` (4) | Stay green at S12; S14 rewrites their `testdata/*.yaml` to the authored words. |
| web `tableState.test.ts` `tableControls` cases | S13 rewrites: the offers come from the server; the cases that derived `turn` from `kind` and keep from `keepAtLeast` are deleted with the derivation. |
| `dungeonspec/contenthash_test.go` `TestTheCastlesContentHashIsPinned` | Moves in S14 only if the castle fixture writes a game; the builder checks and lists it. |

## The slices

Each slice below is the task contract; the issue body filed for it carries
the same contract in the story skill's order (Story, Outcome, Rests on, Path,
Tests, Done means, Leave alone, From build-slice, Report, PRs).

### S1: `play/pieces`, the pieces kit leaf

**Delivers:** R3, R4, R5 (roll, move, turn, reveal), R17, R22.
**Owner:** rpg-toolkit, new module `github.com/KirkDiggler/rpg-toolkit/play/pieces`.
**Prerequisites:** none.
**Files (new):** `play/pieces/{go.mod, doc.go, rules.go, board.go, verbs.go, view.go, data.go, milestone.go, errors.go}` and tests; `docs/ideas/play/pieces/design.md` (R1–R10 in the family's form); `play/README.md` lists the module.
**Interfaces:**

```go
type Face struct { Name string; Value int; Marks map[string]string }
type Kind string                    // KindDie = "die" (the only kind built)
type Source struct { ID string; Kind Kind; Faces []Face }
type Seen string                    // SeenOwner, SeenEveryone, SeenNobody
type Place struct { ID string; Seen Seen; CountOnly bool; ShownAfterSeconds int }
type Holding struct { Source string; Count int; Place string }
type Rules struct { Sources []Source; Places []Place; Start []Holding }
const NoFace = -1
type Piece struct { Source string; Face int } // Face indexes Source.Faces, or NoFace
func New(in *NewInput) (*Board, error)       // NewInput{Rules; Players []core.EntityID}
func (b *Board) Roll(in *RollInput) (*RollOutput, error)     // {Player; From []string; To string; Faces []int; At time.Time}
func (b *Board) Reveal(in *RevealInput) (*RevealOutput, error) // {Player; From, To string; At time.Time}
func (b *Board) Move(in *MoveInput) (*MoveOutput, error)     // {Player; From, To string; Picks []int; Rest string; At time.Time}
func (b *Board) Turn(in *TurnInput) (*TurnOutput, error)     // {Player; Place string; Index, Face int} → Output.From
func (b *Board) Pieces(in *PiecesInput) ([]Piece, error)     // the whole truth, for the author and record
func (b *Board) ViewFor(in *ViewForInput) (View, error)      // {Viewer core.EntityID}
func (b *Board) Sum(in *SumInput) (int, error)               // {Player; Place}: add the values
func (b *Board) ToData() BoardData
func LoadBoard(data BoardData, rules Rules) (*Board, error)
```

Milestones `rolled`, `revealed`, `moved`, `turned`, each with `Player`,
`Place`, `Faces`. Every place is per player in this version. `View` is
`{Players []PlayerView{Player; Places []PlaceView{Place; Count int; Pieces []Piece}}}`;
`Pieces` is nil where the place's rule hides them from the viewer.
**Behavior:** `New` refuses, with `ErrBadRules` naming the field: a `Face`
whose `Name` is empty or repeated within its source, a source with no faces,
an unknown `Kind`, an unknown `Seen`, a holding naming a missing source or
place. `Value` is a plain `int` because 0 is a real value (Lady's Favor's
"3"); a value the author left out is refused where it is written, in the
site (S14, a pointer in the spec), and S6's translation states every value. `Roll` moves every piece
in `From` places into `To`, sets faces from `Faces` (len must equal the
pieces moved, `ErrBadFaces`; each in range, `ErrBadFace`) and stamps `To`
filled at `At`. `Reveal` refuses `ErrTooSoon` before
`ShownAfterSeconds` have passed since `From` was filled. `Move` appends picks
in pick order to `To` and, when `Rest` is set, the unpicked to `Rest`
(`ErrBadPick` on repeat or range). `Turn` sets one piece's face and returns
the old one. `Move` takes the server's `At` too: a move out of a place still in its shown-after wait is refused `ErrTooSoon`; a zero `At` is refused on `Roll`, `Reveal` and `Move`; `To == From` and `Rest == From` are refused. Every verb is atomic. No randomness, no clock read.
**Tests (written first; each fails before because the package does not exist):**
`TestASourceWithAFaceWithNoNameIsRefused`, `TestRollFillsTheCupWithTheFacesHandedIn`,
`TestRollRefusesTheWrongNumberOfFaces`, `TestRevealBeforeShownAfterIsRefusedTooSoon`
(asserts `errors.Is(err, ErrTooSoon)` on a fresh board), `TestRevealAtShownAfterIsAllowed`,
`TestMoveKeepsPickOrderAndSendsTheRestBack`, `TestTurnChangesOneFaceAndReportsTheOld`,
`TestViewForShowsTheOwnerTheirCup` (positive first), `TestViewForHidesAnotherPlayersCupFaces`,
`TestViewForWideningFails` (a table test: for every place with `SeenOwner`,
every viewer other than the owner gets nil `Pieces`; the test fails if any
non-owner gets faces), `TestCountOnlyShowsACountToEveryone`, `TestSumAddsTheStatedValues`
(face "3" value 0 counts 0), `TestVerbsAreAtomic`, `TestRoundTrip`,
`TestLoadBoardRefusesUnreachableState`, `TestNilInputs`, `TestTheModuleRequiresOnlyCore`
(reads go.mod; any require but `core` and testify fails).
**Verification:** `env -C <worktree>/play/pieces go test -race ./...`;
`go vet ./...` and `golangci-lint run ./...` inside the module (root
`make lint` does not reach `play/*`); `play/knowledge/map.md` draws the module.
**Completion evidence:** the suite passes; tag `play/pieces/v0.1.0` exists on the merge commit.

### S2: `play/game`, the base game leaf

**Delivers:** R2, R6 (scores in the game in progress), R12/R20 (the closed words refused by name), R24 (asks by opaque key), R22.
**Owner:** rpg-toolkit, new module `.../play/game`.
**Prerequisites:** none (parallel to S1).
**Files (new):** `play/game/{go.mod, doc.go, definition.go, check.go, game.go, settle.go, data.go, milestone.go, errors.go}` and tests; `docs/ideas/play/game/design.md`; `play/README.md`.
**Interfaces:**

```go
type StepWord string // StepSetup, StepOpen, StepTurns, StepRound, StepRepeat, StepSettle
type TestKind string // TestHolds, TestEmpty, TestNotEmpty, TestPlayersLeft, TestReaches
type Test struct { Kind TestKind; Count string; N int } // Count names a handed-in count or a score
type Step struct { Word StepWord; Done, Until []Test; Steps []Step; Into string }
type Move struct { Name string; OnTurn bool; When []Test; Uses string; OncePerHand bool; Ask string; Sets string }
type Score struct { Name string; PerPlayer, PerHand bool; Start int }
type WinnerRule string // WinLowest, WinHighest
type TieRule string    // TieSplit: the Pot score split evenly; the remainder to Carry
type Definition struct { ID, Name string; Steps []Step; Moves []Move; Scores []Score;
    Winner WinnerRule; Tie TieRule; Pot, Carry string }
func Check(in *CheckInput) error                        // ErrUnknownWord names the word and the list
func New(in *NewInput) (*Game, error)                   // {Definition; Players []core.EntityID}
func (g *Game) Offered(in *OfferedInput) ([]string, error) // {Player, Active core.EntityID; Counts map[string]int}
func (g *Game) Apply(in *ApplyInput) (*ApplyOutput, error) // same fields + Move; Output{Milestones; Waits *Ask}
type Ask struct { Key, Move string; Player core.EntityID }
func (g *Game) Answer(in *AnswerInput) (*AnswerOutput, error) // {Key string; Player; Result int}
func (g *Game) Add(in *AddInput) (*AddOutput, error)          // {Score; Player; Amount}
func (g *Game) Done(in *DoneInput) (bool, error)              // {Player; Counts}
func (g *Game) Fold(in *FoldInput) (*FoldOutput, error)
func (g *Game) Settle(in *SettleInput) (*SettleOutput, error) // {Totals map[core.EntityID]int} → Winners, Shares, Carry
func (g *Game) Score(in *ScoreInput) (int, error)
func (g *Game) ToData() GameData
func Load(data GameData, def Definition) (*Game, error)
```

**Behavior:** whose go is an input (`Active`); the game holds no order.
`Offered` lists the moves whose `When` tests hold for that player, that have
uses left (a move with no `Uses` has no limit), and that are not spent for the hand; a move with `OnTurn` is offered only
to the active player (roll, show, keep); one without it to any player
still in (watch, palm under one's own cup). `Apply` refuses `ErrNotOffered`, `ErrWaiting` while an ask is open,
`ErrNoUses`; it decrements `Uses`; a move with `Ask` returns `Waits` and holds
it open; `Answer` with that key sets `Sets` to `Result` and closes it
(`ErrNoAsk` otherwise). `Settle`: one player left wins all; else `Winner`
over `Totals`; `TieSplit` gives each winner `Pot / len(winners)` and sets
`Carry` to the remainder; shares plus carry equal the pot. `Check` refuses
any word or test kind outside the lists, by name.
**Tests (written first):** `TestCheckRefusesAWordOutsideTheListByName`
(asserts the message names the word and the allowed list),
`TestCheckRefusesATestKindOutsideTheList`, `TestOfferedListsAMoveWhoseWhenHolds`
(positive first), `TestOfferedLeavesOutAMoveWhoseWhenFails`,
`TestApplyRefusesAMoveNotOffered` (reason asserted on a fresh game),
`TestUsesCountDownAndRefuseAtZero`, `TestAMoveWithAnAskWaitsAndTheAnswerSetsTheScore`,
`TestApplyRefusesWhileAnAskIsOpen`, `TestScoresBelongToTheGameNotTheDefinition`
(two games from one definition count apart), `TestDoneReadsTheHandedInCounts`,
`TestSettleLowestWins`, `TestSettleTieSplitsAndCarriesTheRemainder`,
`TestSettleOneLeftWinsAll`, `TestVerbsAreAtomic`, `TestRoundTrip`,
`TestTheModuleRequiresOnlyCore`, `TestNilInputs`.
**Verification:** `env -C <worktree>/play/game go test -race ./...`; `go vet`
and `golangci-lint run ./...` inside the module; `play/knowledge/map.md`.
**Completion evidence:** tag `play/game/v0.1.0`.

#### S2 amendment: the game runs its own steps, hand after hand (R27, R28)

Built on S2's branch and pull request. The contract, in full in the
amendment's issue body:

- `Step` gains `Moves []string` (on `turns`/`round`), `Cost string` (an
  `open` step's opaque cost key), `Do []string` (a `setup` step's opaque verb
  keys) and `From string` (a `settle` step's score). `Definition.Pot` and
  `Definition.Carry` go: what a settle cannot divide stays in `From`, which
  is how the carry joins the next hand's pot, as today.
- `Next() (Wait, error)` and every mutating verb's `Next Wait`. The wait
  kinds are `pay`, `set_up`, `moves`, `ask`, `counts`, `settle` and `hand`,
  each with its position `At []int` and what it names.
- `Offered` lists only the current step's moves, and only at `moves`.
- `Apply` leads to `ask` or `counts`; `Answer` leads to `counts`.
- `Advance{Player, Counts}` ends a go (the `turns` `Done` tests, or one
  `OnTurn` move in a `round`) and the step when every player still in has
  had their go, or at once when the step's `Until` holds.
- `repeat` runs its inner steps until its `Until` holds.
- `Paid{Player, Amount}`, `SetUp{Keys}` and `Settle{Totals}` are valid only
  at their own wait.
- `NextHand{Players}` is valid only at `hand`. It resets per-hand scores,
  once-per-hand marks and folds, and keeps every other score.
- `EndHand` ends a hand without a settle. `Fold` of the asked player cancels
  the ask.
- `Game.Done` is removed. `GameData` gains `Hand`, `At`, `Over`,
  `Reporting`.
- Done means adds `golangci-lint run ./...` inside the module and the
  `play/knowledge/map.md` check.

The six step words and five tests are enough for Lady's Favor with these
fields; no word is added.

### S3: coin is a pool the sheet answers

**Delivers:** R18 mechanism (the lead's call).
**Owner:** rpg-toolkit `rulebooks/dnd5e` (`combat`, `character`, `monster`).
**Prerequisites:** none.
**Files:** `combat/pool_source.go` or a new `combat/coin.go` (`const CoinPool coreResources.ResourceKey = "coin"`, amounts in copper); `character/ledger.go` (`PoolLeft`, `SpendPool` answer `CoinPool` from `c.wallet`); `monster/data.go` (`Wallet currency.Money` with `json:"wallet,omitempty"`), the live `Monster` holds it, `monster/ledger.go` answers `CoinPool`; tests beside each.
**Behavior:** `PoolLeft(CoinPool)` is the wallet in copper; `SpendPool(CoinPool, n)` subtracts `n` copper and marks the sheet (character `poolChanged`, monster `dirty`). A character's own resource named `coin` (none exist) would shadow it: the builder confirms none exists (F-check). A monster with no wallet answers 0 and a coin cost is refused at the gate.
**Tests:** `TestCoinIsAPoolTheWalletAnswers` (character with 2 sp answers 20),
`TestSpendingCoinLowersTheWallet`, `TestAMonsterWalletRoundTrips` (omitted when zero),
`TestAMonsterWithNoWalletCannotPayCoin` (asserts `combat.CanPay` false and `Pay`'s reason).
**Verification:** `env -C <worktree>/rulebooks/dnd5e go test -race ./combat/... ./character/... ./monster/...`, then `go test ./...` in the module.

### S4: the door pays with no machine

**Delivers:** R18 (paid at the door), R6.
**Owner:** rpg-toolkit `rulebooks/dnd5e/resolution`.
**Prerequisites:** S3's tag; resolution's go.mod moves `rulebooks/dnd5e` from v0.275.0 to it (a large jump: the builder runs the module's whole suite).
**Files:** new `resolution/pay.go`, `resolution/pay_test.go`.
**Interfaces:** `PayInput{Character *character.Data | Monster *monster.Data (exactly one); Cost *Cost; Budget combat.PoolSource}`; `PayOutput{DirtyCharacters []*character.Data; DirtyMonsters []*monster.Data}`; `func Pay(ctx, *PayInput) (*PayOutput, error)`; `func CanPay(ctx, *PayInput) (bool, error)`. Built on the same attach path as `RollSkill` (`attachChecker`) and `payAtTheDoorFrom`.
**Tests:** `TestPayChargesCoinFromTheSheet`, `TestPayRefusesWhatTheSheetCannotCoverWithErrCannotPay` (reason asserted, nothing dirty), `TestPayTakesAPoolFromTheBudget`, `TestCanPayChangesNothing`, `TestPayRefusesBothOrNeitherSheet`.
**Verification:** `env -C <worktree>/rulebooks/dnd5e/resolution go test -race ./...`.

### S4b: a cost that names only pools is paid with no turn (on the operator's ruling)

**Delivers:** R18 for a player who is not in a fight.
**Owner:** rpg-toolkit `rulebooks/dnd5e` (`combat`), then `resolution`.
**Filed only if** the operator rules option (a) on rpg-project#1612.
**Contract:**
- `(*SpendProfile).namesOnlyPools()` beside `movesNothing`.
- `check` refuses out of combat only when `!l.InCombat() && !p.namesOnlyPools()`.
- The `Ledger.InCombat` doc says the same.

**Tests:** `TestAPoolOnlyCostIsPaidOutOfCombat`, `TestAPoolOnlyCostOutOfCombatIsRefusedForTheAmount`, `TestAPoolAndASlotOutOfCombatIsRefused`, `TestABudgetOnlyCostIsPaidOutOfCombat`, and the positive `TestASheetOutOfCombatPaysAPoolOnlyCost` (from the ki row of `TestASheetOutOfCombatCannotPay`). `TestNotInCombatPaysNothing`, `TestAProfileThatMovesNothingIsPayableOutOfCombat`, `TestASlotGrantOutOfCombatIsRefusedAndChangesNothing` and `turn_refresh_test.go` stay green. In `resolution`, the pin moves first and alone; `seekerWithCopper` drops its economy stamp; new `TestACharacterOutOfAFightPaysCoin`.

### S5a: the table's game on the leaves, beside tablegame

**Delivers:** R1, R3, R5, R14, R17, R24, R27, R28.
**Owner:** rpg-toolkit `rulebooks/dnd5e/tableplay/internal/handplay` (new internal package).
**Prerequisites:** S1, S2 tags; `play/clock v0.2.0`. The pin move goes first, alone.
**Contract:**
- `handplay.Rules{Pieces pieces.Rules; Play game.Definition; Verbs []MoveVerbs; Kept string}`, with `Check`.
- `MoveVerbs{Move; Verb (roll, reveal, move, turn); From []string; To, Rest string; AtLeast int}`.
- `Table` with `New`, `Load`, `ToData` (`Data{Game, Board, Clock}`, each `omitzero`).
- The verbs `Deal{Players}`, `Paid{Player, Amount}`, `Offered{Player}`, `Move{Player, Move, Picks, Index, Face, Faces, At}`, `Answer{Player, Key, Total}`, `Fold`, `Settle`, `EndHand`; and `Hand()` and `Score`.
- `Event` kinds carry `tablegame`'s milestone strings.

It drives the game's waits, carries each move out with the kit's verbs, and passes the go on a `clock.Turn`. Faces are reported by their position in the source counting from 1.
**Tests:** `TestEventsMatchTablegameForTheSameHand` (parity, a tie on an odd pot included), `TestTheCarryIsThePotsRemainderAndJoinsTheNextHand`, `TestAMoveTheStepDoesNotOfferIsRefused`, `TestTheTurnPassesByTheClock`, `TestPalmTurnsAPieceInTheCupAndWaitsOnItsAsk`, `TestWatchWaitsOnPerception`, `TestAShowInsideTheBeatIsTooSoon`, `TestOneSeatLeftWinsTheWholePot`, `TestEveryoneFoldsVoidsTheHand`, `TestTheTableRoundTrips`, `TestTheModuleImportsNoRulebookRoll`, `TestLadysFavorRulesCheck`. No existing test changes.
**Verification:** `go test -race -count=1 ./...` and `golangci-lint run ./...` in `rulebooks/dnd5e`.

### S5b: tableplay runs on handplay behind the same verbs and the same inputs

**Delivers:** R14, R21, R23, R27, R28 through `tableplay`'s own verbs.
**Ruled:** (A) on the beat. The issue body (rpg-project#1625) is the contract; it supersedes the summary below where they differ: inputs kept, `SittingData.Table` becomes `Seats`, `Button` and `Play`, and the pot verbs are used for a fine, an award and a call-off.
**Contract:**
- `tableplay` exports aliases `GameRules = handplay.Rules`, `MoveVerbs`, `Verb` and the verb constants.
- `Game{ID, Name, Rules GameRules, Slots, Cheats}` with `Cheat{Name, Skill}`.
- `SittingData` replaces `Table` with `Seats`, `Button`, `Play handplay.Data`, `Dealt`. `Watch` and `Turns` become scores; `Cup` stays.
- The old shape is refused by name.
- Every verb keeps its signature, steps, views and wallet changes. `play/tablegame` leaves `tableplay`.

**Tests:** new `TestTheTableDrivesTheGamesSteps`, `TestAPalmIsTheGamesMove`, `TestASittingInTheOldShapeIsRefusedByName`, `TestTheGameKeepsItsDefinition`. The stay-green, rewritten and deleted lists are in the issue body and in "What happens to every test" below.
**Verification:** as S5a.

### S6: the session runs the rebuilt table

**Delivers:** R21 through the real seam.
**Owner:** rpg-toolkit `rulebooks/dnd5e/session`.
**Prerequisites:** S5b's dnd5e tag. A pin move first and alone, then five test lines that read `SittingData.Table`. `gameOf` is unchanged until S14.
**Files:** `session/launch.go` (`gameOf` translates today's compiled words into `tableplay.Game`: six faces `{Name: "1".."6", Value: faceScores[i]}`, places, the steps of Lady's Favor as in S5 (open with Cost `stake` and Into `pot`; turns with its Moves, Done `kept holds 5`, Until `players-left 1`; settle From `pot`) and its moves, `palm` from `cheats`: `UsesPerHand > 0` gives `Uses: "palm-uses"` starting there, 0 gives no `Uses` and no limit); `session/table_move.go` (imports of `tablegame` removed); test fixtures; `go.mod`.
**Behavior:** a translation of the site's current words, deleted by S14. Nothing visible changes.
**Tests:** every `session/table_*_test.go` stays green except `TestASittingSavedWithTheOldTurnedListLoadsAndPlaysOn`, deleted with the old shape; new `TestGameOfStatesEveryFacesValue`.
**Verification:** `env -C <worktree>/rulebooks/dnd5e/session go test -race ./...`.

### S7: stakes and palm through a door; the table offers moves

**Delivers:** R6 (cost at the door; a game grants moves), R18, R19, R11 (the server says what a seat may do), one-door (an NPC's move is the same move).
**Owner:** rpg-toolkit `rulebooks/dnd5e/tableplay`.
**Prerequisites:** S3 and S5b (same module). Does not wait on S4b: it is tested with a recording door.
**Interfaces:**

```go
type Door interface {
    CanPay(ctx context.Context, in *PayAsk) (bool, error)
    Pay(ctx context.Context, in *PayAsk) error
}
type PayAsk struct { Member string; Profile *combat.SpendProfile; Budget combat.PoolSource }
type OfferedMove struct { Name, Sends string; AtLeast int; Skill string; UsesLeft *int }
// View gains Offered []OfferedMove (ViewFor only, the viewer's own; ViewOf leaves it nil)
// DealInput, RollInput, KeepInput, TurnInput, WatchInput, LeaveInput gain Door Door
// DealInput loses Wallets; SittingData loses Purses; GuardSeat keeps Purse for launch only
```

At the game's `WaitPay` (its open step's `Cost` key `stake`), each dealt
seat pays `{Pools: {combat.CoinPool: stake}}` at the door and the table calls
`game.Paid` with the stake; a seat whose `CanPay` is false is not dealt in
(today's rule, decided before `NextHand` names the hand's players). `palm` costs
`{Pools: {"palm-uses": 1}}` with the game in progress as the `Budget`
(`gameBudget` implements `combat.PoolSource` over the `palm-uses` score).
Every guard move (`playOn`) calls the same move function a player's verb
calls. Payouts stay `WalletChange` for players and guards alike (R19).
**Tests:** `TestAStakeIsAskedOfTheDoorForEverySeat`, `TestASeatTheDoorRefusesIsNotDealtIn`
(reason on a fresh deal), `TestPalmPaysOneUseFromTheGamesBudget`,
`TestTheViewOffersTheSeatItsMoves` (positive: roll is offered to the active
seat), `TestAnotherSeatIsNotOfferedMyMoves` (widening test: fails if a
viewer's `Offered` holds another seat's), `TestAGuardsKeepGoesThroughTheSameMoveAsAPlayers`,
`TestSettlePaysTheWinnersAsWalletChanges`; rewrites listed above.
**Verification:** `env -C <worktree>/rulebooks/dnd5e go test -race ./...`.

### S8: the session pays the table's stakes at the door

**Delivers:** R18, R19 end to end.
**Owner:** rpg-toolkit `rulebooks/dnd5e/session`.
**Prerequisites:** S4, **S4b**, S6, S7 tags: a seated player out of a fight pays the stake only after S4b. Also: a coin refusal a player reads names coin and the amount short, and `session/afford.go` labels a coin shortfall as coin, never "charges" (from the review of S3).
**Files:** new `session/table_door.go` (`tableDoor` implementing `tableplay.Door` over `resolution.Pay` / `CanPay`, holding dirty sheets through `pendingSheets` and `replaceMonsterSheet`); `launch.go` (a seat's purse is set on the monster's sheet `Wallet` at launch); `table_move.go` (`applyWallets` applies a guard's change to his sheet; `tableWallets` removed); `tables_read.go` and `table_move.go` fill `SeatView.Purse` from the guard's sheet after `ViewFor`.
**Tests:** `TestAStakeIsPaidAtTheDoor`, `TestAGuardsPurseIsOnHisSheetAtLaunch`, `TestAGuardsWinningsLandOnHisSheet`, `TestAPlayerWhoCannotCoverIsNotDealtIn` stays green; `TestAHandIsPlayedForCoins` stays green.
**Verification:** session suite.

### S9: withdrawn

Ruling 31 (design R31) keeps a seated creature on the world's clock and lets
an NPC go of a hand by being asked, which the table already does. The
seating slice as scoped (seating as a transfer, the encounter holding a
game's clock, the one door opened to a game's moments) is withdrawn; none of
it was built. What may replace it is a small slice for a player's seat when
his character is pulled into a fight (design Open 5), scoped after the review
of rpg-project#1616 reports what it observed.

### S17: a fight breaking out at a table calls the hand off (ruling 32)

Re-scopes rpg-project#1617. It is built after S8b, and lives in `session` alone. No encounter read and no table change: `ClockOf` and `tableplay.CallOff` already exist.
- **The call-off.** In `commitAt`, beside `settleCheckWindows`, every table with an open hand and a seated creature in a fight is called off: every stake back as credits, the `called_off` step carrying the sentence, the cup unseen, the carry left in the pot, seats kept.
- **No deal during the fight.** A deal is refused, and `deal` is not offered, while a seated creature is in a fight. This is asked fresh, with nothing stored.
- **Doors left open:** the carry, no unseating, one hook for a later steal or refund. Seen.

### S18: guards wait under the cup; watch any time (ruling 33)

Six slices:
1. **S18a** (toolkit `tableplay`): a guard's go is no longer played whole inside one move.
   - His roll waits under his cup for the beat.
   - `PlayOn`, offered with `NotBefore` to every seated member, carries the table on after the wait: his `rolled` moment, cheat, show and keep.
   - A watch made during the wait counts, because the cheat and `compare` run only inside the `PlayOn` that follows.
   - The `roll` notice becomes a game score.
   - Draw-order pins are re-recorded, with `TestTheDrawsKeepTheirOrderAcrossTheNudges` proving the order holds.
2. **S18b** (toolkit `session`): the `play_on` move.
3. **S18c** (protos): `TABLE_MOVE_SEND_PLAY_ON` and `TablePlayOn`.
4. **S18d** (web, seen): sends `play_on` when the wait ends, on the server's clock.
5. **S18e** (rpg-api, seen): pins and the arm.
6. **S18f** (toolkit, seen): Watch between hands means watch the next hand, rolled at the deal.

**Deploy order:** protos, then web, then toolkit, then the API pin. An older web would leave a hand sitting at the first guard.

### S19: the drinking contest, toolkit only (ruling 34)

See `drinking-contest.md` for the table of slices:
- rpg-project#1642: S19a, `resolution.RollSave`;
- rpg-project#1643: S19b, an ask's outcome and a raise;
- rpg-project#1644: S19b2, seat between hands (S18f's newcomer gap);
- rpg-project#1645: S19c, the hand engine without pieces;
- rpg-project#1646: S19d, the table plays an authored pieceless game;
- rpg-project#1647: S19e, the session's save and status;
- rpg-project#1648: S19f, the contest through the session.

S19a, S19b and S19b2 run in parallel; then S19c through S19f in order. The wire, server and screen follow in one carry-out batch before the playtest (rpg-project#1605, the operator's decision).

### S20: requests, the game asks the rulebook through one shape (rulings 35, 36)

A go to build, toolkit only:
- rpg-project#1649: S20a, `play/game` carries requests on a move's ask and effects on moments;
- rpg-project#1650: S20b, `handplay` carries requested effects and drops `FailStatus`;
- rpg-project#1651: S20c, `tableplay`'s one `Host` registry of read and change kinds, with Lady's Favor moved onto it and nothing changed in play;
- rpg-project#1652: S20d, the session answers the kinds;
- rpg-project#1653: S20e, a status that is only a name and an end;
- rpg-project#1648: S19f, rewritten, the contest through the session on requests.

Order: S20a and S20e in parallel. Then S20b (needs S20a's `play/game` tag), S20c (same module as S20b), S20d (needs S20c's dnd5e tag), and S19f (needs S20d, plus S20e's encounter tag).

### S10: watching is a status (scout first)

**Delivers:** R1 (a rule that listens is a status).
**Scout question:** How is a condition placed on a character sheet and a
monster sheet for a bounded time (one hand), read on the skill-check chain
inside `resolution.RollSkill` to impose disadvantage, and removed at hand
end? Name the condition ref (today `refs.Rules.WatchingAndCheating()` is a
modifier source, `session/table_checker.go`), where conditions register,
and whether a monster sheet carries conditions. Until scouted, the `Situation`
stays and every watch test stays green.

### S11: the wire carries the moves a seat may make

**Owner:** rpg-api-protos. **Files:** `dnd5e/api/session/v1alpha2/table.proto`:
`message TableMoveOffer { string move = 1; string sends = 2; int32 at_least = 3; string skill = 4; optional int32 uses_left = 5; }`
and `repeated TableMoveOffer offered = 13;` on `GameTable`. Additive.
**Verification:** `make test` and `make generate` in rpg-api-protos.

### S12: rpg-api on the rebuilt table

**Owner:** rpg-api. **Files:** `go.mod` (session, dnd5e, resolution, encounter tags; `play/tablegame` dropped), `internal/handlers/dnd5e/session/tableconv/convert.go` (`GameTableToProto` maps `View.Offered`), fixtures in `tableconv/convert_test.go`, `v1alpha1/table_move_test.go`, `v1alpha2/convert_act_test.go`.
**Tests:** `TestGameTableToProto_TheViewersOffersAreCarried`, `TestGameTableToProto_NoOffersIsAnEmptyList`; every table acceptance test stays green.
**Verification:** `make test` in rpg-api (`go test -short -race ./...`).

### S13: the web renders the offers

**Owner:** rpg-dnd5e-web. **Files:** `src/components/session/tables/tableState.ts` (`tableControls` reads `table.offered`; `turnOffer` and the `keepAtLeast` read deleted), `TablePanel.tsx`, `tableState.test.ts`. The cup's own show timer (`useCupShow`) is unchanged.
**Tests:** "offers only what the server offered", "keep needs the offer's at_least", "no palm button when no palm offer"; the deleted cases listed above.
**Verification:** `npm run test:run`, `npm run ci-checks` under Node 22. Seen.

### S14: an author writes the game in the site (waits on R25)

**Owner:** rpg-toolkit `encounter/dungeonspec`, then `session`; rpg-api fixtures.
**Blocked by:** the operator's spelling of the words (R25), shown as before/after pairs.
**Path once spelled:** `GameSpec` takes the authored game (sources with faces and values, places, start, steps in the six words with each `turns`/`round` step's moves, an `open` step's cost key and score, a `setup` step's verb keys, a `settle` step's score, moves with verbs, scores, winner, tie) as new fields, omitted when empty in `CompiledGame`; the old words (`dice`, `sides`, `keepAtLeast`, `faceScores`, `wins`, `cheats[].kind`) are refused by name with the replacement, in the retired-words pattern (`dungeonspec/retired_words.go`); the compiler calls `game.Check` for the closed words; `session.gameOf`'s translation is deleted. Every site fixture (toolkit tests, rpg-api `testdata/table-*.yaml`, `sessionworld/testdata/table-list-site.yaml`) is rewritten. Seen by the author.

### S15: retire `play/tablegame`

**Owner:** rpg-toolkit. Delete `play/tablegame/` and its design doc's status; drop the require from every go.mod (dnd5e once S5a's parity test is removed with it, session after S6). Its 34 tests go with it. Tags stay in history.
**Verification:** `git grep -n 'play/tablegame' -- '*.go' '*/go.mod'` prints nothing in toolkit and rpg-api.

### S16: the walk site and the playtest

The mess hall table on the walk site written in the authored words (palm, 3
uses per hand, beat 3 seconds); the playtest checklist: stake, roll under the
cup, show after the beat, keep, roll again, settle and the pot paid, palm and
its count, the watch, the catch, two NPC gamblers answering from their lists,
a dealt-in player cannot walk away mid-hand. Seen.

## Checks run on this plan

- Each task's tests agree with its prescribed change: yes, except S9 and S10,
  which cannot name tests until scouted (marked).
- Every requirement has an owner and a proof (coverage table); R25 and R26
  are the operator's and block only S14 and the row words.
- Persistence: `SittingData` changes shape in S5 and old saves are refused by
  name; monster sheets gain `wallet` in S3. Generated bindings: S11. Pins:
  every slice names its tag. Removal of replaced paths: S6 (translation added),
  S14 (translation deleted), S15 (module deleted), S13 (web derivation deleted).
- The integration check exercising the real seam: rpg-api's table acceptance
  tests at S12, and S16 on the laptop stack.
- The game's clock lives in `SittingData` (`handplay.Data.Clock`), beside the
  encounter's world clock; ruling 31 (design R31) keeps it there, and S9's move
  into the encounter is withdrawn.
</content>
</invoke>
