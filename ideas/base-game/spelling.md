# Spelling an authored game: the questions

A working document for the operator's rulings on [design](design.md) R25 (the
words an author writes for a game) and R26 (the words a row writes to use a
cheat, rpg-project#1599). It is not law. Each question is one screen: today's
words, the proposed words, and what to answer.

What is already ruled:
- the author writes the whole game, which belongs to the world and starts on
  the site (R12);
- every face states its value (R4);
- `palm` is a move defined in the game that changes a piece (R14);
- the step words are a closed list, refused by name outside it (R20).

The proposal below is the real definition the table builds today
(`rulebooks/dnd5e/tableplay/definition.go` `rulesOf`), written out, so nothing
in it is a sketch.

## Lady's Favor today (the walk site)

```yaml
games:
  ladys-favor:
    name: Lady's Favor
    dice: 5
    sides: 6
    keepAtLeast: 1
    rollBeatSeconds: 3
    faceScores: [1, 2, 0, 4, 5, 6]
    wins: low
    cheats:
      - {name: palm, kind: turn, usesPerHand: 3}
    slots: [Wish, Wager, Leap, Favor, Fortune]

gameTables:
  - id: mess-hall-table
    name: The mess hall table
    game: ladys-favor
    pay: pot
    stake: "2 sp"
    cheats: [palm]
    seats:
      - {npc: off-duty-gambler-1, purse: "3 gp"}
      - {npc: off-duty-gambler-2, purse: "3 gp"}

# one gambler's row that uses the cheat
- { when: [{ number: { name: showing.3, at_most: 0 } },
           { number: { name: turns_left, at_least: 1 } }],
    turn: worst, weight: 1 }
```

## The same game, written out (proposed words)

```yaml
games:
  ladys-favor:
    name: Lady's Favor
    pieces:
      d6:
        kind: die
        faces:                      # every face states its value
          - { face: "1", value: 1 }
          - { face: "2", value: 2 }
          - { face: "3", value: 0 }
          - { face: "4", value: 4 }
          - { face: "5", value: 5 }
          - { face: "6", value: 6 }
    places:
      unrolled: { seenBy: everyone, show: count }
      cup:      { seenBy: owner }
      showing:  { seenBy: everyone }
      kept:     { seenBy: everyone, slots: [Wish, Wager, Leap, Favor, Fortune] }
    eachPlayerStarts: [{ pieces: 5, of: d6, in: unrolled }]
    scores:
      pot:        { shared }
      watch:      { perPlayer, perHand }
      palm-uses:  { perPlayer, perHand, start: 3 }
      palm-made:  { perPlayer, perHand }
    steps:
      - open:   { cost: stake, into: pot }
      - turns:  { moves: [roll, show, keep, watch, palm],
                  doneWhen: [kept holds 5],
                  endsWhen: [players left 1] }
      - settle: { from: pot }
    moves:
      roll:  { onYourTurn, when: [cup empty, showing empty, unrolled not empty],
               does: { roll: unrolled, into: cup } }
      show:  { onYourTurn, when: [cup not empty],
               does: { reveal: cup, into: showing } }
      keep:  { onYourTurn, when: [showing not empty],
               does: { move: showing, into: kept, rest: unrolled, keepAtLeast: 1 } }
      watch: { oncePerHand, asks: perception, sets: watch }
      palm:  { when: [cup not empty, palm-uses reaches 1],
               does: { turn: a piece in cup, to: a face you choose },
               asks: sleight-of-hand, pays: { palm-uses: 1 } }
    winner: lowest total of kept
    tie: split the pot; what does not divide stays in the pot
    showBeatSeconds: 3              # the table's rule on a player's own show (ruling A)

gameTables:
  - id: mess-hall-table
    name: The mess hall table
    game: ladys-favor
    stake: "2 sp"                   # coin says its unit
    payout: pot
    allows: [palm]
    seats:
      - { npc: off-duty-gambler-1, purse: "3 gp" }
      - { npc: off-duty-gambler-2, purse: "3 gp" }
```

The old words (`dice`, `sides`, `keepAtLeast`, `faceScores`, `wins`,
`cheats[].kind`, `usesPerHand`, `rollBeatSeconds`, `pay`) are refused by name,
each with what to write instead.

## Question 1: the step words and tests

| Today (engine words) | Proposed (author words) |
|---|---|
| `setup`, `open`, `turns`, `round`, `repeat`, `settle` | the same six |
| `done` | `doneWhen` |
| `until` | `endsWhen` (on `turns`/`round`), `until` (on `repeat`) |
| `holds`, `empty`, `not-empty`, `players-left`, `reaches` | `kept holds 5`, `cup empty`, `cup not empty`, `players left 1`, `palm-uses reaches 1` |

Answer: keep the six step words as they are? Are tests written as short
phrases (`kept holds 5`), or as keyed maps (`{ place: kept, holds: 5 }`)?

## Question 2: how a move says what it does to a piece

| Before | After |
|---|---|
| `cheats: [{name: palm, kind: turn, usesPerHand: 3}]` | `palm: { does: { turn: a piece in cup, to: a face you choose }, pays: { palm-uses: 1 } }` |
| `keepAtLeast: 1` | `keep: { does: { move: showing, into: kept, rest: unrolled, keepAtLeast: 1 } }` |

Answer: is `does:` with one piece verb (`roll`, `reveal`, `move`, `turn`) the
right shape, and is "a face you choose" said in words or as `to: chosen`?

## Question 3: how a row names the cheat it uses (R26, rpg-project#1599)

| Before | After (the ruling 26 sketch) |
|---|---|
| `turn: worst` | `cheat: palm` with `turn: worst` under it |
| `turns_left` | `palm.left` |

```yaml
# after
- { when: [{ number: { name: showing.3, at_most: 0 } },
           { number: { name: palm.left, at_least: 1 } }],
    cheat: { palm: { turn: worst } }, weight: 1 }
```

Answer: `cheat: { palm: … }` and `palm.left`, or another spelling?

## Question 4: how long the written game is

The written game above is about 45 lines; today's is 10. Ruled: the author
writes it. The only question is whether BOTH are allowed:

| Only written | Written, or named from the world's library |
|---|---|
| every site writes the whole game | a site may write `game: ladys-favor` and set numbers (`stake`, `palm-uses.start`), the steps coming from a game kept in the world |

Answer: only written, or both?

## Question 5: two cheats at one table (rpg-project#1628)

Today a table that allows two cheats can only ever make the first: the move
takes no name. In the written words each cheat is its own move with its own
name (`palm`, `load`), so the finding goes away if a row and the player's
move both name the cheat (`cheat: palm`).

Answer: does a player's move name the cheat it makes, as a row does? The
proposal says yes; the offer already carries the move's name.
