# The lineup, written in one shape

A working document for [the base game design](design.md) (rpg-project#1605).
It is not law. It writes four games in the same headings to test whether the
base game and the pieces kit could hold them.

**Every sketch below is shape; its spelling is not ruled.** The author writes
the whole game (design R12), so these sketches are close to what an author
writes, in the closed step words (R20); the spelling of every key is shown to
the operator before the site-dialect slice is built (R25). Numbers marked
`# placeholder` are not authored and not ruled; they are there so the sketch
is complete. Every face states its value (R4).

The headings, in order: source, places, steps, moves, combining, scores, end,
winner, payout.

## The step words

The six step words (design R20) and the tests they read. Both are closed
lists the site check enforces, refusing any other word by name; there is no
expression language.

| Step word | What it does |
|---|---|
| `setup` | Piece verbs run once when the game (or a hand) starts: deal, draw, fill a supply. |
| `open` | Every player still in pays the same named cost at the door; what it buys lands in a shared score (the stake into the pot). |
| `turns` | Players take turns on the game's turn clock from a named start, making the step's own moves. A player's turn lasts until their `done` test holds; the step ends when every player still in is done, or at once when its `until` holds. |
| `round` | Every player still in gets one go, in clock order. A betting round is a named round from the kit, with its own end. |
| `repeat` | Runs its steps again `until` a test holds. |
| `settle` | Takes each player's total (combined by the caller from the kit), ranks by the winner rule, applies the tie rule, hands back the payout as values and leaves what does not divide in the score it split. |

| Test | Reads |
|---|---|
| `<place> holds <n>` / `<place> empty` | A place of the player whose go it is, or a shared place |
| `<source> empty` | A finite supply or a deck |
| `players left <n>` | Who is still in on the game's clock |
| `<score> reaches <n>` | A named count |

Every step that is not `repeat` may also carry an `until`, which ends it at
once. The base game runs the steps itself (design R27); a hand is one run of
them, and the next hand keeps every score not marked per hand (design R28).
A move's `when` reads the same tests. Anything that needs arithmetic on a
score, a comparison between two players, or a choice of target is not a step
word; it is a named component of the kit, a rulebook ask, or a gap.

## Lady's Favor, rebuilt (the first step)

As on the walk site today: five six-sided dice, keep at least one from each
roll, a 3 scores 0 and every other face its number, lowest total wins, the pot
pays, a `palm` cheat that turns a die with 3 uses per hand, slots named Wish,
Wager, Leap, Favor and Fortune.

```yaml
# SHAPE: spelling not ruled (R25)
lady's-favor:
  clock: turn                      # a play/clock Turn; seats in table order
  source:
    d6:
      kind: die                    # gives a face again on every roll
      faces:
        - { face: "1", value: 1 }
        - { face: "2", value: 2 }
        - { face: "3", value: 0 }
        - { face: "4", value: 4 }
        - { face: "5", value: 5 }
        - { face: "6", value: 6 }
    pieces: 5 of d6, per player
  places:
    unrolled: { per: player, seen-by: everyone, shows: count only }
    cup:      { per: player, seen-by: owner, shown-after: beat }   # beat: design R17
    showing:  { per: player, seen-by: everyone }
    kept:     { per: player, seen-by: everyone, names: [Wish, Wager, Leap, Favor, Fortune] }
  steps:
    - open: { cost: the table's stake, into: pot }
    - turns:
        from: the button
        moves: [roll, show, keep, watch, palm]
        done: kept holds 5
        until: players left 1
    - settle: { from: pot }
  moves:
    roll:
      when: [cup empty, showing empty, unrolled not empty]
      verbs: [roll every piece in unrolled into cup]
    show:
      when: [cup not empty, beat passed]
      verbs: [reveal cup into showing]
    keep:
      when: [showing not empty]
      picks: at least 1                    # every one when fewer remain
      verbs: [move picks from showing into kept, move the rest of showing into unrolled]
    watch:
      once: per hand
      asks: the rulebook, a perception roll for a total   # not a piece (R7)
      sets: watch
      status: watching, for the hand       # listens: a palm by this player is at disadvantage
    palm:
      when: [cup not empty]
      uses: palm-uses
      verbs: [turn one piece in my own cup to a face I name]   # seen by nobody: the cup's rule
      asks: the rulebook, a sleight-of-hand roll for a total
      then: compare with every other player's watch, else their passive perception
  combining: add the values in kept
  scores:
    pot:       { shared, unit: copper }       # what a settle cannot divide stays here for the next hand
    watch:     { per: player, per: hand }
    palm-uses: { per: player, per: hand, starts: 3 }
  end: every player still in is done, or players left 1
  winner: lowest total
  tie: split the pot evenly; what does not divide stays in the pot
  payout: pot to the winners, as values; the host moves the coins
```

**What the base cannot do yet:**

- The beat is a rule of the cup (`shown-after`), with the time handed in by
  the caller (design R17); it is carried, not missing.
- The catch. `then: compare …` is an opposed comparison across every seat;
  today it is a one-off inside the table, and the opposed roll is a missing
  tool (design R16).
- The stake. `open` charges coin at the door (design R18); the door needs
  coin as a keyed pool on the payer's sheet, which the plan builds.
- The payout. The pot leaves as values and the host moves it to wallets
  (design R19).
- A palm caught leaves a note with the seats that beat it (the table's caught
  topic); that is the composition's, not the base game's, and the shape has
  no heading for it.

## Hold'em, on paper only

The test that the shape could hold it (R9). Nothing here is built.

```yaml
# SHAPE: spelling not ruled (R25)
holdem:
  clock: turn
  source:
    deck:
      kind: deck                   # gives each piece once, then runs out
      pieces:                      # 52: thirteen faces in each of four suits
        - { face: "2", value: 2, suit: clubs }
        - { face: "3", value: 3, suit: clubs }
        # … each face 2 to 10 states its number …
        - { face: J, value: 11, suit: clubs }
        - { face: Q, value: 12, suit: clubs }
        - { face: K, value: 13, suit: clubs }
        - { face: A, value: 14, suit: clubs }
        # … the same thirteen for diamonds, hearts, spades
  places:
    deck:  { shared, seen-by: nobody }
    hand:  { per: player, seen-by: owner, until: showdown }
    board: { shared, seen-by: everyone }
    out:   { shared, seen-by: nobody }      # burned and folded cards
  steps:
    - setup: [shuffle deck]
    - open: { blinds: small and big, from the two players after the button }   # forced bets
    - setup: [deal 2 from deck into each hand]
    - round: betting                       # named kit component
    - setup: [deal 1 from deck into out, deal 3 from deck into board]
    - round: betting
    - setup: [deal 1 from deck into out, deal 1 from deck into board]
    - round: betting
    - setup: [deal 1 from deck into out, deal 1 from deck into board]
    - round: betting
    - setup: [reveal every hand still in]
    - settle
  moves:                                   # the betting round's own moves
    check: {}
    bet:   { cost: coin, into: pot }
    call:  { cost: coin, into: pot }
    raise: { cost: coin, into: pot }
    fold:  { verbs: [move my hand into out], leaves: the hand }
    all-in: { cost: every coin I have, into: pot }
  combining: best 5 of hand and board, by the poker pattern list   # named kit component
  scores:
    pot:  { shared, unit: copper, splits: when a player is all in }
    bets: { per: player, per: round }
  end: settle reached, or players left 1
  winner: highest pattern, then its tie-breaks
  tie: split the pot (or side pot) evenly
  payout: each pot to its winners, as values
```

**What the base cannot do yet:**

- A source that runs out is in the kit's shape; dealing from it is not built.
- Private and shared places in one game, best five of seven, and an ordered
  pattern list with tie-breaks are kit components not built.
- The betting round (check, bet, call, raise, fold, all in, the round ending
  when every bet is matched) is a named component, because its end test reads
  every player's bet against the highest, which no step word can say.
- Side pots: a pot that splits when someone is all in.
- **An ace is both 14 and, in a straight to five, 1.** A face with one value
  cannot say it. Either a pattern in the list carries the alternate value, or
  a face may state more than one value; R4 forbids leaving it implied, and
  neither is decided.
- A fold leaves the hand but not the table: the game's clock needs "out of
  this hand, still seated", which today's table holds and `play/clock` does
  not.

## The drinking contest

A saving-throw game with no pieces. Where it sits in the world is the
operator's; it is not in the keep design.

```yaml
# SHAPE: spelling not ruled (R25)
drinking-contest:
  clock: turn                      # wants everyone at once: see below
  steps:
    - open: { cost: one drink each, into: nothing }   # placeholder: who pays for the drinks
    - repeat:
        until: players left 1
        steps:
          - round:
              move: drink
  moves:
    drink:
      asks: the rulebook, a constitution save against the round's DC   # not a piece (R7)
      on-fail: out of the contest
      on-success: drinks + 1
  scores:
    drinks: { per: player }
    round:  { shared }
  end: players left 1, or every player still in failed in the same round
  winner: the last player still in
  tie: everyone who failed together in the last round   # placeholder: sudden death or a shared title
  payout: a title, or the pot if one was staked
```

**What the base cannot do yet:**

- Everyone drinks at once. A `round` on a Turn clock is one at a time; rounds
  where everyone acts at once are a missing tool (design R16).
- The round's DC rises each round. "DC 10 plus the round" is arithmetic on a
  score, which no step word says; it needs a named component (a rising
  difficulty) or a table of DCs per round, written by the author.
- A failed save may leave a condition on the drinker (poisoned, asleep).
  Whether that leaves the game as an outcome or is the rulebook's own
  consequence of the save is design R19.

## The banquet food fight

A strike at a target outside a fight, from a finite shared supply.

```yaml
# SHAPE: spelling not ruled (R25)
food-fight:
  clock: turn                      # placeholder: a turn clock, or the world's own clock
  source:
    food:
      kind: supply                 # faceless pieces until it runs out
      count: 12                    # placeholder
  places:
    tables: { shared, seen-by: everyone, holds: food }
    out:    { shared, seen-by: everyone }   # thrown food
  steps:
    - setup: [fill tables from food]
    - turns:
        from: whoever started it
        done: after one throw          # one action's flow per turn
        until: tables empty
    - settle
  moves:
    throw:
      cost: one action, and one food from tables   # a cost at the door, paid by the game's supply
      verbs: [move one food from tables into out]
      asks: the rulebook, an attack roll at a target, no damage
      on-hit: hits + 1
  scores:
    hits: { per: player }
  end: tables empty
  winner: most hits
  tie: placeholder
  payout: a title the NPCs use afterward
```

**What the base cannot do yet:**

- A strike with no damage and no condition is refused (a strike must declare
  one). A throw that only counts a hit needs the attack roll without either,
  or a harmless on-hit condition; the rulebook decides.
- Choosing a target is the world's (reach, sight, who is in the hall); the
  base game has no heading for a target, and should not.
- The game runs on its own clock, beside the world's (design R31). Whether that
  clock is a turn clock with rounds, or one where everyone throws at once
  (a missing tool, design R16), is the food fight's story to settle; the keep
  wants it brief and lively.
- Repeat hits versus unique targets, ties and the title are the author's and
  not settled in the keep design.
- The supply paying a throw's cost means the game in progress is a second
  budget at the door, as an item's uses are; Lady's Favor's palm uses are
  the first such pool the plan builds.

## Where the step words fail, honestly

- **The turn loop is already a small program.** "Each player, from the
  button, rolls what is unrolled, shows, keeps at least one, until five are
  kept" needs `turns` with a `done` test and four moves whose `when` tests
  order them. It holds because each test reads one place; the first game that
  needs "keep at least one more than last time" breaks it.
- **Arithmetic is refused.** A rising DC, "the lowest total," and "best five
  of seven" are named components, not expressions. Each new one is a kit or
  rulebook change, which is the cost of keeping the author out of a scripting
  language.
- **Comparisons between players are not step words.** The catch, the betting
  round's end and the winner rule all compare players; each is a named
  component or a rulebook ask.
</content>
</invoke>
