# A player's seat when his character is in a fight

**Replaced by ruling 32 (design R32).** When a fight breaks out at a table, the hand is called off for everyone and every stake goes back. The four-part question below (fold only the fighter, when, how he comes back, his stake) is superseded. The slice is S17 in `plan.md`. The facts stand as the scout found them.

A working document for the operator's ruling (story rpg-project#1605, seat
rpg-project#1617; design Open 5). It is not a rule. It sets out what the code
does today, then each question that is his, as before and after pairs he can
answer by pointing, with what each answer costs.

The operator's question: should a player be made to leave the table's play
when his character is in a fight, and can he come back to playing after?

## What the code does today

Read at rpg-toolkit `main` fac4f7e3 and the session's Door branch
`feat/base-game-s8a-session-door` (rpg-toolkit PR 2880).

- **How an NPC is let go.** The table tells a guard's seat `dealing` before
  his stake is taken, and `dealt` and `table-turn` during his go
  (`tableplay/moves.go:120`, `guard.go:143,161`, `tell.go:121`). The session's
  teller lands that moment on him through the one door (`session/table_teller.go`,
  `encounter.Land`). `Land` refuses a creature who is down or off the world's
  clock with `ErrCannotStep` (`encounter/land.go:200-212`), and the teller
  turns that into `Told{CannotAct: true}`. At a deal he is not dealt in
  (`StepNotDealt`, `moves.go:139,161`); during his go he folds (`foldGuard`,
  `guard.go:214`, the same path as `FoldSeat`). He keeps his seat and coin, and
  is simply asked again at the next deal. This is the design (ruling 31).
- **Why a player is never stopped.** The table never tells a player seat
  anything through the teller; a player is told by steps. So the "cannot act"
  answer exists only on the NPC's road. Observed in the review of PR 2880:
  after alice struck a guard and the fight began, every one of her table moves
  was accepted (roll, cheat, show, keep, watch, sit out, sit in, leave), and
  she dealt and paid the next hand's stake.
- **What the encounter can answer.** `Encounter.ClockOf` is exported and says
  `turn` for a member in a fight (`encounter/clocks.go:89`). Whether he is down
  is read inside `Land` through the unexported `downNow`
  (`encounter/standing.go:24`). There is no exported read that answers "can
  this member act now" by `Land`'s own rule.
- **Whether the session is told when a fight forms.** Yes, within the verb that
  forms it: the encounter's `bubble-formed` beat becomes the session's
  `ClockFightFormed` record entry (`session/act_family.go:1383`), in that verb's
  own write. Nothing outside that verb is told.
- **Sitting out today** is a player's own choice, stored in `SittingOut`
  (`tableplay/sitting.go`, `SitOut`): he is not dealt in from the next deal,
  and a seat already in an open hand stays in it. His offers are `sit_in` and
  `leave` (`tableplay/view.go:204-216`).
- **A fold** leaves the stake in the pot and the seat seated, and clears a cup
  on that seat without showing it (`tableplay/tools.go`, `FoldSeat`). An NPC's
  fold is the same path.

## What changing it would take

- **The encounter gains one read**, `CanAct(*CanActInput{Member}) (*CanActOutput{Able bool; Why string}, error)`.
  It answers by `Land`'s own predicate (down, or off the world's clock). Small,
  and no rule changes: the one-door rule "a creature down or in a fight is not
  stepped" is read, not altered.
- **The table asks it of a player seat** at the same moments it asks an NPC:
  at a deal, and at the start of his go. It also asks before any move he
  sends. This is a seam on `tableplay` the session implements over that read,
  beside `Door`, `Checker` and `Teller`. The one-door rule "a seat whose
  creature cannot act is not dealt in … one who cannot act mid-hand folds"
  already speaks of every seat; this makes it true of a player.
- **Offers:** a player who cannot act is offered only `leave`. Leaving the
  table stays open to him.

## The operator's questions

### 1. Is a player in a fight let go of the table's play, as an NPC is?

| Before | After |
|---|---|
| alice fights a guard and keeps playing her hand, paying stakes, between swings | alice's hand folds; she is not dealt in while the fight lasts; she keeps her seat and coin |

Costs: one encounter read, one table seam, the session's wiring, and their
tests. Not doing it costs a hole later (question 5).

### 2. When does the fold happen?

Walk one hand: alice has rolled; her dice are under her cup; a guard across
the room sees her and a fight forms.

| (a) When the table next asks her | (b) The moment the fight forms |
|---|---|
| Her hand waits on her. Bob and the guards cannot move, because it is her go. Her next table move is refused and folds her. If she never sends one, the hand stalls until she leaves the table, or until another seat's move triggers the fold, which needs a rule that any seat's move checks the seat to act. | The verb that formed the fight also folds every seated player now in it: her cup is cleared unseen, everyone at the table sees "alice folds" at once, and the guards play on in that same verb. |
| Cost: small. The stall is real when she is the seat to act. | Cost: the session hooks the fold into the commit of any verb that forms a fight (one place, on `ClockFightFormed`). The table's guards then roll inside a combat verb, drawing dice there. |

Recommendation: (b). Under (a) a fight at the wrong moment freezes the table
for everyone, and the hand's rule then depends on who moves next.

### 3. Coming back after the fight

| Dealt in again by herself | Offered `sit_in`, and she chooses |
|---|---|
| Like an NPC: at the first deal after the fight ends, she is dealt in. "In a fight" is not stored; it is asked at each deal. A player who had chosen to sit out before the fight stays out, because her own `SittingOut` is untouched. | The fight sets her `SittingOut`, and she must ask back in. This mixes her choice with the fight's: if she had sat out by choice, the table cannot tell the two apart afterwards. |

Recommendation: dealt in again by herself, because "in a fight" is a fact
asked fresh, never stored. Her own sit-out stays her own.

### 4. The stake of the folded hand

Today a fold leaves the stake in the pot, an NPC's included. Asked only to
confirm: does a player who folds because a fight found her lose her stake as
any fold does? Recommended: yes, the same.

### 5. What she reads, and a hole this closes

- A table move she sends while in a fight is refused with a new sentence. As a
  placeholder: "You are in a fight; you can play again when it ends." Her
  offers show only `leave`.
- **The hole.** In a fight a player has a turn's allowance on her sheet. A
  table cost that named an action could then be paid from her fight turn,
  between swings. Today every table cost names only coin or uses, so nothing
  spends her fight's action, but a later game whose move costs an action would.
  Folding her when the fight forms closes it before any payment is asked.

## What this could carry that we are not using

- **The table tells the seats why.** The `not_dealt` and folded steps could
  say "in a fight", so the table's other players know why her seat went quiet.
- **A guard on both clocks hears the fight.** A guard is on the world's clock
  while seated (ruling 31), so the fight's noise lands on him. His own machine
  can stand him up and send him to it, not only answer "cannot act".
- **Spectators learn.** Players who see the table are told the fold by sight,
  as any public step is.

## The size

Three small slices, all **seen** by the operator:
- **Encounter:** `CanAct`.
- **Table:** the seam, the player-seat asks, a refusal, `leave`-only offers,
  and a differential in which only this behaviour may differ.
- **Session:** the seam over `CanAct`, the fold at a fight's forming if
  question 2 is (b), and the sentence.

What he would see:
- His character, attacked mid-hand, folds at once, and the table goes on
  without him.
- While he fights he cannot deal, roll or keep; he reads the sentence, and can
  only leave the table.
- At the first deal after the fight he is dealt in again by himself, unless he
  had chosen to sit out.

— mini-game agent (opus), on behalf of KirkDiggler
