# A feature that offers a choice when used

Part of [design.md](design.md). Status: shape settled by ruling R21 (approach 1), 30 December 2026; story [rpg-project#1949](https://github.com/KirkDiggler/rpg-project/issues/1949).

## What we want

A player presses a class feature and it does what its rule says. Some features
are one thing: Action Surge, Second Wind, Reckless Attack. Some are a choice
made at the moment of use:

| Feature | The choice |
|---|---|
| Cunning Action (rogue 2) | Dash, Disengage or Hide, as a bonus action |
| Step of the Wind (monk 2) | Dash or Disengage, for 1 ki and a bonus action |
| Channel Divinity (cleric 2, paladin 3) | one of the options the class and subclass bring |
| Wild Shape (druid 2) | a beast form |

We want one feature on the sheet, named as the rule names it, and a player who
picks among its options when she uses it. Each option has its own price and its
own effect. The server and the screen learn the options from the rulebook; they
hold no list of their own.

## What the build can say today

Measured at `rpg-toolkit` `1f8643841`. Paths are under `rulebooks/dnd5e/`.

A feature a player presses is a **described feature**: it returns one
`actions.Definition`, a price and an effect, and the session charges the price
when it is used (`features/described.go`, `session/activate.go`). Action Surge,
Rage and Second Wind are built this way.

A status `Offer` is a different thing. It answers an event its holder hears, as
Warding Flare answers an attack (`status/kinds.go`). The turn menu never asks a
held status for a row (`character/action_economy.go`). A status cannot be a
button.

Three things the description cannot say:

| Missing word | What it stops | Evidence |
|---|---|---|
| A choice | One feature has one description and one row; no input names an option | `character/ability_definition.go`, `session/activations.go` |
| A price that grants movement | A description with no effect is accepted only when its price grants a turn slot | `combat/actions/definition.go`, `resolution/gift.go` |
| A check that decides the effect | A description heals or gives a status; Hide is a Stealth contest | `combat/actions/effect.go`, `combatabilities/hide.go` |

What that costs now: Step of the Wind always disengages. Its Dash cannot be
chosen and banks no movement
([rpg-toolkit#3163](https://github.com/KirkDiggler/rpg-toolkit/issues/3163)).

## Shape

```mermaid
flowchart LR
  F[Feature on the sheet<br/>cunning_action] -->|describes| O1[Option: dash<br/>price: bonus, grants movement]
  F -->|describes| O2[Option: disengage<br/>price: bonus, gives disengaging]
  F -->|describes| O3[Option: hide<br/>price: bonus, runs a check]
  O1 & O2 & O3 -->|one row each, same feature ref| M[Turn menu]
  M -->|use: feature ref + option| S[Session charges the option's price<br/>and runs its effect]
```

One feature, several described options. The menu shows a row per option under
the one feature. Using it names the feature and the option. A feature with one
option is the case that exists today, unchanged.

## Approaches

1. **A feature describes its options.** `Described` answers with a list of
   named definitions. The row selector already carries a variant
   (`session/activations.go`), so the option rides there. One ref, one sheet
   entry, as many rows as options. Recommended.
2. **One feature per option.** `cunning_action_dash`, `cunning_action_disengage`
   as separate refs and sheet entries. Needs no new word. The sheet then shows
   three features where the rule names one, and Channel Divinity's options,
   which arrive from two sources, have no home.
3. **A status holds the options as offers, and the menu learns to ask statuses.**
   Closest to "powered by the offer and status". It makes every held status a
   possible button, which is a much wider change than a choice, and nothing
   else asks for it yet.

## Order

1. The choice (approach 1). Repairs Step of the Wind's unreachable Disengage/Dash
   split in the same move.
2. The movement price. Makes Dash sayable, for both features.
3. Cunning Action with Dash and Disengage, and the rogue's level 2 row.
4. The described check, then Hide joins.

Not accepted: a Disengage-only Cunning Action under its own name, renamed
later.

## Ruling

R21: approach 1 is the shape. KirkDiggler, 30 December 2026.
