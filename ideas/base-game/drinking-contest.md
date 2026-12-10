# The drinking contest on the base game

A working document (story rpg-project#1605). It is not a rule. It is the second game on the base game, a saving-throw game, planned for the toolkit only (table and session). Placeholders of ours are marked *(placeholder)*.

## 1. The game in the base game's words

```yaml
# shape, spelling not ruled (design R25)
drinking-contest:
  pieces: none                          # nothing is rolled as a piece; the save is the rulebook's roll (R7)
  scores:
    pot:    { shared }
    dc:     { shared, start: 10 }       # (placeholder) the DC of the next drink
    drinks: { perPlayer }
  steps:
    - open:   { cost: stake, into: pot }
    - repeat:
        until: [players left 1]
        steps:
          - round: { moves: [drink], raise: { dc: 1 } }   # (placeholder +1) see "missing"
    - settle: { from: pot }
  moves:
    drink: { onYourTurn, asks: constitution-save against dc, onFail: out, sets: drinks +1 }
  winner: last player still in
```

| Part | Carried today? |
|---|---|
| Stake, pot, last-one-standing wins (one left wins all) | Yes: `play/game` `open`, `settle`; "one player left wins the whole pot" (`play/game` settle) |
| Turns in order, a round where each player drinks once, repeated until one is left | Yes: `round` ends a go after one on-turn move; `repeat` takes `until: players left 1` (`play/game/check.go` allows only players-left or a shared reaches) |
| No pieces | **Missing.** `handplay.Rules.Check` refuses an empty `Kept` (`tableplay/internal/handplay/rules.go:88`). The hand engine assumes dice. |
| A saving throw as the move's ask | **Missing at the seam.** `tableplay`'s `Checker` has `RollSkill`, `Worsen` and `Passive` only. `rulebooks/dnd5e` makes a save with `saves.MakeSavingThrow(ctx, *SavingThrowInput{SaverID, Ability, DC, Roller, EventBus, …})` (`saves/saves.go:127`), and `resolution.NewSave` wraps it as a machine (`resolution/save.go:85`). There is no direct `RollSave` beside `resolution.RollSkill`. |
| The DC: who sets it | The author: a shared score `dc`. **Missing:** the game cannot compare an ask's result with a score. `Answer` only sets a score (`play/game` `Move.Sets`). |
| A failed save puts the drinker out | **Missing:** no "fold when the result is below this score" rule on a move. The composition would have to do it, against design R24 (the game applies its own rule). |
| The DC rises each round | **Missing:** no step raises a score each pass. Arithmetic is not a step word (R20). |
| "Drunk" after a failed save | **Not what the lead thought.** `tableplay` makes nobody drunk. At the walk site a gambler is "drunk" by his own machine's state, reached on the topic `had-a-drink` that a conversation line gives (walk site, `conversations.the-rounds`). The site also declares a status `drunk` (`disadvantage: attacks`, ends on rest). Statuses are given by lines and by machine states through the session (`session/statuses.go` `giveStatusGroup`, `giveDueStatuses`). **Missing:** a table cannot give a status; there is no seam for it. |

## 2. The rules this leans on

| Rule | Where | Standing | Assumed when written | Strained by the contest? |
|---|---|---|---|---|
| A round ends a go after one on-turn move | `play/game` (run) | proposed (doc PROPOSED) | a betting round | No |
| A repeat's `until` is players-left or a shared reaches | `play/game/check.go` | proposed | no arithmetic in steps | **Yes:** a rising DC wants a step to add to a score |
| One player left wins all; nobody left ends the hand with the pot left in it | `play/game` settle, run | proposed | a dice hand | **Yes:** everyone failing in one round leaves the pot carried (question 2) |
| The hand engine is a dice table (`Kept` required) | `handplay/rules.go:88` | how the code behaves | Lady's Favor was the only game | **Yes:** the contest has no pieces |
| A cost that names only pools is paid out of a fight; an action is not | `combat/gate.go:168`; design R29, R30 | settled | coin and uses at a table | No: a drink costs coin or nothing |
| A status lasts until its own end (rest), outside any game | site `statuses:`; `session/statuses.go` | settled (statuses story) | statuses come from spells, lines, machines | **Yes:** a status given by a game outlasts it (question 1) |
| An NPC at a table answers through the one door; the table's answers are keep, turn and watch | one-door design, "The table as a sender" | settled | a dice game | **Yes:** an NPC choosing to stop drinking needs an answer word (question 3) |
| A seat that cannot act (down, in a fight) is let go by being asked; a fight calls the hand off | design R31, R32 | settled | any table | No |

## 3. What could happen (tools, not outcomes)

| Move | Tool it needs |
|---|---|
| Watch the others | Today's watch: a Perception score, compared at a cheat (as Lady's Favor) |
| Water your own drink (a cheat: your next save at advantage, or the DC is lowered for you) | A cheat move with an ask and no piece verb (the engine allows a move with an ask), caught by the same compare. **New:** a move that changes a per-player score unseen. |
| Pour it into a plant (skip a save) | **New:** a move that ends your go without the save, caught or not |
| Spike someone else's drink | **New:** a move with a target seat |
| Buy the next round for the table | **New:** a payment for another seat at the Door |
| Bow out before you fail | `leave` or a fold exists for a player. **New** for an NPC: an answer word (question 3) |

## 4. Toolkit-only slices (in order)

1. **`resolution.RollSave`** beside `RollSkill`: a character or monster makes a save against a DC for a pass or fail and a total. Module `resolution`. Tests: a sheet's Constitution save, at a DC, pass and fail.
2. **`play/game`: an ask's outcome and a raise per pass.** A move may fold its player when the answer is below a named score, and a `round` or `repeat` may add to a shared score each pass. Module `play/game`. Tests: a failed ask folds; the DC rises each pass; one left wins.
3. **`handplay`: a game with no pieces** (`Pieces` and `Kept` optional when no move has piece verbs). Module `rulebooks/dnd5e`. Tests: the contest plays through `handplay` alone.
4. **`tableplay`: the contest's composition.** `Game` takes authored rules beside today's dice inputs (the non-dialect half of S14). The `Checker` gains `RollSave`. A drink's ask is routed to it with the `dc` score. Tests: a contest of a player and two guards through `tableplay`, with guards answering `drink`.
5. **A status from a game** (only if question 1 says yes): a seam the session implements through `giveStatusGroup`. Modules `rulebooks/dnd5e`, `session`.
6. **`session`: the contest through `Manager.TableMove`**, with a sitting placed in the test run (as `session/table_limit_test.go` does). Tests: stake, drinks, a fold on a failed save, last one wins, a fight calls it off (R32).

The carry-out batch then needs: the authored words (S14, spelling R25), a `drink` move on the wire, rpg-api's mapping, and the web's drink control with the save's result shown.

## Ruled, and the slices

**Ruling 34** (rpg-project#851): a game can give a status that lasts outside the game. The lead's calls, for the operator to overturn: when everyone still in fails the same round, the pot carries; an NPC quitting before he fails is left out for now.

| Slice | Issue | Module | Needs | Tag used by |
|---|---|---|---|---|
| S19a `resolution.RollSave` | rpg-project#1642 | `resolution` | — | S19e |
| S19b an ask puts its player out; a repeat raises a score | rpg-project#1643 | `play/game` | — | S19c |
| S19b2 seat between hands; a game before its first hand (S18f's newcomer gap; not needed by the contest) | rpg-project#1644 | `play/game` | — | the S18f follow-up |
| S19c the hand engine without pieces | rpg-project#1645 | `rulebooks/dnd5e` | S19b | S19d (same module) |
| S19d the table plays an authored game; a drink is a save; a failed save asks for a status | rpg-project#1646 | `rulebooks/dnd5e` | S19c | S19e |
| S19e the session rolls a table's save and gives its status as a line does | rpg-project#1647 | `session` | S19a, S19d | S19f |
| S19f the contest through the real session | rpg-project#1648 | `session` | S19e | the carry-out batch |

S19a, S19b and S19b2 can run in parallel. Then S19c, S19d, S19e and S19f run in that order.

— mini-game agent (opus), on behalf of KirkDiggler
