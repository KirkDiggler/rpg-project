# Table games

Story: https://github.com/KirkDiggler/rpg-project/issues/1458. The rulings
come from the keep's mini game pass, https://github.com/KirkDiggler/rpg-project/issues/851.
The walkthrough, one hand played end to end, is [walkthrough.md](walkthrough.md).
The build shapes are in [wave-contract.md](wave-contract.md) and
[leaf-contract.md](leaf-contract.md).

## Shape

```mermaid
flowchart TD
    Author[The author writes a game and a table in the site file] --> Launch
    Launch[A run starts: each table is set up with its guards, their purses and the stake] --> Table
    Player[A player makes a move: sit, deal, roll, keep, sit out, leave] --> Rules
    Table[(The table in progress: seats, button, kept dice, pot)] --> Rules
    Rules[The D&D table rules: who is dealt in, coins, how a guard plays] -->|asks for the dice| Dice[The server's dice]
    Rules -->|plays the move| Table
    Rules --> Guards[Guards play their own turns until a player is up]
    Guards --> Table
    Rules --> Coins[Coins move: the stake out of each wallet or purse, the pot to the winner]
    Rules --> Step[Each step, carrying the whole table]
    Step --> Story[The run's story records it]
    Story --> Screens[Every player's screen draws the latest table]
```

**What a table game is, in the player's words.** You walk up to the off-duty
guards in the mess hall and sit down. A game such as Lady's Favor: five six-sided
dice. On your turn you roll, keep at least one die, and reroll the rest, until
all five are kept. Threes count zero; every other face counts its number. The
lowest total wins. Everyone dealt in puts the same stake into the pot, and the
lowest total takes the pot. The guards play their own hands with their own coins.

**What a table game is, in the author's words.** A *game* is the dice, the
round and the score: how many dice, how many sides, how many must be kept from
each roll, what each face counts, whether low or high wins, and optionally one
word per die for the guards to call out (for Lady's Favor: Wish, Wager, Leap,
Favor, Fortune). A *table* is placed in a site: it names a game, a stake each
seat puts in per hand, and the guards seated at it, each with their own purse.
The same game can sit at many tables.

**Words used here.**

- *The pot*: the coins in play for one hand. Every seat dealt in puts the stake
  in; the best total takes it. Players play against each other as well as
  against the guards.
- *The button*: the seat that acts first in the next hand. It moves one seat
  around the table after every hand, so each seat gets its turn to go first.
- *A hand*: one deal, every seat dealt in rolling in turn from the button, then
  the settle.
- *A sitting*: one table for one run, from the first seat taken to the end of
  the run.

**Three passes.**

1. *Straight play.* Sit, deal, roll, keep, settle, leave. Guards play their own
   seats. Coins move.
2. *The moves.* Watch, cheat by turning a die, both at once at a cost, caught,
   talking your way out, a held catch, a watched seat.
3. *Raises and the studio panel.* The button may propose a raise; guards are
   talked into it by Persuasion. The author builds the table in the studio.

## Law

### The server decides; the client draws

- The server decides every move, every roll and every payout. It never trusts
  the client.
- The screen computes nothing: no totals, no winners, no legality beyond
  greying a button the server would refuse. It draws the latest table it was
  sent.
- Every step at the table carries the whole table after it, so a screen that
  missed a step is whole again on the next one.
- Amounts on the wire are counted in copper; the screen shows them through the
  same coin display the wallet uses.

### Who owns what

- The table in progress (`play/tablegame` in rpg-toolkit) knows no rulebook. It
  holds seats, the button, kept dice, the pot and who is paid. It holds no
  randomness: every die face arrives from its caller. It moves no coins: it
  reports amounts and the caller moves them.
- The table never judges a changed face. It records that a die changed, from
  what to what; who may change one, and who noticed, belong to the rules.
- What D&D adds lives in the rulebook (`rulebooks/dnd5e/tableplay`): coins as
  money, guards' purses, how a guard plays, who is dealt in. It keeps no state
  between calls: it takes the sitting and returns the new sitting.
- The session owns no rules. It loads the sitting, hands the move to the rules
  with the server's dice, moves the wallets, records the steps and saves.
- The run's story records a table step without reading it; what a step means
  is the rulebook's.

### Coins

- Coins are conserved. When a hand opens, the pot is the stake times the seats
  dealt in, plus any coins carried from before. When it settles, the payouts
  plus the new carry equal the pot exactly.
- A player's coins are their wallet; a stake comes straight out of it, hand by
  hand. A guard's coins are the purse written on their seat.
- A seat that cannot cover the stake is not dealt in.
- A tie splits the pot evenly between the tied seats; a coin that cannot be
  split stays in the pot for the next hand.

### Moves

- A refused move changes nothing and rolls nothing.
- A hand opens only when a seated player deals. Any seated player may deal.
  Guards never deal.
- A seated player is dealt in unless they asked to sit out.
- Seats roll in turn around the table, starting at the button. The button moves
  to the next seat after every hand.
- When it is a guard's turn, the guard plays at once, until a player is up or
  the hand is over. A hand that is over settles at once.
- A player sits down by walking up to a guard seated at the table, within reach.
- A table seats at most eight.
- A player who leaves mid-hand leaves their stake in the pot. A member who
  leaves the run is taken off every table first.

### The author sets it

- The author sets the game, the stake per hand, who sits, and each guard's purse.
- The author sets what a caught player faces; the builder offers the
  consequence and fixes none.
- The author sets, for each seat, whether it rolls a hand.
- The author sets whether the table remembers a catch, so a caught seat is
  watched for the rest of the sitting.
- The author sets which cheats a table allows.
- The author sets whether raising is allowed, the limits on a raise, and the
  number each guard's Persuasion is rolled against.
- Nothing is filled in for the author: a table missing a game, a stake, a seat,
  or coins written as coins refuses the site by name.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | Each hand, the player chooses their move: play straight, watch (a Perception roll in place of passive Perception), cheat (Deception against whoever is watching), or both. Passive Perception is always on. Guards have the same moves and are caught the same way | KirkDiggler | 2026-12-03 |
| R2 | settled | Doing both in one hand puts both rolls at disadvantage | KirkDiggler | 2026-12-03 |
| R3 | settled | What a caught player faces is the author's setting | KirkDiggler | 2026-12-03 |
| R4 | settled | A catch can be called out, or held quiet and spent later, including when the guards catch that player | KirkDiggler | 2026-12-03 |
| R5 | settled, as a starting place | Caught with nothing in hand: Persuasion against the guards; pass and it is laughed off, fail and the author's consequence lands. Caught while holding a catch on that guard: no roll, the catch is spent | KirkDiggler | 2026-12-03 |
| R6 | settled | There are many kinds of cheat, and a table lists the ones it allows. The first: once per hand, turn one of your own dice to the face you want | KirkDiggler | 2026-12-03 |
| R7 | settled | Who rolls at the table is the author's setting, seat by seat, player or guard | KirkDiggler | 2026-12-03 |
| R8 | settled | Two pay rules: against the house, and the pot. In a pot game players play against each other, and each guard has their own bankroll | KirkDiggler | 2026-12-03 |
| R9 | settled | Seats roll in turn around the table and the button moves each hand. With it, the four calls under R8 stand: the pot is built first; a catch reads the same whoever catches whom; a tied pot splits and a coin that cannot split stays in; a seat that cannot cover the stake sits out | KirkDiggler | 2026-12-03 |
| R10 | settled | A caught seat, player or guard, is watched for the rest of the sitting (every check to catch it again is at advantage), and the author sets whether the table remembers a catch this way | KirkDiggler | 2026-12-03 |
| R11 | settled | The author sets a fixed stake. The button may propose a raise within limits the author sets, or the author turns raising off. Players answer for themselves (yes pays, no sits the hand out). Guards answer by a Persuasion roll from the proposing seat against a number the author sets per guard | KirkDiggler | 2026-12-03 |

### The operator's words, and where each ruling is recorded

- **R1.** "I think the player chooses to use one of the moves. they can be a
  watcher or a cheater or both but it is up to them"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085
- **R2.** The first thought was cheat or watch, not both. The operator's words
  that moved it: "I like that if you wanna do both you are at disadvantage. …
  I like the choice though."
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085
- **R3.** "I think turning into trouble or not is an author choice."
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085
- **R4.** "I love catching to spend it later if they catch me"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085
- **R5.** "i think this sounds great and at min is a good starting place."
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358193020
- **R6.** "i think we will have many ways to cheat but yeah turning a face to
  your chosen value is a great first one"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358335532
- **R7.** "this should be author-able. it is up to the author how slow or who
  is rolling. I can see a high stakes game where multiple guards are in play"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358384469
- **R8.** "i see it now. yeah in a pot game players are playing against each
  other, each guard has their own bankroll and if we are being honest, I know
  this is the game mode my friends are most interested in. against the house
  could be our starting point if we want"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358521481
- **R9.** "your calls match mine. I like the button moving around the table
  gives people a reason to stay in. I also like the strategy from cheating
  early in the rotation or at the end"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358881672
- **R10.** "I agree and think that should be author-able"
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7359099355
- **R11.** "I think the author can set limits to what a raise can be or not,
  otherwise i think you have a solid plan."
  https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7360817697

Where the pass starts, in the operator's words
(https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085):
"this month my goal is to have the keep play testable. mini games are the
biggest things missing." and "i think opening up a game builder that could hold
lady's favor would be the simpler item that would have the biggest payoff. I
think starting there would be good. remember though we have deception,
perception, persuasion skills that should be usable in the game."

### Calls the lead took, which the operator can overturn

These are not the operator's rulings. Each was taken on the lead's own
recommendation and listed for the operator, who can overturn any of them.

| ID | status | scope | taken by | date | where |
|---|---|---|---|---|---|
| C1 | call, open to overturn | Three passes, straight play first; pass 1 shapes leave room for the rest | the lead | 2026-12-03 | https://github.com/KirkDiggler/rpg-project/issues/1458#issuecomment-7361289810 |
| C2 | call, open to overturn | The table in progress is a new rulebook-free piece in the toolkit (`play/tablegame`), not written inside the D&D rulebook | the lead | 2026-12-03 | same |
| C3 | call, open to overturn | What D&D adds lives in its own rulebook package (`rulebooks/dnd5e/tableplay`), called by the session the way the check resolver is; not woven into the encounter | the lead | 2026-12-03 | same |
| C4 | call, open to overturn | One wire verb with move kinds, and every step carries the whole table; not one call per move with small changes | the lead | 2026-12-03 | same |
| C5 | call, open to overturn | A hand opens when any seated player deals; guards never deal; a seated player is dealt in unless they chose to sit out; nobody waits on every player to answer | the lead | 2026-12-03 | same |
| C6 | call, open to overturn | Coins come straight from the wallet, hand by hand, with no chips. A guard's coins are a purse written on their seat, because guards have no wallet in the engine today | the lead | 2026-12-03 | same |
| C7 | call, open to overturn | One way a guard plays for now: keep the best and second-best faces (threes and ones in Lady's Favor), else the single best die. It becomes an author setting with the moves in pass 2 | the lead | 2026-12-03 | same |
| C8 | call, open to overturn | A player sits down by walking up to a guard seated at the table, not by clicking a table prop | the lead | 2026-12-03 | same |
| C9 | call, open to overturn | A table seats at most eight | the lead | 2026-12-03 | same |
| C10 | call, open to overturn | A site gets two new root sections, `games:` and `gameTables:`, beside `bundles:` and `templates:`; the game and the table are written apart, so a game moving to a shared library later changes one line in the site | the lead | 2026-12-03 | same |
| C11 | call, open to overturn | A saved table with leftover coins and an open hand is refused on load | the lead | 2026-12-03 | https://github.com/KirkDiggler/rpg-project/issues/1458#issuecomment-7368737049 |
| C12 | call, open to overturn | Folding from a hand that is already over does not announce it over a second time | the lead | 2026-12-03 | same |
| C13 | placeholder, the operator's to change | The keep's mess hall table: four guards on the gambler spots in the served keep, a stake of 2 sp a hand, 3 gp in each guard's purse. The lead added this content on the operator's behalf so the table can be played; none of it is the operator's choice | the lead | 2026-12-03 | [wave-contract.md](wave-contract.md), "Amendments, 2026-12-03", S6 |

## Open

- **Pass 2, the moves.** Not drafted. Not yet said: how a watch and a cheat
  meet as rolls (which roll goes against which, and when in the hand); when a
  turned die can be turned (on your own turn only, or after); what the other
  seats see of a turned die, and when; the list of consequences the author
  picks from for a caught player; how a held catch is shown to the player who
  holds it and spent; how a guard decides to watch or cheat; how the author
  sets how a guard plays.
- **Guards have no skill numbers in play today.** Monsters have no skill
  numbers in the engine
  (https://github.com/KirkDiggler/rpg-toolkit/issues/1358), so a guard cannot
  watch, cheat or be persuaded by a roll yet. The lead's plan is that the
  author writes each guard's numbers on their seat; that is a plan, not a
  ruling.
- **A check cannot be asked at disadvantage by the situation today.** Only a
  condition or a feature can impose it. Doing both in one hand (R2) needs that
  tool.
- **Pass 3, raises and the studio panel.** Not drafted. Not yet said: the
  shape of a raise limit; how a raise is offered and answered on screen; what
  the studio panel shows and in what order. The studio cannot yet read back
  the `games:` and `gameTables:` sections; that round trip is its own later
  piece of work.
- **Who rolls, seat by seat (R7).** Ruled as the author's setting; not built
  in pass 1, where every seat dealt in rolls.
- **Against the house (R8).** Ruled as the second pay rule; not built. All
  seats rolling at once (R9) stays a possible later table setting.
- **Where games are stored long term.** The operator's thought, not a ruling:
  "where are these stored? we can start on the site for now but I could also
  see us making [table games] their own repository that is used in sites. if
  lady's favor was in a bunch of sites, we could create a new version of it and
  if the site has latest as the version they would auto pick it up."
  (https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7358193020).
  Games are written in the site for now. A site file today shares pieces only
  inside itself; nothing is shared across site files.
- **Live sync, for the timed games later.** Lady's Favor is turns and dice and
  does not need it. The operator's words on the shortcut: "right now we run on
  a single server instance, later we can make sticky sessions but an in memory
  spot like we have for our cache i think would unlock that and keep it server
  authoritative. we will never trust the client. that means we took a shortcut
  and we will need to do it properly before it ever hits the released version."
  (https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7357984085).
  How it is done properly is not decided.
- **The builder's scope.** Proposed, not ruled: the builder holds table games
  (seats, turns, dice, stakes), tested by setting up a second tavern dice game
  from the same pieces with no new engine words; it is not asked to hold the
  library's star chart.
- **Persuasion beyond raises.** Coaxing one more hand out of a guard is ruled
  (R11); getting the guards gossiping is still loose.
- **The words for each die.** A game may carry one word per die for the guards
  to call out. Where and when the guards call them out is not said.
- **Coins left at the table.** A coin that cannot split stays in for the next
  hand. What happens to coins still carried when the run ends, or the last
  seat leaves, is not said.
- **The keep's mess hall content.** The four guards, the 2 sp stake and the
  3 gp purses are placeholders (C13). The keep design also leaves open the
  starting funds, the guard count, and the price and purchase of buying the
  guards a round.
