# Requests: the game asks the rulebook through one shape

A working document for ruling 35 on rpg-project#851 (shape only, not a go). It is not a rule. Read at rpg-toolkit `main` c41d6659.

## 1. Everything the table asks its host, both ways

| What is asked | Today | With requests (shape, spelling not ruled) |
|---|---|---|
| A drink (contest) | `ask: "save:constitution"`, routed by a prefix (`tableplay/play.go:25,160`) to `Checker.RollSave`; `sets: save`; `out_below: dc` | `ask: { make: saving_throw, ability: constitution }`, `sets: save`, `out_below: dc` |
| Drunk on failing | a side list at the table, `fail_status: { drink: drunk }` (`handplay/rules.go:58`) | `when_out: { apply: status, name: drunk }` on the move |
| Watch (dice) | `ask: "perception"` to `Checker.RollSkill` (`tableplay/definition.go:46,110`) | `ask: { make: skill_check, skill: perception }` |
| A palm's roll (dice) | the cheat's skill, through `Checker.RollSkill` | `ask: { make: skill_check, skill: sleight-of-hand }` |
| The catch: another seat's passive score | `Checker.Passive`, asked by the table's own rule (`watch.go` `compare`), not by a move | `{ read: passive_perception }`, asked by the table, not the game |
| A watch re-made at disadvantage | `Checker.Worsen`, on the standing roll's working | `{ remake: at_disadvantage, of: <the standing roll> }`, asked by the table |
| The stake | `Door.CanPay`, then `Door.Pay` with `{coin: stake}` (`tableplay/door.go`) | `{ pay: coin, amount: stake }`, asked "would you?" first, then "do it" |
| A guard's coin in a view | `Door.Holds` at the start of a verb | `{ read: coin }` |
| A cheat's use | `Door.Pay` with the game's own budget | `{ pay: <name>-uses, from: the game }` |

**The lead's hunch holds:** the three seats built by hand (`Door`, `Checker`, `Statuses`) are kinds the host already listens for, and the stake is a request too. **But not every request is a move's.** The catch's passive score, the re-made watch, `Holds` and `CanPay` are asked by the table's own rules. So requests come from two places: a move in the game's definition, and the composition's own rules.

## 2. What the rulebook already has (no second vocabulary needed)

- **A paid ability:** `actions.Definition{Ref, Name, Cost *combat.SpendProfile, Attack, Cast, Effect, Sequence}` (`combat/actions/definition.go`). A move's cost is already a `SpendProfile` at the door.
- **An effect:** `actions.EffectProfile{To, Healing, Condition *ConditionApplication, Status *StatusGiving}` (`combat/actions/effect.go`). `StatusGiving{ID, Defined, Rounds, Again}` gives an author's status by its id: the shape `when_out` wants.
- **A save:** `actions.SaveFact{Abilities, DC, …}` (`information.go:84`) and `saves.MakeSavingThrow` (`saves/saves.go:127`). The answerers are `resolution.RollSave` and `RollSkill` (totals, no DC) and `resolution.Pay`/`CanPay`.
- **A bare status (only a name) is refused today.** The site compiler says "a status needs changes, when_given, or both" (`encounter/dungeonspec/statuses.go:125`), and a status with no changes may not have an end (`:130`). That rule assumed a status must do something to the sheet. A name-only mark that rows and machines read (`status:drunk` in a machine's guard, `encounter/machinewords.go:59`) breaks it. This is what the operator "wanted earlier".

So the envelope carries the rulebook's own shapes: a kind word plus the rulebook's typed body (a save's ability, a skill id, a `SpendProfile`, a `StatusGiving` by id). The game holds the body as raw JSON it never reads.

## 3. The listening side

- **The base game stays a leaf.** `play/game` holds a request as `{Kind string; Body json.RawMessage}` (standard library only) and hands it back in a wait or a milestone, as it hands back an ask key today.
- **The composition (`tableplay`) holds a registry** filled by the host (the session): kind to answerer. Each kind declares whether it only reads (a roll, a passive score, coin held) or changes the world (pay, give a status).
- **A game naming a kind nobody listens for is refused by name** when it is built (`NewSitting`), as `rulesOf` refuses a bad ask today.
- **Not the event bus.** `events.TypedTopicDef.On(bus)` (`events/topic_def.go:23`) is for notices on a resolution's bus, which dies with the call (`resolution` R1). A request needs one answer, now, from one owner. It stays a plain synchronous call, the shape `Checker` and `Door` already have.

## 4. What must not be lost

- **Reads and changes stay apart.** A change (pay, give) is provisional until the whole move commits. The session applies it only on a nil error (`Door`'s contract; pending sheets). A refused give refuses the move, and the roll that led to it is not kept, so no re-roll follows (rpg-toolkit issues 2885 and 2897). The registry's read/change flag carries this; a change kind must also answer "would you?" (today's `CanPay`).
- **Who is told:** a roll's working goes to the roller alone, and the record's audience is unchanged. The request carries no audience; the answerer and the table keep deciding it, as today.
- **Offer and acceptance agree:** a move whose request kind nobody answers is neither offered nor accepted.

## 5. Where an effect can hang

At any moment the game already announces (`play/game/milestone.go`):
- `move_made`, `ask_answered`, `ask_failed` (put out);
- `player_folded`, `go_ended`;
- `step_started`, `step_ended` (a round's start and end);
- `hand_started`, `hand_ended`;
- `payment_landed`, `paid` (a winner's share), `settled`, `score_changed`.

What an author **could** then write:
- a status on the winner at settle;
- a drink's cost at every round's start;
- a note to everyone when a seat is put out.

These are could, not should.

## 6. Cost, toolkit-only slices in order

1. **`play/game`:** `Move.Ask` becomes a request `{Kind, Body}`, and a move gains `On []{Milestone, Request}` for effects. Authored games exist only in tests, and Lady's Favor's asks are built at load by `rulesOf`, never saved, so no saved byte or hash moves.
2. **`handplay`:** `FailStatus` goes, replaced by the move's `ask_failed` effect.
3. **`tableplay`:** the registry. `Checker`, `Door` and `Statuses` become the session's answerers behind kinds, and the table's own rules (the catch, worsen, holds, can-pay) ask through it too.
4. **`session`:** register the kinds over today's `tableChecker`, `tableDoor` and `tableStatuses`.
5. **A bare status:** the site compiler accepts a status with a name and an end and nothing else, and the effect machine lands it as a mark (only if question 1 says so).

**Cheap now:** nothing authored is saved outside tests, and no wire carries asks. **Expensive after** the authored-game slice (rpg-project#1622: sites, compiled hashes, read-back) and the carry-out batch (the wire carries moves): every site and stored run would move.

## Questions for the operator

1. **How long does a bare status (a name, nothing attached) last?**
   - (a) Until its written end, such as rest. Bob fails, is marked `drunk`, his machine reads it and plays wild for the rest of the evening, and it ends when he rests. Cost: slice 5 relaxes the site rule (`statuses.go:125-133`) so a name-only status may carry an end.
   - (b) For the game only, then gone. Bob is `drunk` until the contest ends. Cost: the table removes what it gave, a second request kind, `remove: status`.
2. **Are the table's own rules (the catch) written as requests in the game too?**
   - (a) No: watching, the passive score and worsen stay the table's built-in rule. No cost.
   - (b) Yes: an author could write a game where a catch uses Insight against Sleight of Hand. Cost: the opposed roll is a missing tool (design R16) and would be built first.

— mini-game agent (opus), on behalf of KirkDiggler
