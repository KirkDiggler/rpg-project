# Watching before your go

A working document for the operator's ruling (story rpg-project#1605). It is not a rule. It answers his finding from play on 2026-12-08: he can only watch on his own turn, and he wants to watch before it.

## What the code does (rpg-toolkit `main`, rpg-dnd5e-web `dev`)

- **The table's rule allows a watch at any time, once a hand.** `watch` is `OncePerHand` and not `OnTurn` (`tableplay/definition.go:97`). The web offers Watch whenever a hand is open, the viewer is in it, and he is not yet watching (`tableState.ts:113`). Neither ties it to the turn.
- **Guards play inline, inside a player's verb.** Every verb that can pass the turn ends in `finish`, which plays the guards on while a guard is the seat to act (`tableplay/guard.go:94-96,103`). Its callers are `Deal` (`moves.go:165`), `Keep` (`moves.go:315`), `Leave` (`sitting.go:434`) and `FoldSeat` (`tools.go:106`). Play order is the dealt seats from the button (`moves.go:457`).
- **A watch counts only for a cheat made after it.** At a cheat, `compare` scores each other seat by its watch if it is watching then, and otherwise by its passive Perception (`tableplay/watch.go:273-294`).
- **A correction to the lead's reading: a guard has no earlier chance either.** A guard answers `watch` at `dealt`, told at the start of his own go (`guard.go:103-106`). `dealing`, told before stakes, only asks whether he can act; it does not pick (`moves.go:120`, `asks` false; one-door design "The table's moments"). So a guard, like a player, first watches at his own go.

## 1. When the player first gets control (three seats: guard-1, guard-2, then ana, in table order)

| Button | Order | When ana first gets an answer | Already played and possibly cheated |
|---|---|---|---|
| guard-1 | g1, g2, ana | at her `Deal`'s answer | g1 and g2, both inside the `Deal` |
| guard-2 | g2, ana, g1 | at her `Deal`'s answer | g2; g1 plays inside her last `Keep` |
| ana | ana, g1, g2 | at her `Deal`'s answer, her go first | nobody; g1 and g2 play inside her last `Keep` |

**Only with the button on ana** can she watch before both guards cheat. With guard-2's button she can watch before g1 only. And because the guards after her play inside her own last keep, the hand is often settled the moment her go ends. So Watch is on her screen only while her own go runs: what the operator saw.

## 2. What the pieces could carry

- **The game's steps:** a `round` step before `turns`, in which every player may make one move, would be a pause each hand that every player must end (the stall below).
- **The game's offers:** a move offered between hands that takes effect at the next deal. Nothing waits.
- **The `dealing` moment:** it is told to NPC seats before stakes. If it could pick, a guard's machine could answer `watch` there too, and so could a player's standing choice.
- **`play/interrupt`:** it asks a creature and waits for an answer. That is the right tool for (b), and it brings the stall with it.
- **The deal's input:** only the dealer is heard. Other seats' choices have to be stored before the deal.

## 3. Ways to give a player the chance

| Way | One hand walked through it | Cost | Plays the same otherwise? Doors |
|---|---|---|---|
| **(a) Watch the next hand, chosen between hands.** `watch` is offered between hands, means "watch the next hand", and is rolled at the deal before anyone's go. `dealing` may pick `watch` for a guard too, so both have the same chance. | Between hands ana presses Watch. At the deal her Perception is rolled first, so g1's palm inside the same `Deal` is compared with her watch. | Small. `tableplay`: one stored list of who watches next (cleared at the deal) and a roll at the deal. The `dealing` moment becomes a picking one (a one-door word change). Session and web: no new move kind (`watch` reused); the web keeps rendering offers. | Yes. The dice draw order changes at a deal only when someone chose to watch. Doors stay open. |
| **(b) The deal waits for every player to say watch or pass** before the first go. | After stakes, the hand waits; ana and bob each answer; then g1 goes. | Medium to large: a new wait in the game, a player who never answers stalls everyone (a deadline is the missing wall-clock tool), and every hand gains a click per player. | Pace changes visibly. |
| **(c) Guards no longer play inline:** each guard's go is its own step in time. | g1 rolls, the cup sits for the beat, ana may watch, then g1 shows. | Large: a server-side scheduler (the wall-clock tool), and guards waiting out the beat (the open "guards wait like players" option). | Pace and screen change. It opens spectator drama, and it is the long-term shape. |
| **(d) A watch looks back over the hand.** A watch made later is compared with cheats already made this hand. | Ana watches on her go and may catch g1's earlier palm. | Small, but it changes the rule: noticing a cheat after it happened is not watching for it. | It changes what a catch means. |

## 4. The same gap elsewhere

The cheat has no gap: a palm turns a die under your own cup, which is filled only on your own go. `sit_out` and `leave` are allowed any time, but timing does not matter for them. Watch is the only any-time move whose timing matters.

## 5. Recommendation and the question

**Recommendation: (a).** It is small, it waits on nobody, it gives a guard the same chance through `dealing`, and it keeps (c) open for later.

**The question for the operator:**

| Before | After |
|---|---|
| Watch shows only on your own go; anyone ahead of you may already have cheated | Between hands, "Watch the next hand" is shown; your watch is rolled at the deal, before anyone plays |

Also his: once, or standing? (a) as "watch the next hand" each hand, or "watch every hand until I stop" as a standing choice like sitting out.

— mini-game agent (opus), on behalf of KirkDiggler
