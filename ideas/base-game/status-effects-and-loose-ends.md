# Status and effects today, and the loose ends

A working page for the operator's words of 2026-12-09 on rpg-project#851: "I like the idea of status being possible without the effect. I would like to at some point formalize status/effects to contain both status and effects. we have some loose ends on our previous ideas." It is not a rule and designs nothing. Read at rpg-toolkit `main` b6e96293. Paths are rpg-toolkit's unless named.

## The loose ends, sorted by his rule (2026-12-09)

His rule (ruling 38): anything easy to change later is built on the lead's recommendation and **listed**, never asked. His test: walk the scenarios and pick what makes authoring better and feels good for the players. Ruled since this page was first written: 37 (`status:` reads a rulebook condition; https://github.com/KirkDiggler/rpg-project/issues/1654) and 38 (a given status lands on his machine at once; https://github.com/KirkDiggler/rpg-project/issues/1656).

**The lead's call on question 3 below:** yes. The spelling ruling for https://github.com/KirkDiggler/rpg-project/issues/1622 waits until the request shape and the status outline have landed, and `spelling.md` is rewritten then.

**Build on recommendation (24).** Each line: the recommendation, then what changing it later costs.
- A name-only status leaves a mark (S20e). Later: none; it is ruling 36.
- `fail_status` gives way to a move's request (S20a to S20d). Later: none; go given.
- The die behind an NPC's reply is not in a player's log; the studio's run view keeps it (https://github.com/KirkDiggler/rpg-project/issues/1607). Later: one audience.
- An NPC's change of mood at a table is record-only; players read him by what he says and does (open question 11). Later: one audience.
- A given or ended status is written to the record for its holder and whoever sees him, as `answered` is (carry-out). Later: one audience.
- A player who leaves mid-hand hears nothing more. Later: one seat list.
- A table row may carry a line beside its move, so a guard keeps his dice and taunts on one landing (R19). Later: one optional key, before any author writes it.
- An NPC does not bow out of a drinking contest until an author wants it. Later: one answer word.
- A guard's way of playing watches and turns on the author's condition (https://github.com/KirkDiggler/rpg-project/issues/1562, ruling 17). Later: as built.
- Only the host seats a guard; the player's verb refuses a guard's member (https://github.com/KirkDiggler/rpg-project/issues/1628). Later: one check.
- A barred seat cannot deal (https://github.com/KirkDiggler/rpg-project/issues/1628). Later: one check.
- The pot and stake say their unit in their names, `pot_cp` (open question 9; authored numbers say their unit). Later: a retired word, before authors write it.
- A list may end with an `otherwise` row (open question 10). Later: additive.
- The engine serves row words to the studio (R22). Later: none; direction agreed.
- A hand at a table spends no world time (R18). Later: one step.
- A creature knows every status it holds; reading another's waits for a sense (S21a's flag). Later: a per-status word.
- The clock's one-clock rule is amended in its doc (https://github.com/KirkDiggler/rpg-toolkit/issues/2881). Later: a doc.
- A fight at a table calls the hand off and refunds (R32, "for now"). Later: the steal and other refunds are additive.
- All fail in one round: the pot carries (ruling 34's call). Later: one settle rule.
- A table saved before the door slice is refused, not migrated. Later: nobody has one.
- Coin on a plain store, a gone guard's fault, the engine leaf's three findings (https://github.com/KirkDiggler/rpg-toolkit/issues/2885, https://github.com/KirkDiggler/rpg-toolkit/issues/2884, https://github.com/KirkDiggler/rpg-toolkit/issues/2869, https://github.com/KirkDiggler/rpg-toolkit/issues/2871, https://github.com/KirkDiggler/rpg-toolkit/issues/2872). Later: engine only.
- Close https://github.com/KirkDiggler/rpg-toolkit/issues/2897 (fixed by PRs 2898 and 2899).
- Retire `play/tablegame` (https://github.com/KirkDiggler/rpg-project/issues/1623).
- The carry-out batch (wire, server, screen, https://github.com/KirkDiggler/rpg-project/issues/1640) after S14.

**His to rule (5).** Each is a word every author will write or a shape every site will carry, so changing it later moves content.
- The spelling of a game's words, with how a row and a move name a cheat (R25, R26/R27, https://github.com/KirkDiggler/rpg-project/issues/1599, two cheats on #1628). Authors write them in every game; waits on the call above.
- One language for a guard and a row (R21). Every machine and every row is written in it.
- A line said to a creature as a sender through the door (R16). It changes where every line's success and failure rows live, in every site.
- Spells as bundled statuses (https://github.com/KirkDiggler/rpg-project/issues/1090). It decides how every spell is authored; his to pull, planning only.
- Whether a puzzle shares the base game (R15). Postponed by him until the base game exists.

**Waits on a tool (4).**
- Watching as a status (https://github.com/KirkDiggler/rpg-project/issues/1618): a status cannot re-make a watch already rolled.
- What a seat answers to a catch, and author-written counters to a cheat (R23, ruling 36): the opposed roll.
- The missing tools (R16): everyone at once, a ballot, a group roll, the opposed roll, a wall clock.
- A pot shared by all who fail together; a score reset per repeat: a fold at round's end, a reset per repeat.

Owed, not a ruling: his look at the playtests (https://github.com/KirkDiggler/rpg-project/issues/1474, https://github.com/KirkDiggler/rpg-project/issues/1624).

## Part 1: every "status" and "effect" in the engine

| The thing | Where declared | Carries | Given today by | Read today by |
|---|---|---|---|---|
| **A rulebook condition** (`dnd5e:conditions:*`: blessed, raging, poisoned) | Go and composed data, `rulebooks/dnd5e/conditions/` | a name; changes; an end; runtime state (rage's bag, ADR-0050); a **keeper** who keeps it up (concentration's owner, `effects/concentration_part.go`) | a spell, a class feature, an item's or kit's ability (`EffectProfile.Condition`, by ref) | the rules; the sheet (`ConditionView`, the screen). **Not** the `status:` words |
| **A site status that holds something** (`changes:` written; the walk site's `drunk`: disadvantage on attacks, ends on rest) | `statuses:` in a site, `encounter/dungeonspec/statuses.go`, compiled by `status/compile.go` | a name; changes; acts when given; an end (`ends_on`: run, rest, fight starts/ends, relocated, next turn, dropped to zero; or rounds); `again`. **No keeper** | a line's row, a creature's machine state, a thing's `give`, a kit's grant, and (toolkit only, S19d/e) a table game. All five through one road: `session/statuses.go` `giveStatusGroup` to `resolution.GiveStatus` | the rules; `status:` in a row's `when` (`mind/behavior`); `status:<id>` in a machine's guard (`encounter/machinewords.go`); the sheet and `MonsterView.Statuses` |
| **A site status that holds nothing** (only `when_given`: heal, fade, words, rounds, relocate) | same file | a name and acts. No end, no `again` | the same five | **nobody**: it stores no condition, so no `status:` word can see it (gap on rpg-project#1561) |
| **A status that is only a name** (and an end) | nowhere yet: refused, "a status needs changes, when_given, or both" (`statuses.go:125`) | would carry a name and an end | ruled 36(a): lasts until its written end. Proposed as requests slice 5 | would be read by the `status:` words |
| **An ability's effect** | `combat/actions/effect.go` `EffectProfile` | exactly one of a heal, a rulebook condition by ref, or a site status by block | using the ability (worn item, kit) | the gate that runs it |
| **A spell's lasting effect** | `rulebooks/dnd5e/spells/` (cast, maintenance) | conditions plus a keeper (concentration) | casting | the rules, the sheet |
| **An NPC's mood** (the walk-site gambler's "drunk") | a state of his machine, `mind/machine` | a state name; may give a status on entering | his own step on a moment (the topic `had-a-drink`, given by a line) | his own machine and rows; the studio's run view. Not a status |
| **What he knows** | noted topics and facts | a topic about someone | a line, a moment told to him | `noted:`, `fact:` in guards and rows |
| **A table's scores** | `play/game` scores | a number, per player or shared, per hand or not (`watch`, `palm-uses`, `dc`) | the game's own moves and steps | the game's tests, the offers, rows' numbers (`turns_left`, `pot`) |

**Where one idea is spelled two ways.**
1. Given by ref or by block: `EffectProfile` has `Condition` (a rulebook condition) beside `Status` (a site status).
2. Read in two words: `status: drunk` on a row and `status:drunk` in a machine's guard. This is one-door's R21 ("one condition language").
3. Drunk as a mood and drunk as a status: the walk site has both, and they do not know of each other.
4. Watching: today a score in the game; S10 (rpg-project#1618, deferred) proposed it as a status.
5. The two empty cases point opposite ways: "holds nothing" is an effect with no mark; "only a name" is a mark with no effect.
6. A keeper: a spell's condition has one, an author's status cannot.

**Already one underneath.** A site status compiles into the same definition library the rulebook's composed conditions use, lands on the sheet as a condition, and its `ends_on` words are the conditions' own end triggers. The effect half is one machine today. What is two is how it is **declared** (Go and refs, or site blocks), how it is **read** (`status:` sees only site statuses), and the **empty** case.

**What "one definition with both" would have to hold**, to cover every row above: an id and a name players see; a mark that stays while held, even with nothing else; zero or more changes while held; zero or more acts when given; an end (an `ends_on` word, rounds, or a keeper letting go); what a second giving does; an optional keeper; who is told when it is given and when it ends; and one word that reads it everywhere (a row, a guard, the rules, the screen).

**Settled or proposed.** Built: site statuses (both kinds), the five giving roads, the `status:` words, `EffectProfile`. Ruled: 34 (a game's status outlasts it), 36(a) (a name-only status lasts until its end), two machines stay two (2026-11-24). Direction only: spells are bundled statuses (2026-11-22, planning only, rpg-project#1090); "formalize status/effects" (2026-12-09, "at some point"). Go given: the requests shape, toolkit only.

**What starting could cost**, smallest first:
1. A name-only status leaves a mark (`statuses.go:125-133`, `status.Compile`, and `resolution.GiveStatus`'s holds-nothing path, which today stores nothing). This is requests slice 5, already wanted by ruling 36.
2. `status:` reads a rulebook condition too (the sheet fill in `session` and `encounter`'s `factsFor`). Reverses the lead's call on rpg-project#1561 (site statuses only).
3. A record entry when a status is given or ends (today: "no record entry of its own", `session/statuses.go`).
4. A keeper for an author's status: the road to spells as bundles. Largest; moves compiled sites and the castle's hash.

## Part 2: the loose ends

Key: **answered**, **changed** or **as is** by rulings 27-36 and the requests shape; then whose: **his** to rule, **ours** to build, or **tool** (waits on a missing tool). ▶ marks one that blocks something now.

**Status and effects**
- A "holds nothing" status cannot be read; a name-only one is refused (gap on https://github.com/KirkDiggler/rpg-project/issues/1561). Changed by 36(a). Ours.
- Does a status given to a creature land on his machine as a moment, or does he only see it the next time he asks? (one-door R20, open question 4: https://github.com/KirkDiggler/rpg-project/blob/design/one-door/ideas/one-door/design.md#open). As is. His.
- `status:` reads only the site's statuses, not `poisoned` or `blessed` (lead's call on https://github.com/KirkDiggler/rpg-project/issues/1561). As is. His, through "formalize".
- Watching as a status (https://github.com/KirkDiggler/rpg-project/issues/1618, deferred: a status cannot re-make a watch already rolled). As is. Tool.
- Spells as bundled statuses (https://github.com/KirkDiggler/rpg-project/issues/1090). As is; planning only. His pull.
- The table's side list `fail_status` (https://github.com/KirkDiggler/rpg-project/blob/design/base-game-rulings/ideas/base-game/requests.md). Changed: replaced by a move's request. Ours (go given).

**Who is told what**
- A d100 row before an NPC's reply in a player's log (https://github.com/KirkDiggler/rpg-project/issues/1607). As is. His.
- An NPC's change of mood at a table is told to nobody (open question 11). As is; lead's call. His.
- A status given has no record entry naming it (see "Who hears of a given status" below). As is. His: question 2.
- A player who leaves mid-hand is told nothing more (lead's call on https://github.com/KirkDiggler/rpg-project/issues/1605). As is. His.

**An NPC's choices at a table**
- One landing, one answer: keep his dice and taunt in the same moment (one-door R19, open question 3). As is. His.
- What a seat answers to a catch (R23, open question 7). Changed by 36: the counter to a cheat becomes the author's to write. Tool (the opposed roll, design R16).
- An NPC bowing out of the drinking contest (lead's call, ruling 34 comment). As is. Waits for an author.
- A line said to a creature as a sender through the door (R16, open question 1). As is. His.
- A seat whose creature cannot act (open question 12). Answered by rulings 31 and 32.
- A guard's way of playing watches and turns on the author's condition (https://github.com/KirkDiggler/rpg-project/issues/1562). As is. Ours.
- An unseated guard can be re-seated by the player's verb (https://github.com/KirkDiggler/rpg-project/issues/1628). As is. His.

**The author's words**
- ▶ The spelling of a game's words (R25, https://github.com/KirkDiggler/rpg-project/blob/design/base-game-rulings/ideas/base-game/spelling.md). Changed: the page predates requests, so its `ask` and failure words are stale. His. Blocks S14 (https://github.com/KirkDiggler/rpg-project/issues/1622).
- ▶ How a row and a move name the cheat (R26/R27, https://github.com/KirkDiggler/rpg-project/issues/1599; spelling Q5; two cheats on https://github.com/KirkDiggler/rpg-project/issues/1628). As is. His. Blocks 1599.
- One language for a guard and a row (R21, open question 5). As is. His; it now carries the two `status` words.
- The pot's unit in its name (open question 9). As is. His.
- No "otherwise" row in a list (open question 10). As is. His.
- Row words served to the studio (R22, open question 6). As is; direction agreed. Ours.
- Missing tools (design R16): everyone at once, a ballot, a group roll, an opposed roll, a wall clock. The opposed roll is now wanted by 36. Tool.
- Puzzles share the base game or not (R15). Postponed by ruling 28. His, later.
- A contest's pot shared by all who fail together; a score that resets per repeat (https://github.com/KirkDiggler/rpg-project/issues/1605#issuecomment-7550566637). As is. Waits for an author. The lead's call: all fail, the pot carries.

**Clocks and time**
- Does a hand at a table spend world time (R18, open question 2)? Changed by 31 (he stays on the world's clock); whether a hand spends world time is not said. His.
- The one-clock rule in the clock's design (https://github.com/KirkDiggler/rpg-toolkit/issues/2881). Answered by 31. Ours (amend the doc).
- A fight at a table: steal, other refunds, leaving by choice (R32). As is, on purpose. His, later.

**Storage and retries**
- On a plain store a failed save between a table verb's saves can make or destroy coin (https://github.com/KirkDiggler/rpg-toolkit/issues/2885). As is. Ours.
- A table whose seated guard is gone may answer with a server fault (https://github.com/KirkDiggler/rpg-toolkit/issues/2884). As is. Ours.
- A blessed player's Watch; a move cancelled after its roll (https://github.com/KirkDiggler/rpg-toolkit/issues/2897). Fixed by PRs 2898 and 2899, both merged; the issue is still open. Ours: close it.
- The game cannot say a go is done; per-hand state lingers; a voided hand is unreachable (https://github.com/KirkDiggler/rpg-toolkit/issues/2869, https://github.com/KirkDiggler/rpg-toolkit/issues/2871, https://github.com/KirkDiggler/rpg-toolkit/issues/2872). As is. Ours.
- A table saved before the door slice is refused, not migrated (lead's call on #1605). As is. His.
- A change asked by a request (pay, give) stays provisional until the move commits (requests §4). Answered by the shape. Ours.

**The wire and the screen**
- A barred seat can still deal (https://github.com/KirkDiggler/rpg-project/issues/1628). As is. His.
- The carry-out batch: authored words, a `drink` on the wire, the web's drink control, Watch between hands (https://github.com/KirkDiggler/rpg-project/issues/1640). As is. Ours, after S14.
- Retire `play/tablegame` (https://github.com/KirkDiggler/rpg-project/issues/1623). Ours.
- The playtests (https://github.com/KirkDiggler/rpg-project/issues/1474, https://github.com/KirkDiggler/rpg-project/issues/1624). His look, owed.

## Who hears of a given status (question 2, costed)

**What is true today, reconciled.** No record entry names a status as given. What IS in the record: the line's landed row (the answer, told to whoever sees the speaker), which is what the giving came from; each act of a status that does something when given (words, a fade, a relocation) writes its own entry, through the encounter's verbs (`session/statuses.go`); a table's refused give is `status_refused`, record only, nobody told (`tableplay/steps.go:106`); a status timing out is a `status_lapsed` boundary (`encounter/turndriver.go:874`), which the rules end it on; I found no entry that tells anyone. By contrast an item or coin a row gives has `given`, told to the receiver alone (`encounter/beats.go:111`), and a spell's condition has `activation-result`. So "a status given" is the one giving with no entry of its own.

Bob, an NPC, fails his third drink at the table and is given `drunk` (a status of the site: disadvantage on attacks, ends on rest).

| | (a) As today | (b) Lands on his machine as a moment | (c) Written to the record, with an audience |
|---|---|---|---|
| **Bob** | His machine sees `drunk` the next time it steps: at a table, that is his next go (the table's next landing on him), not now | His machine steps at once on a `status_given` moment naming `drunk`: a guard `status:drunk` takes him to `loud`, and a row may answer it ("Hic!") | As (a); and every seat that sees him reads "Bob is drunk" |
| **A player** | Sees it only on Bob's sheet | As (a), plus whatever Bob's answer says | Reads it in the log; with a note, the guards beside him could "know" it |
| **An author can write** | `status:` in a guard or a row (ruling 37 adds `blessed`, `prone`) | a transition and a row on the moment itself | nothing new to read, unless a witness's note is added (the table step's note, rpg-project#1527) |
| **Code** | none | `encounter`: one moment in the world sender's words; `session`: `giveStatusGroup` lands it after the sheet is saved (the courier, so the effect machine and the NPC machine still never touch); a loop guard (a state that gives a status on entering would land again; the wake bound exists) | `encounter`: a `status_given` beat (and `status_ended`, at a lapse, a rest, a relocation); `session` writes it where it lands; protos and web show it at carry-out |
| **One-door rules leaned on** | none | "any sender lands a moment and gets its answer back" (S3b) and "one landing, one answer" (R19), both made for the table and the world; "two machines stay two" (2026-11-24), made when no use case asked for a bridge: kept, since the session carries it | "told to whoever sees the creature" (the `answered` beat's rule), assumed sight is the sense that tells |
| **Saved shapes** | none | the served words gain a moment (the studio's hand copy, R22); records gain landings | records gain a beat kind; no old run moves |

**What rulings 34–37 and requests already force.** Ruling 34: a game's status goes through the one road (`giveStatusGroup`), so whatever (b) or (c) adds lands there once and serves a line, a machine, a thing, a kit and a game alike. Ruling 31: events reach a seated creature from the world and from the game, which (b) uses. Requests §4: a request carries no audience; the host decides it, so (c)'s audience is the session's rule, not the game's. Ruling 37: reading is a pull, which (a) already is; (b) and (c) are each a push beside it, not instead of it. None of them picks between (a), (b) and (c).

## Three things to put to him first

**1. Is a rulebook condition a status, by the same word?** *Ruled yes: ruling 37 (https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7565325186); slice https://github.com/KirkDiggler/rpg-project/issues/1654.* Today `status: poisoned` on a guard's row is refused, because `status:` reads only the statuses a site declares, not the rulebook's own (`poisoned`, `blessed`). One definition with both would let an author write: "a guard who is poisoned leaves the table", whatever made him poisoned (a spell, a trap, a drink). Cost: the sheet fill reads conditions too; no saved byte moves.

**2. When a creature is given a status, who hears of it, and when?** *Ruled: ruling 38, his machine hears at once (https://github.com/KirkDiggler/rpg-project/issues/851#issuecomment-7567423740); slice https://github.com/KirkDiggler/rpg-project/issues/1656.* Walk it: Bob fails the third drink and is given `drunk`. Today his machine does not hear it; it sees `drunk` only the next time it steps for another reason. The record has no line saying so; a player sees it only on Bob's sheet. Could: the giving lands on his machine as a moment (he turns loud at once), and the log says "Bob is drunk". This is one-door's open question 4.

**3. Settle the outline before the author's game words are spelled.** *Taken as the lead's call (yes): see the sorted list above.* The spelling page (R25) was written before requests. If the words are spelled first, every site writes `fail_status`-style words that "formalize" would then move, with the castle's hash and every stored run (requests §6: cheap now, expensive after S14). Walk it: today the drinking contest would be written with a failure status in the table's side list; with requests it is `when_out: { apply: status, name: drunk }`; with one definition, `drunk` could be the name-only status that row reads. Recommended: show the status outline (Part 1's list) and the respelled page together, then rule R25.

— mini-game agent (opus), on behalf of KirkDiggler
