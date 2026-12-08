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

## Sequence

```mermaid
flowchart LR
  S1[S1 play/pieces] --> S5
  S2[S2 play/game] --> S5
  S3[S3 coin as a pool: dnd5e] --> S4[S4 resolution.Pay] --> S8
  S5[S5 tableplay on the leaves: dnd5e] --> S6[S6 session on the rebuilt table]
  S5 --> S7[S7 stake and palm through a Door; moves offered: dnd5e]
  S3 --> S7
  S7 --> S8[S8 session: the table's door; guard coin on sheets]
  S6 --> S8
  S8 --> S9[S9 seating is a transfer: scout first]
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
| S5 | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S6 | toolkit `rulebooks/dnd5e/session` | unseen (the walk checks play unchanged) |
| S7 | toolkit `rulebooks/dnd5e` (`tableplay`) | unseen |
| S8 | toolkit `rulebooks/dnd5e/session` | unseen |
| S9 | toolkit `encounter`, then `session` (scout first) | **seen**: a dealt-in player cannot walk until the hand ends |
| S10 | toolkit `rulebooks/dnd5e`, `session` (scout first) | unseen |
| S11 | rpg-api-protos | unseen |
| S12 | rpg-api | unseen |
| S13 | rpg-dnd5e-web | **seen** |
| S14 | toolkit `encounter` (`dungeonspec`), `session`; rpg-api fixtures | **seen** by the author |
| S15 | toolkit (delete `play/tablegame`) | unseen |
| S16 | walk site, playtest | **seen** |

Seen slices wait for the operator's look on :3030 before merge; unseen slices
merge after one independent review.

## Requirement coverage

| Requirement | Slices | Proof |
|---|---|---|
| R1 who is in is a clock | S5, S9 | S5 `TestTheTurnPassesByTheClock`; S9 `TestADealtInPlayerIsOffTheWorldClock` |
| R1 a listening rule is a status | S10 | S10 `TestWatchingIsAStatusThatPutsHisPalmAtDisadvantage` |
| R2 base holds steps, moves, scores, end, winner, tie; values only | S2 | S2 suite; `TestTheModuleRequiresOnlyCore` |
| R27 the base game runs its steps; every wait is a value | S2 amendment, S5 | S2 `TestLadysFavorPlaysThroughItsStepsAlone`, `TestAMoveOfAnotherStepIsNotOffered`; S5 `TestTheTableDrivesTheGamesSteps` |
| R28 hand after hand; per-hand resets, the pot's remainder kept | S2 amendment, S5 | S2 `TestNextHandResetsPerHandAndKeepsTheRest`; S5 existing carry tests (`result_test.go` `TestATieListsEveryWinnerAndTheCarry`) stay green |
| R3 pieces, sources, places with a seeing rule, combining | S1 | S1 `TestViewFor*`, `TestSum*` |
| R4 every face states its value | S1, S6, S14 | S1 `TestSumAddsTheStatedValues`; S6 `TestGameOfStatesEveryFacesValue`; S14 `TestAGameWhoseFaceHasNoValueIsRefusedByName` |
| R5 piece verbs; palm uses turn unseen with its count | S1, S5 | S1 `TestTurn*`; S5 `TestPalmIsTheGamesMoveAndTurnsAPieceInTheCup` |
| R6 scores in the game in progress; cost at the door; a game grants moves | S2, S7 | S2 `TestScoresBelongToTheGameNotTheDefinition`; S7 `TestPalmPaysOneUseFromTheGamesBudget`, `TestTheViewOffersTheSeatItsMoves` |
| R7, R24 a character's roll is an ask by opaque key | S2, S5 | S2 `TestAMoveWithAnAskWaitsAndTheAnswerSetsTheScore`; S5 `TestWatchAsksTheCheckerThroughTheGamesKey` |
| R11 web derives nothing | S11, S12, S13 | S13 `tableState.test.ts` "offers only what the server offered" |
| R12, R20 the author writes the game in closed words, refused by name | S2, S14 | S2 `TestCheckRefusesAWordOutsideTheListByName`; S14 dialect tests |
| R13 seating is a transfer off the world's clock | S9 | S9 tests named after the scout |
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
| `tableplay` tests that build `tablegame.Rules` (`helpers_test.go`, `guard_internal_test.go` `TestGuardPicks`, `keep_internal_test.go`, `data_test.go` `TestSettingsRulesKeepTheLeafsKeys`) | S5 rewrites their fixtures to the authored definition; assertions unchanged, except `TestSettingsRulesKeepTheLeafsKeys`, deleted with `tablegame.Rules` and replaced by `TestTheGameKeepsItsDefinition`. |
| `tableplay/turn_count_test.go` `TestAnOldTurnedListLoadsAsOneTurnEach`, `session/table_limit_test.go` `TestASittingSavedWithTheOldTurnedListLoadsAndPlaysOn` | Pin an older save shape. Deleted in S5 and S6 with that shape; replaced by `TestASittingInTheOldShapeIsRefusedByName`. |
| `tableplay` purse and wallet tests (`deal_test.go` cover cases, `conservation_test.go`, `tools_test.go` `TestFine*`, `TestUnseatAGuardKeepsItsPurseRecorded`, `hand_test.go` `TestGuardWinsAndIsPaidIntoThePurse`) | S7 rewrites them for coin on sheets: same rules, coins read from the `Door` and payouts as `WalletChange`. |
| Every other `tableplay` test (cup, watch, turn count, sender, view flags, notes, results, cannot act, sitting, tools) | Stay green; only their fixture helper changes in S5. |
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

### S5: the table runs on the leaves and a clock

**Delivers:** R1 (whose go by a clock), R3, R5, R14 (palm a move in the game), R17, R21, R23, R24.
**Owner:** rpg-toolkit `rulebooks/dnd5e/tableplay`.
**Prerequisites:** S1 and S2 tags; `rulebooks/dnd5e/go.mod` requires `play/pieces`, `play/game`, `play/clock v0.2.0`.
**Files:** `tableplay/settings.go`, `sitting.go`, `moves.go`, `watch.go`, `guard.go`, `steps.go`, `view.go`, `tools.go`, `tell.go`, `answer.go` (keep-pick helpers take a `[]pieces.Face` in place of `tablegame.Rules`), `result.go`; new `tableplay/definition.go`; test helpers.
**Interfaces:**

```go
type Game struct {
    ID, Name string
    Pieces   pieces.Rules     // the d6 with six stated values; places unrolled, cup, showing, kept
    Play     game.Definition  // open (Cost stake, Into pot); turns (Moves roll/show/keep/watch/palm, Done kept holds 5, Until players-left 1); settle (From pot); scores pot, watch, palm-uses
    Verbs    []MoveVerbs      // each move's piece verbs, joined by name
    Slots    []string
    Cheats   []Cheat          // name and skill of each cheat move; UsesPerHand moves to Play
}
type MoveVerbs struct { Move string; Verb string; From []string; To, Rest string; AtLeast int }
// SittingData: Table tablegame.TableData is replaced by
//   Seats []string; Button string;
//   Game *game.GameData   // the game in progress across hands; nil before the first deal
//   Hand *HandData{ Board pieces.BoardData; Clock clock.TurnData; Dealt []string; Stake int }
// The carry is the game's pot score between hands (design R28).
```

Every exported verb keeps its signature (`Deal`, `Roll`, `Keep`, `Show`,
`Watch`, `Turn`, `Sit`, `Leave`, `SitOut`, tools, `ViewOf`, `ViewFor`); every
`Step`, `View` and `WalletChange` they return is unchanged.

**The table drives the game's steps; it owns no flow of its own (R27).** Each
verb reads `game.Next()` and does only what that wait names: at `WaitPay`,
`Deal` takes each dealt seat's stake (as today in this slice; through the
door in S7) and calls `Paid`; at `WaitMoves`, a seat's verb is refused unless
`Offered` lists it, then `Apply`, the move's piece verbs on the board (with
the server's `At`), `Answer` for an ask, and `Advance` with that seat's
place counts; a `GoEnded` milestone ends the go on the hand's `clock.Turn`
(`End`); at `WaitSettle` the table sums each seat's `kept` with
`pieces.Sum` and calls `Settle`; at `WaitHand` the next `Deal` calls
`NextHand` with the dealt seats and builds a fresh board and clock (the first
deal calls `game.New`). `Fold`, `Leave` and the tools call `game.Fold` or
`EndHand` and follow the returned wait the same way. The ask keys are
`"perception"` and the cheat's skill; `tableplay` maps a `game.Ask` to its
`Checker` and hands the total back with `Answer`. The catch (`compare`) stays
the composition's own rule (R16 names the opposed roll as missing).
A `SittingData` whose JSON has `table` and no `hand` is refused by `load`
with `ErrInvalidData` naming the old shape.
**Tests:** new `TestTheTableDrivesTheGamesSteps` (a deal leaves the game at `WaitMoves` with the pot paid; the last keep leaves it at `WaitHand` with the result recorded; a move the game's current step does not offer is refused in the table's words), `TestTheCarryIsThePotsRemainderAndJoinsTheNextHand`, `TestTheTurnPassesByTheClock`, `TestPalmIsTheGamesMoveAndTurnsAPieceInTheCup`,
`TestWatchAsksTheCheckerThroughTheGamesKey`, `TestTheGameKeepsItsDefinition`,
`TestASittingInTheOldShapeIsRefusedByName`, `TestAGuardRowThatTurnsUsesThePalmMove`.
Every existing test listed "stays green" above, including the three
draw-order pins.
**Verification:** `env -C <worktree>/rulebooks/dnd5e go test -race ./tableplay/...` then `./...`.

### S6: the session runs the rebuilt table

**Delivers:** R21 through the real seam.
**Owner:** rpg-toolkit `rulebooks/dnd5e/session`.
**Prerequisites:** S5's dnd5e tag.
**Files:** `session/launch.go` (`gameOf` translates today's compiled words into `tableplay.Game`: six faces `{Name: "1".."6", Value: faceScores[i]}`, places, the steps of Lady's Favor as in S5 (open with Cost `stake` and Into `pot`; turns with its Moves, Done `kept holds 5`, Until `players-left 1`; settle From `pot`) and its moves, `palm` from `cheats`: `UsesPerHand > 0` gives `Uses: "palm-uses"` starting there, 0 gives no `Uses` and no limit); `session/table_move.go` (imports of `tablegame` removed); test fixtures; `go.mod`.
**Behavior:** a translation of the site's current words, deleted by S14. Nothing visible changes.
**Tests:** every `session/table_*_test.go` stays green except `TestASittingSavedWithTheOldTurnedListLoadsAndPlaysOn`, deleted with the old shape; new `TestGameOfStatesEveryFacesValue`.
**Verification:** `env -C <worktree>/rulebooks/dnd5e/session go test -race ./...`.

### S7: stakes and palm through a door; the table offers moves

**Delivers:** R6 (cost at the door; a game grants moves), R18, R19, R11 (the server says what a seat may do), one-door (an NPC's move is the same move).
**Owner:** rpg-toolkit `rulebooks/dnd5e/tableplay`.
**Prerequisites:** S3 and S5 (same module).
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
**Prerequisites:** S4, S7 tags.
**Files:** new `session/table_door.go` (`tableDoor` implementing `tableplay.Door` over `resolution.Pay` / `CanPay`, holding dirty sheets through `pendingSheets` and `replaceMonsterSheet`); `launch.go` (a seat's purse is set on the monster's sheet `Wallet` at launch); `table_move.go` (`applyWallets` applies a guard's change to his sheet; `tableWallets` removed); `tables_read.go` and `table_move.go` fill `SeatView.Purse` from the guard's sheet after `ViewFor`.
**Tests:** `TestAStakeIsPaidAtTheDoor`, `TestAGuardsPurseIsOnHisSheetAtLaunch`, `TestAGuardsWinningsLandOnHisSheet`, `TestAPlayerWhoCannotCoverIsNotDealtIn` stays green; `TestAHandIsPlayedForCoins` stays green.
**Verification:** session suite.

### S9: seating is a transfer off the world's clock (scout first)

**Delivers:** R13.
**Scout question (before an issue can name exact symbols):** In
`rulebooks/dnd5e/encounter/clocks.go`, how does a member move between the
world `Tick` and a `Turn` bubble (`clock.Transfer`, around the code that
upholds R6), where are bubbles held in the encounter's data, and can the
encounter hold a game's `Turn` keyed by table id as a third `ClockKind`, so
that (a) the session seats a dealt-in creature by an encounter verb, (b)
`ClockOf` answers the game for him, (c) a fight forming pulls a seated
creature out by `Transfer`, and (d) settle, void, fold and leave transfer him
back? The scout names the verbs, the data field, and whether S5's
`HandData.Clock` moves into the encounter.
**Behavior to build once scouted:** dealt in = transferred to the game's
clock; back at settle, void, fold, leave; a player mid-hand who tries to walk
is refused in words. Seen.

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

**Owner:** rpg-toolkit. Delete `play/tablegame/` and its design doc's status; drop the require from every go.mod (dnd5e after S5, session after S6). Its 34 tests go with it. Tags stay in history.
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
- Finding: S5 holds the game's clock in `SittingData` so the table can move
  onto a clock before the encounter is scouted; S9 may move it into the
  encounter. That is a known second touch, chosen so S5 does not wait.
</content>
</invoke>
