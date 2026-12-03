# Table games: the wave contract

Story: https://github.com/KirkDiggler/rpg-project/issues/1458 (rulings R1 to R11 on https://github.com/KirkDiggler/rpg-project/issues/851).

This file fixes the shapes that cross between slices. A slice issue may add
private detail; it may not change a shape here. A shape that cannot be built as
written is a gap, reported to the lead.

Maps of the current code (read these, they carry `path:line` quotes at today's heads):
- engine: `/home/kirk/.claude/jobs/9b75f50e/tmp/map-engine.md` (rpg-toolkit @ 661ef406)
- wire and web: `/home/kirk/.claude/jobs/9b75f50e/tmp/map-wire.md` (protos 629da34, api 8c8ee17c, web c7af0e7e)
- the leaf's contract: `ideas/table-games/leaf-contract.md (a copy; the law is `docs/ideas/play/tablegame/design.md` in rpg-toolkit)`

Fresh read-only checkouts (never edit them): `/home/kirk/game-dev/<repo>/.worktrees/tg-read` for rpg-toolkit, rpg-api, rpg-dnd5e-web, rpg-api-protos.

## What is being built, in three passes

- **Pass 1, straight play (this wave).** Players sit down with guards at an authored table and play a pot game in turn for coins: deal, roll, keep, settle, leave. Guards play their own seats. Every layer is exercised: authoring, engine, wire, screen.
- **Pass 2, the moves.** Watch, cheat (turn a die), both at disadvantage, caught, talking your way out, a held catch, a watched seat.
- **Pass 3.** Raises and Persuasion on guards; the studio panel.

Nothing of pass 2 or 3 is built in pass 1, and pass 1 shapes leave room for them (additive fields, additive move kinds).

## Where each thing lives

| Thing | Owner | Why |
|---|---|---|
| A dice game in progress: seats, button, kept dice, pot, payout | `rpg-toolkit` `play/tablegame` (leaf, S1) | Rulebook-free; values only |
| What a D&D table adds: coins as money, guards' purses, how a guard plays, who is dealt in | `rpg-toolkit` `rulebooks/dnd5e/tableplay` (new package in the `rulebooks/dnd5e` module, S2) | Rules live in the rulebook; the session owns none |
| The authored game and table in a site file; the record door for table steps | `rpg-toolkit` `rulebooks/dnd5e/encounter` (+ `dungeonspec`) (S3) | Authoring compiles there; the story record is the encounter's |
| The per-run sitting, the host verbs, wallets, acts | `rpg-toolkit` `rulebooks/dnd5e/session` (S4) | Load, act, save; sheets go through the session's one sheet store |
| Wire messages | `rpg-api-protos` (S5) | |
| Handlers, access policy, act conversion, content | `rpg-api` (S6) | |
| The table on screen | `rpg-dnd5e-web` (S7) | |

The encounter never learns what a die face or a coin means; it carries table detail unread, as it carries `Consequence.Coins` and `ItemGrant.Item` today.

## Shape 1: the authored site (S3 produces, S4 and S6 consume)

Two new root keys in the single-room site dialect, beside `bundles:` and `templates:`.

```yaml
games:
  ladys-favor:
    name: Lady's Favor
    dice: 5
    sides: 6
    keepAtLeast: 1
    faceScores: [1, 2, 0, 4, 5, 6]   # what each face counts, face 1 first
    wins: low                         # low | high
    slots: [Wish, Wager, Leap, Favor, Fortune]   # optional; one word per die, for the guards to call out

gameTables:
  - id: mess-hall-table
    name: The mess hall table
    game: ladys-favor
    pay: pot                          # pot is the only value in pass 1
    stake: "2 sp"                     # each seat dealt in puts this in, per hand
    seats:
      - npc: <the placed creature's id, as other root lists name a placed creature>
        purse: "3 gp"                 # this guard's own coins at the table
```

Compiled output, new fields on `dungeonspec.Compiled`, plain structs with no import of `play/tablegame` or any rulebook:

```go
// CompiledGame is one authored dice game, as written.
type CompiledGame struct {
	ID          string   `json:"id"`
	Name        string   `json:"name"`
	Dice        int      `json:"dice"`
	Sides       int      `json:"sides"`
	KeepAtLeast int      `json:"keepAtLeast"`
	FaceScores  []int    `json:"faceScores"`
	Wins        string   `json:"wins"` // "low" | "high"
	Slots       []string `json:"slots,omitempty"`
}

// CompiledGameTable is one authored table: a game, a stake, and the creatures seated at it.
type CompiledGameTable struct {
	ID    string              `json:"id"`
	Name  string              `json:"name"`
	Game  CompiledGame        `json:"game"`  // the named game, folded in: the engine holds no game name to look up
	Pay   string              `json:"pay"`   // "pot"
	Stake string              `json:"stake"` // coins as the author wrote them ("2 sp"); the host reads the unit
	Seats []CompiledTableSeat `json:"seats"`
}

type CompiledTableSeat struct {
	Member string `json:"member"` // the member id the placed creature joins the run with
	Purse  string `json:"purse"`  // coins as written
}
```

`Compiled.GameTables []CompiledGameTable` (omit-when-empty tag). A `games:` entry no table uses is refused, as an unused declaration is elsewhere, only if the dialect already refuses unused bundles; otherwise it is allowed. Refusals by name: unknown game; duplicate table id; a seat naming no placed creature; a creature seated at two tables; `dice < 1`, `sides < 2`, `keepAtLeast` outside `1..dice`, `len(faceScores) != sides`, `wins` not `low`/`high`, `len(slots)` neither 0 nor `dice`; `pay` not `pot`; `stake`/`purse` not shaped like coins (use the existing `encounter.CoinsRefusal` shape check; the unit is the host's to read); a table with no seats.

## Shape 2: the record door (S3 produces, S4 consumes)

One new outcome kind and one detail, carried unread:

```go
// encounter/outcome.go
OutcomeTableStep OutcomeKind = "table_step"

// TableStepDetail is one step at a game table. The encounter records it and
// reads none of it: the step's meaning is the rulebook's.
type TableStepDetail struct {
	Table string          `json:"table"` // the table's id
	Step  string          `json:"step"`  // the step's kind, opaque here
	Data  json.RawMessage `json:"data"`  // the step's detail, opaque here
}
```

`RecordInput.Table *TableStepDetail`: required for `OutcomeTableStep`, invalid for every other kind. The beat is `table_step` (`BeatTableStep`), payload `{"beat":"table_step","member":<actor>,"table":...,"step":...,"data":...}`. Its audience is the audience `Record` already gives an outcome whose actor is the seat that acted. `Targets` is empty.

## Shape 3: the rules package (S2 produces, S4 consumes)

`rulebooks/dnd5e/tableplay`, package `tableplay`. It imports `play/tablegame`, `rulebooks/dnd5e/currency` and the standard library. No bus, no repository, no state between calls: every verb takes the sitting's data and returns the new data. Randomness arrives as a roller.

```go
// Roller is the one die source a verb rolls with.
type Roller interface {
	RollN(ctx context.Context, count, size int) ([]int, error)
}

// Settings is one authored table, read once when the run launches.
type Settings struct {
	ID    string         `json:"id"`
	Name  string         `json:"name"`
	Game  Game           `json:"game"`
	Stake currency.Money `json:"stake"`
	Seats []GuardSeat    `json:"seats"`
}

type Game struct {
	ID    string          `json:"id"`
	Name  string          `json:"name"`
	Rules tablegame.Rules `json:"rules"`
	Slots []string        `json:"slots,omitempty"`
}

type GuardSeat struct {
	Member string         `json:"member"`
	Purse  currency.Money `json:"purse"`
}

// SittingData is one table for one run: its settings and everything that changes.
type SittingData struct {
	Settings   Settings            `json:"settings"`
	Table      tablegame.TableData `json:"table"`
	Purses     map[string]int      `json:"purses,omitempty"`      // each guard seat's coins, in copper
	SittingOut []string            `json:"sitting_out,omitempty"` // player seats not dealt in, sorted
	Hands      int                 `json:"hands,omitempty"`       // hands settled or voided so far
}
```

Verbs. Each is `func Xxx(ctx context.Context, in *XxxInput) (*XxxOutput, error)`; every Output carries `Data SittingData` (the new state), `Steps []Step` (in causal order) and `Wallets []WalletChange` (what the host must add to or take from player wallets, in copper, in causal order). On error nothing is returned but the error.

| Verb | Input (beyond `Data`) | What it does |
|---|---|---|
| `NewSitting` | `Settings` | Validates the settings (`tablegame.New` on the rules; stake at least 1 copper; at least one guard seat; no duplicate member), seats every guard in order, fills `Purses`, button on the first guard. No steps. |
| `Sit` | `Member string` | A player takes the next seat. Refused when already seated (`ErrAlreadySeated`) or when the table has 8 seats (`ErrTableFull`). Step `sat`. |
| `Leave` | `Member string`, `Roller` | A player leaves; mid-hand their stake stays in the pot (the leaf's `Leave`). Refused for a guard seat or a member not seated. Step `left`, then whatever the leaf reports (turn passes, hand ready). Then guards play on (below). |
| `SitOut` | `Member string`, `Out bool` | A seated player asks not to be dealt in, or to be dealt in again. Takes effect at the next deal. Step `sat_out` / `sat_in`. |
| `Deal` | `Member string`, `Wallets map[string]int`, `Roller` | Any seated player opens the next hand. `Wallets` is every seated player's current coins in copper. Refused while a hand is open (`ErrHandOpen`). Dealt in: every guard whose purse covers the stake, and every seated player not sitting out whose wallet covers it. Refused when fewer than two seats are dealt in (`ErrNotEnoughSeats`) or when the dealer would not be dealt in (`ErrCannotCover`). Takes the stake: a `WalletChange{Member, Delta: -stake}` per player dealt in, purses reduced for guards. Step `dealt`, then `turn`. Then guards play on. |
| `Roll` | `Member string`, `Roller` | The active player rolls their unkept dice. Steps `rolled`. |
| `Keep` | `Member string`, `Picks []int`, `Roller` | The active player keeps dice from the roll. Steps `kept`, then `turn` or the settle. Then guards play on. |

**Guards play on.** After `Leave`, `Deal` and `Keep`, while the hand is open and the active seat is a guard, that guard rolls (with the roller) and keeps, until a player is active or the hand is ready. A ready hand settles at once (the leaf's `Settle`): each winner's payout is a `WalletChange{Member, Delta: +amount}` for a player or an addition to the purse for a guard; `Hands` goes up by one. A voided hand also counts. Guards never deal; a hand opens only on a player's `Deal`.

**How a guard keeps** (one rule in pass 1, an author setting later): from the faces showing, keep every face whose score is the best or second-best score any face of the die can have (for Lady's Favor: threes and ones); when there is none, keep the single best-scoring face showing; then, when fewer than `KeepAtLeast` are picked, add the next best until the count is met. "Best" is lowest when `Rules.Low`, else highest. Ties between equal faces go to the lower index.

```go
type WalletChange struct {
	Member string `json:"member"`
	Delta  int    `json:"delta"` // copper; negative takes
}

// Step is one thing that happened at the table, for the story.
type Step struct {
	Kind   StepKind `json:"kind"`
	Seat   string   `json:"seat,omitempty"`   // who it is about; the actor for the record
	Faces  []int    `json:"faces,omitempty"`  // rolled: the faces rolled; kept: the faces kept this time
	Kept   []int    `json:"kept,omitempty"`   // kept: every face the seat has kept so far
	Done   bool     `json:"done,omitempty"`   // kept: the seat's hand is complete
	Total  int      `json:"total,omitempty"`  // kept: the seat's total so far
	Amount int      `json:"amount,omitempty"` // dealt: the pot; paid: coins paid; voided: coins carried; all copper
	View   View     `json:"view"`             // the whole table after this step
}
```

`StepKind` (string, closed set for pass 1): `sat`, `left`, `sat_out`, `sat_in`, `dealt`, `turn`, `rolled`, `kept`, `folded`, `paid`, `settled`, `voided`, `button`.

```go
// View is the whole table as anyone seated sees it.
type View struct {
	ID     string     `json:"id"`
	Name   string     `json:"name"`
	Game   Game       `json:"game"`
	Stake  int        `json:"stake"`            // copper
	Seats  []SeatView `json:"seats"`            // table order
	Button string     `json:"button,omitempty"`
	Carry  int        `json:"carry,omitempty"`  // copper
	Hand   *HandView  `json:"hand,omitempty"`   // nil between hands
	Hands  int        `json:"hands,omitempty"`
}

type SeatView struct {
	Member     string `json:"member"`
	Guard      bool   `json:"guard,omitempty"`
	Purse      int    `json:"purse,omitempty"`       // a guard's coins at the table, copper; 0 for a player (a player's coins are their wallet)
	SittingOut bool   `json:"sitting_out,omitempty"`
}

type HandView struct {
	Pot    int            `json:"pot"`
	Active string         `json:"active,omitempty"` // empty when the hand is ready
	Seats  []HandSeatView `json:"seats"`            // seats still in, play order
}

type HandSeatView struct {
	Member string `json:"member"`
	Kept   []int  `json:"kept,omitempty"`
	Rolled []int  `json:"rolled,omitempty"`
	Done   bool   `json:"done,omitempty"`
	Total  int    `json:"total"`
}
```

`func ViewOf(data SittingData) (View, error)` builds the view outside a verb (for a read).

Errors are sentinels dispatched with `errors.Is`: `ErrNilInput`, `ErrBadSettings`, `ErrAlreadySeated`, `ErrNotSeated`, `ErrTableFull`, `ErrGuardSeat`, `ErrHandOpen`, `ErrNoHand`, `ErrNotEnoughSeats`, `ErrCannotCover`, `ErrNotYourTurn`, plus the leaf's own sentinels passed through wrapped (`ErrMustRoll`, `ErrMustKeep`, `ErrBadPick`, `ErrKeepTooFew`).

## Shape 4: the host verbs (S4 produces, S6 consumes)

In `rulebooks/dnd5e/session`:

- `SessionData.Tables []tableplay.SittingData` (`json:"tables,omitempty"`), filled at `Launch` from `Compiled.GameTables`: one `tableplay.NewSitting` per table, with `Stake` and `Purse` read by `currency.ParseCost`, `Wins` mapped to `Rules.Low`, and each seat's `Member` the compiled member id. A table whose coins do not parse refuses the launch by name.
- `Manager.TableMove(ctx, *TableMoveInput) (*TableMoveOutput, error)`:

```go
type TableMoveInput struct {
	Session string
	Member  string // THE HOST MUST BIND Member TO THE AUTHENTICATED CALLER
	Table   string
	Kind    TableMoveKind // "sit" | "leave" | "sit_out" | "sit_in" | "deal" | "roll" | "keep"
	Picks   []int         // keep only
}

type TableMoveOutput struct {
	Table    tableplay.View
	Saved    SaveReport
	Delivery DeliveryReport
}
```

  It opens the write scope as `Trade` does (`openForChangeBy`), finds the table by id (`ErrNoTable`), and for `sit` confirms the member can reach a guard seated at it through `scope.enc.Interact` (the first guard seat that answers without error; the last error otherwise). It calls the matching `tableplay` verb with the session's dice, applies each `WalletChange` to the member's sheet through the verb's one sheet store (`Wallet.Sub` / `Wallet.Add`; a `Sub` that fails is `ErrInsufficientFunds` and nothing is saved), stores the new `SittingData`, sets `scope.touched`, records one `OutcomeTableStep` per `Step` through `RecordTrain` (actor: the step's seat, or the moving member when the step has no seat; `Data`: the step as JSON), and commits.
- `Manager.Tables(ctx, *TablesInput{Session, Member}) (*TablesOutput{Tables []tableplay.View}, error)`: a read; every table of the run.
- A member who leaves the run, or a run that ends, is taken off every table first (the leaf's `Leave`), so no sitting names a member the run no longer has.
- Act body, family `FamilyAct`, decoded from the `table_step` beat:

```go
// TableStepAct is one step at a game table (table_step).
type TableStepAct struct {
	By    Party          // the seat that acted
	Table string         // the table's id
	Step  tableplay.Step // what happened, and the whole table after it
}
```

Deferred, named so nobody builds it by accident: a table check that pauses on a held offer (Guidance, Inspiration); a caught seat; anything of pass 2.

## Shape 5: the wire (S5 produces; S6 and S7 consume)

Session service, `dnd5e/api/session/v1alpha1/service.proto`, additive:

```proto
rpc TableMove(TableMoveRequest) returns (TableMoveResponse);
rpc ListTables(ListTablesRequest) returns (ListTablesResponse);

message TableMoveRequest {
  string session_id = 1;
  string table_id = 2;
  oneof move {
    TableSit sit = 10;
    TableLeave leave = 11;
    TableSitOut sit_out = 12;   // out = true to sit out, false to be dealt in again
    TableDeal deal = 13;
    TableRoll roll = 14;
    TableKeep keep = 15;        // picks: indexes into the faces showing
  }
}
message TableMoveResponse { GameTable table = 1; }
message ListTablesRequest { string session_id = 1; }
message ListTablesResponse { repeated GameTable tables = 1; }
```

The member is the authenticated caller's character in that session, as it is for `Speak`; the request carries no member field unless `SpeakRequest` does, in which case it mirrors `SpeakRequest`.

Shared messages (in the v1alpha2 act package so the act body can use them, or wherever `Roll` lives if a v1alpha1 file cannot import it; the drafter states which and why):

```proto
message GameTable {
  string id = 1;
  string name = 2;
  TableGame game = 3;
  int32 stake_copper = 4;
  repeated TableSeat seats = 5;      // table order
  string button_member_id = 6;
  int32 carry_copper = 7;
  TableHand hand = 8;                // unset between hands
  int32 hands_played = 9;
}
message TableGame {
  string id = 1; string name = 2;
  int32 dice = 3; int32 sides = 4; int32 keep_at_least = 5;
  repeated int32 face_scores = 6;    // face 1 first
  bool low_wins = 7;
  repeated string slots = 8;
}
message TableSeat { string member_id = 1; bool guard = 2; int32 purse_copper = 3; bool sitting_out = 4; }
message TableHand { int32 pot_copper = 1; string active_member_id = 2; repeated TableHandSeat seats = 3; }
message TableHandSeat { string member_id = 1; repeated int32 kept = 2; repeated int32 rolled = 3; bool done = 4; int32 total = 5; }

// Act body, the next free body number (44 at protos 629da34; the drafter confirms).
message TableStep {
  string table_id = 1;
  TableStepKind kind = 2;            // one value per tableplay.StepKind, plus UNSPECIFIED
  string seat_member_id = 3;
  repeated int32 faces = 4;
  repeated int32 kept = 5;
  bool done = 6;
  int32 total = 7;
  int32 amount_copper = 8;
  GameTable table = 9;               // the whole table after this step
}
```

Amounts are copper as `int32`, named `_copper`, because the client may not convert units: it shows what it is sent through the same coin display the wallet uses.

## Shape 6: the screen (S7)

A table panel that several players have open at once. It lists the tables of the run (`ListTables`), offers "Sit down" on a guard who is seated at one, and once seated shows: the seats around the table with the button, each seat's kept dice and (for the active seat) the dice showing, the pot, the stake, whose turn it is, and the moves the server will accept from this player now (Deal, Roll, pick dice and Keep, Sit out, Leave). Every change arrives as a `TableStep` act carrying the whole table; the panel renders the latest table and plays the step. The client computes nothing: no totals, no winners, no legality beyond greying a button the server would refuse.

## Order

Develop in parallel on pushed-commit pins; merge inside-out: S1 → S2 and S3 → S4 → S5 (protos may merge any time, it is the contract) → S6 → S7 → playtest.

---

# Amendments, 2026-12-03 (the lead's rulings on the six drafts)

These override the text above where they differ.

## State of the wave when this was written

- Story https://github.com/KirkDiggler/rpg-project/issues/1458; S1 issue https://github.com/KirkDiggler/rpg-project/issues/1459, builder `builder-s1` running, branch `feat/play-tablegame` pushed (head 9e489ab3 seen).
- Draft issue bodies: `/home/kirk/.claude/jobs/9b75f50e/tmp/s2-body.md` .. `s7-body.md` (S2 rules package, S3 authoring + record door, S4 session verbs, S5 wire, S6 api, S7 web panel). Not filed until finalized against this section.
- Branch names: S2 `feat/tableplay`, S3 `feat/encounter-game-tables`, S4 `feat/session-table-move`, S5 `feat/table-wire`, S6 `feat/table-games-api`, S7 `feat/table-panel`.
- rpg-toolkit main is now 60b3cc32 (session already pins encounter v0.294.0 and lists `BeatGiven` record-only). Slices build on origin/main, not on the tg-read snapshot.
- Calls taken are listed for the operator at https://github.com/KirkDiggler/rpg-project/issues/1458#issuecomment-7361289810. Rulings R1 to R11 are on https://github.com/KirkDiggler/rpg-project/issues/851.

## All slices

Every "(lead to confirm)" recommendation in the six drafts is confirmed unless changed below.

## Shape 2 (record door)

- The beat names its actor `"actor"`, as every outcome beat does: `{"beat":"table_step","actor":...,"table":...,"step":...,"data":...}`.
- Outcomes are recorded with `RecordTrain`. The audience is whatever `RecordTrain` gives an outcome today (every current member of the run, narrowing when rpg-project#940 lands).
- `TableStepDetail.Data` must be non-empty valid JSON; a table step that names targets is refused. The test that pins "an outcome carries no prose" gains the field with one sentence: the detail is structured data the rulebook wrote and the encounter does not read, as `ItemGrant.Item` is.
- Read-back: `games` and `gameTables` are listed as not yet said. No studio work in S3; the studio round-trip for the two new keys is its own later web slice.
- Coin refusals at `stake` and `purse` use `CoinsRefusal` only as the test of shape; the refusal sentence names the key at hand (`write an amount of coins, as "2 sp"`), never the `coins:` key.
- Extra refusals confirmed: empty table id, missing game name, missing table name, one creature seated twice at one table.
- `npc:` takes a `monsterDeclarations[].id`; the compile turns it into the member id.

## Shape 3 (tableplay)

- `tableplay` also imports `core` (the leaf's seat type). Pinning S1 moves `core` to v0.12.2 for the whole `rulebooks/dnd5e` module; Done-means runs the full module tests.
- Steps: `SeatDone` and `HandReady` emit no step. A keep that ends the hand emits `kept`, `paid` per winner in play order, `settled`, `button`. Leave follows the leaf's order (`folded`, `turn` or nothing, `left`, `button`). A step's view is the table after the leaf call that produced it.
- Guard keep rule: "second-best" is the second distinct score value; picks sorted by index; the top-up stops at the faces showing.
- Deal: a missing or negative wallet entry for a player who would be dealt in is `ErrCannotCover`; the dealer sitting out or short is `ErrCannotCover`, checked before `ErrNotEnoughSeats`. A nil roller or empty member is `ErrNilInput`. `SitOut` to the state already held: no change, no step, no error. `NewSitting` also refuses an empty guard member, a negative purse, more than 8 guards. Leaf errors outside the pass-through list pass through wrapped. `tablegame.Rules` keeps its untagged JSON keys.

## Shape 4 (session)

- Sit's reach check is the session's own `refuseSpeakOutOfReach(scope.enc, member, guard, "")`, not `enc.Interact` (which refuses a monster target).
- `tableplay.SittingData` is added to the boundary test's persistence shapes; `tableplay.View` and `tableplay.Step` to its contract types.
- Inner sentinels do not reach the host: the session translates them (nine new session sentinels, reusing `ErrNotYourTurn`, `ErrInsufficientFunds`, `ErrInvalidSession`), and the sentinel review test gains them.
- Launch refusals: coins that do not parse are `ErrUnknownContent`; `pay` other than pot, `wins` other than low/high, or a seat naming no placed creature are `ErrInvalidWorld`.
- Leaving: one helper `leaveTables` at Exit, End and `departClosedRun`; in a run another verb closed, coins move and players come off the table with no beats recorded.
- The session's dice reach `tableplay.Roller` through an adapter that satisfies `RollN`.

## Shape 5 (wire) — replaces the proto text above where it differs

- Requests mirror `SpeakRequest`: `session = 1; member = 2; table_id = 3;` then the `move` oneof (10..15). `ListTablesRequest { string session = 1; string member = 2; }`.
- `TableMoveResponse { GameTable table = 1; <the save report and delivery report fields, named, typed and numbered exactly as WaitResponse carries them, after field 1> }`. Every mutating verb returns them.
- The five table messages live in a new `dnd5e/api/session/v1alpha2/table.proto`; `TableStepKind` and the act body in `act.proto`.
- The act body mirrors the toolkit type, name and fields: `message TableStepAct { Party by = 1; string table_id = 2; TableStepKind kind = 3; string seat_member_id = 4; repeated int32 faces = 5; repeated int32 kept = 6; bool done = 7; int32 total = 8; int32 amount_copper = 9; GameTable table = 10; }`, with `Party` the act file's existing party message, and the oneof line `TableStepAct table_step = 44;`.
- Move messages: `TableSit`, `TableLeave`, `TableDeal`, `TableRoll` empty; `TableSitOut { bool out = 1; }`; `TableKeep { repeated int32 picks = 1; }` counted from 0 into `rolled`. An unset move is INVALID_ARGUMENT.
- The run record goes where the build-slice rule puts it. No doc update.
- **S5 merges as soon as its gates pass and it has been reviewed**, because the generated bindings exist only after a merge to main. S6 and S7 pin the tag it mints (read the tag, do not assume the next number); neither starts before it exists.

## S6 (api)

- One shared converter in a new package `internal/handlers/dnd5e/session/tableconv`; `By` goes to the wire's `by`.
- gRPC codes: `ErrNoTable` NotFound; nil input, bad settings, bad pick, keep too few InvalidArgument; the rest FailedPrecondition.
- The fold goes into `content/reference-keep.yaml` (the served keep; the-mad-king has no mess hall): four guard placements on the gambler markers in a new faction neutral to the party, seated at one table. The stake `"2 sp"` and each purse `"3 gp"` are the operator's numbers to change; the placements are flagged to the operator as content added on his behalf.
- The walk site lives in the walk env's content dir and as a committed copy under `internal/integration/session/testdata/`, never in `content/` (the atlas fixture test reads every file there).
- Ports `local/table-games-s6` on 3052/8132.

## S7 (web)

- Starts after S5's tag exists and pins it (`github:KirkDiggler/rpg-api-protos#v0.1.<N>`); no tarball route.
- Wire names as amended above: act body case `tableStep`, message `TableStepAct` with `by`.
- Pacing: step through table acts at 700 ms; catch-up applies at once. "Sit down" is a new verb on the click-to-act path. The panel shows the one table the player is seated at; Leave closes it. Seats show coins for guards and for the local player only (other players' wallets are not on the wire). A small `DieFace` component draws d6 pips. Hook names `useTableMove`, `useTables`.

## Still to do after the wave is filed

- Design doc and walkthrough in `rpg-project` `ideas/table-games/` (worktree `rpg-project/.worktrees/table-games-design`, branch `design/table-games`, empty so far) and the story's overview page.
- The playtest slice issue (the operator's checklist) and the story body's slice list.
- An independent review round and a merge steward per slice (Opus), merging inside-out: S1, then S2 and S3, then S4, S5 any time, then S6, then S7.
- Pass 2 (the moves) and pass 3 (raises, studio panel): not drafted.
