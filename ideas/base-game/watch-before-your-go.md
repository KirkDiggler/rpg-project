# Watching before your go

**Ruled: ruling 33 (design R33).** The pause is for every seat, guards included. Built as S18a–S18f in `plan.md`: the nudge and guards under the cup first, then watching the next hand.

## Recommendation and the one question

**Recommended: (f), guards wait under the cup as players do.** It is the only option that lets him watch mid-hand ("I see a lot of 3s, so I start watching"). A guard decides to palm only after his cup's wait, so a watch clicked during the wait catches it. It also gives a pause at the start of the hand, because the first guard's first roll waits too. Add (a) beside it so Watch is offered between hands.

**His question:**

| Before | After |
|---|---|
| A guard rolls, palms and shows at once, inside your move; you never see his cup | A guard's roll sits under his cup for the beat, like yours; you can watch while it sits, and a palm he makes after that is caught by your watch |

This reverses the lead's earlier ruling (A), that a guard shows at once (rpg-project#1625).

## The two new options

| | (e) A pause when a hand starts | (f) Guards wait under the cup |
|---|---|---|
| **What he sees** | After stakes, a few seconds (the author's number) when nobody plays, and Watch is offered to everyone. Then the hand plays as today. | Each guard's roll sits under a cup for the beat, then shows. Watch is offered all the while. A hand takes longer: about seats × rolls × beat, roughly 2 guards × 3 rolls × 3 s ≈ 18 s more. |
| **Mid-hand watching** | No: after the pause the guards play inline again. | Yes, at every guard roll. |
| **What exists** | The cup's wait: `Cup.RolledAt` plus the beat, judged on the server's time; `OfferedMove.NotBefore` (`tableplay/view.go`); the web sends Show by itself when the wait ends (`useCupShow`). | The game already holds a go across moves (it holds a player's). Only `tableplay` assumes a guard's go is whole: `playOn` loops roll, cup, `rolled`, palm, show, keep in one verb (`tableplay/guard.go:113-205`), pinned by `cup_test.go:213` `TestAGuardRollsAndShowsAtOnce`. |
| **What changes** | `tableplay`: a stored "hand starts at" time; no go before it. A **nudge** move that plays on once the time has passed. Session and wire: a new move kind. Web: send the nudge when the wait ends, as Show is sent. | `tableplay`: a guard's go held across moves (which guard, which roll), the nudge move, and a guard's `rolled` moment asked after his wait, not at the roll. Session, wire, web: the same nudge as (e). The one-door moments keep their order (`dealt`, then each roll and `rolled`), only later in time. |
| **The nudge** | Any seated client may send it. The first one plays on; a second finds nothing due and is answered with no change (not a refusal). With no client open the hand sits until someone acts, as a cup does today. | The same. |
| **What could go wrong** | Every hand gains a pause. A pause the author sets to 0 is today's play. | Pinned tests move on purpose: `TestAGuardRollsAndShowsAtOnce`, and the draw-order pins (the golden hand, `TestTheOrderOfDrawsIsFixed`, "the pick is the sixth draw"). The draws keep their order but move into later moves. Hands get slower. |
| **A fight (ruling 32)** | The call-off clears the stored start time with the hand. | The call-off clears the guard's go in progress and his cup, unseen, as it already clears a player's cup. |
| **A failed move changes nothing** | Holds: the nudge is a move like any other. | Holds, the same. |
| **Doors** | Open. | Open, and it makes spectating richer (a guard's cup on screen). |

**Do (e) and (f) need each other?** No. (f) alone gives a pause at every guard's roll, the first included. (e) adds only a pause before a hand in which the player goes first, where it is not needed.

**"Always available":** between hands Watch is not offered today; offers then are `deal`, `sit_out`/`sit_in` and `leave`. That is option (a) below, and it is small.

**What to build first:**
1. The nudge move (toolkit, wire, web).
2. Then (f) in `tableplay`, with its pinned tests re-recorded on purpose.
3. Then (a).

## The earlier options (in short)

| Option | Cost | Note |
|---|---|---|
| (a) Watch the next hand, chosen between hands, rolled at the deal | Small | Keep it beside (f) so Watch is always offered |
| (b) The deal waits for every player | Medium | A stall without a deadline |
| (c) Guards step in time by a server scheduler | Large | (f) gets the same with a client nudge instead |
| (d) A watch looks back over the hand | Small | It changes what a catch means |

— mini-game agent (opus), on behalf of KirkDiggler
