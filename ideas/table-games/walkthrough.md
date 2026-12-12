# Table games: one hand, end to end

Story: https://github.com/KirkDiggler/rpg-project/issues/1458. The law is
[design.md](design.md); this page explains it by playing one hand. Rulings are
cited by their number in that doc (R1 to R11 are the operator's; C1 to C13 are
the lead's calls).

## What this is

A table game adds one new thing to the engine: a table that holds a dice game
in progress, with no rulebook in it. Around it sit the pieces that already
exist: the site file the author writes, the run that loads it, the server's
dice, each player's wallet, and the run's story that every screen follows. It
does not add a chip currency, a second dice roller, or a game the screen
works out for itself.

## Who does what

| Piece | What it holds | What it is handed, and what it gives back |
|---|---|---|
| The site file (`games:` and `gameTables:`) | The game as the author wrote it, and the table: stake, guards, purses | Compiled when the site loads; refused by name when something is missing |
| The table in progress (`play/tablegame`, rpg-toolkit) | Seats, the button, each seat's kept dice and showing dice, the pot, coins carried over | Given die faces and moves; gives back what happened, step by step, and who is paid |
| The D&D table rules (`rulebooks/dnd5e/tableplay`, rpg-toolkit) | Nothing between calls | Given the sitting, a move, the wallets and the dice; gives back the new sitting, the steps, and the coins to move |
| The run (`rulebooks/dnd5e/session`, rpg-toolkit) | The sitting, saved with the run | Given a player's move; moves wallets, records each step, saves |
| The wire (rpg-api-protos) and server (rpg-api) | Nothing of its own | One move in; the whole table out, and each step to every screen |
| The table panel (rpg-dnd5e-web) | The latest table it was sent | Draws it; sends the player's move |

What each piece refuses to do, though it could:

- The table never rolls a die and never touches a coin. Faces come from its
  caller; it reports amounts and the caller moves them.
- The table never judges a turned die. It records "this die went from 5 to 3";
  whether that was allowed, and who saw it, is the rules' business (pass 2).
- The D&D rules keep nothing between calls. Everything they need is handed in.
- The run holds no rules. It does not decide who is dealt in or who wins.
- The run's story records a table step without reading it.
- The screen works nothing out: no totals, no winners. It greys a button only
  where the server would refuse it.

## The hand

This is the worked example from [leaf-contract.md](leaf-contract.md), played
by three seats: Ana, Bo and Cy. The example is the table's own test, so all
three play like players and nobody is a guard. At a keep table the guards sit
first, and the first guard holds the button; that changes who goes first, not
how the hand runs.

The example's stake is 2. At a D&D table every amount is counted in copper, so
read it as a stake of 2 cp a hand. (The keep's mess hall placeholder is 2 sp a
hand; see C13.)

### 1. Ana, Bo and Cy sit down

Each walks up to the table and sits. Ana sat first, so Ana holds the button
and will act first.

- Every screen shows three seats in order, Ana, Bo, Cy, with the button at Ana.
- Coins: nothing moves.

### 2. A hand opens

A seated player presses **Deal**. Any seated player may; guards never do (C5).
Each seat whose wallet covers the stake is dealt in; a seat that cannot cover
it, or asked to sit out, is not (R9).

- Coins: 2 cp comes out of each of the three wallets. The pot is 6 cp.
  Nothing was carried over, so the pot is exactly the three stakes.
- Every screen shows the pot at 6 cp and that it is Ana's turn.
- Ana's screen offers **Roll**. Bo's and Cy's screens offer nothing for the
  hand until their turn.

### 3. Ana's turn: total 3

| Ana does | Faces | Kept so far | Total so far |
|---|---|---|---|
| Rolls five dice | 3 3 5 2 6 | | |
| Keeps both threes | | 3 3 | 0 |
| Rolls the other three | 1 4 6 | 3 3 | 0 |
| Keeps the 1 | | 3 3 1 | 1 |
| Rolls the last two | 3 2 | 3 3 1 | 1 |
| Keeps both | | 3 3 1 3 2 | 3 |

Threes count zero, so Ana's five dice add to 0 + 0 + 1 + 0 + 2 = 3.

- Every screen sees each roll and each keep as it happens: the faces showing,
  the dice kept, and the total so far. In this pass nothing at the table is
  hidden from anyone seated.
- Ana's screen offers **Keep** only once dice are showing, and **Roll** only
  once Ana has kept from the last roll. Each keep must take at least one die. A
  keep the server refuses (no dice picked, or a die picked twice) changes
  nothing and rolls nothing.
- When Ana's fifth die is kept, the turn passes to Bo.
- Coins: nothing moves.

### 4. Bo's turn: total 25

Bo rolls 6 6 5 4 4 and keeps all five: 6 + 6 + 5 + 4 + 4 = 25. In a game where
lowest wins, that is a poor hand, but keeping everything is allowed. The turn
passes to Cy.

### 5. Cy's turn: total 12

| Cy does | Faces | Kept so far | Total so far |
|---|---|---|---|
| Rolls five dice | 3 1 2 6 6 | | |
| Keeps 3, 1 and 2 | | 3 1 2 | 3 |
| Rolls the other two | 5 5 | 3 1 2 | 3 |
| Keeps one 5 | | 3 1 2 5 | 8 |
| Rolls the last die | 4 | 3 1 2 5 | 8 |
| Keeps it | | 3 1 2 5 4 | 12 |

**A turned die, in the table's own test.** Before the settle, the test turns
one of Cy's kept dice from 5 to 3, so Cy's total becomes 7. The table records
the change and judges nothing. No player can do this in pass 1. Turning a die
is the first cheat (R6), and it arrives with the moves in pass 2: when it can
be done, who may see it, and what happens if someone is watching (R1, R2) are
not decided yet. Here it changes nothing: Cy's 7 still loses to Ana's 3.

### 6. The settle: Ana wins, the button moves to Bo

Every seat in the hand is done, so the hand settles at once. No one presses
anything.

- Lowest total wins: Ana 3, Cy 7 (12 before the turned die), Bo 25.
- Coins: the whole pot, 6 cp, goes into Ana's wallet. Nothing is carried over.
- Over the hand: Ana is up 4 cp (paid 2, won 6); Bo and Cy are each down 2 cp.
  6 cp went in and 6 cp came out.
- The button moves to the next seat after Ana: Bo. Bo acts first next hand.
- Every screen shows Ana paid 6 cp, the hand closed, and the button at Bo. Any
  seated player may now deal the next hand.

## What each player sees, and what they do not

- Everyone seated sees the whole table: the seats in order, the button, the
  stake, the pot, every seat's kept dice and total, and the dice showing for
  the seat whose turn it is.
- A player sees their own coins and the coins in each guard's purse. They do
  not see another player's wallet; it is not sent.
- Every change reaches every screen as a step carrying the whole table, played
  about once every 0.7 seconds. A screen that joins late draws the latest table
  at once.

## Edges, in the same terms

- **A tie.** If Ana and Cy had both made 3, the 6 cp pot would split: 3 cp
  each. Had the pot been 7 cp (one coin carried in from before), each would be
  paid 3 cp and 1 cp would stay in the pot for the next hand (R9).
- **A seat that cannot cover the stake** is not dealt in for that hand. If
  fewer than two seats are dealt in, the deal is refused. If the player who
  deals cannot cover the stake, the deal is refused.
- **Leaving mid-hand.** The player's 2 cp stays in the pot. If it was their
  turn, the turn passes on. If they held the button, it passes to the next seat.
- **Everyone leaves mid-hand.** The pot stays at the table and is added to the
  next hand's pot.
- **A guard's turn.** The guard plays at once with the server's dice, keeping
  their best and second-best faces (threes and ones in Lady's Favor), else the
  single best die (C7). Their stake comes out of their purse, and a win goes
  back into it.
- **The run ends, or a player leaves the run.** They are taken off every table
  first, as a leave.

## Where a likely change lands

- A second dice game: a new entry under `games:` in the site. No engine change.
- How a guard plays as an author setting: the D&D table rules and the site.
- Turning a die (pass 2): the table already records a changed face; the rules
  decide who may and who sees it.
- Against the house as a pay rule (R8): the table, as a second pay rule beside
  the pot.
- Raises (pass 3): the D&D table rules, the site, and a new move on the wire.
