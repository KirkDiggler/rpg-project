# From a cast role to a person at the table

[World Cast #1871](https://github.com/KirkDiggler/rpg-project/issues/1871) · [Design](design.md) · [Brainstorm](brainstorm.md) · [Visual library](../README.md)

The author builds people from published looks, rules, lines and reusable behaviours. The proposed Cast editor brings those choices together. It does not replace the rules engine or make the private Motion Lab a dependency of Studio.

## Component shape

```mermaid
flowchart TB
  subgraph Web Studio
    Library[Asset Library] --> Edit[Cast editor]
    Cast[StudioCast] --> Edit
    Inspector[StudioArrangePanel] --> Edit
    Edit --> Members[Site roles and members]
    Members --> Palette[StudioCreaturePalette]
    Palette -->|place with chosen look| Site[RoomDraftDocument]
    Members -->|explicit assignments| Site
    Site -->|select actor| Inspector
  end
  subgraph Toolkit
    Site --> Compile[dungeonspec]
    Compile --> Composer[behaviour composer]
    Compile --> Speech[conversation carriers]
    Compile -->|read-back| Edit
  end
```

## Ownership and contracts

| Owner | Input → output | Boundary |
|---|---|---|
| Studio Cast editor | Role membership, curated looks and explicit assignments → authored choices | A role needs identity independent of the rulebook `ref`. The current `CastMember` groups by that ref; adding more recipes to `scene.creaturePalette` alone does not create distinct roles. |
| Published appearance catalog | `GeneratedNpcAppearance` and supported choices → exact `appearanceRef` | A family is a source of looks, not the author’s collection. Missing explicit choices need a visible explanation, not a replacement body. |
| Studio placement | A specific member or role selection plus a map cell → actor declaration and bindings | The actor ID survives a rename or costume change. A shuffled look must not change either actor’s assignments. |
| Conversations | Shared `conversations` lines, carrier `use` and personal lines → speech available to a speaker | The engine identifies carriers. Editing one greeting must not fork or overwrite an entire shared conversation. |
| Behaviour authoring | Shared definitions and individual choices → ordered `behaviors` bindings with actor-local attachment IDs | A row bundle is not a machine attachment. The editor must distinguish a missing list from an explicit empty list. |
| Toolkit compiler and composer | Bindings, recipe inputs, actor state and events → independent machine progress and action selection | Reject duplicate local attachment IDs and ambiguous physical state authority. Studio must not rerun the decision to explain it. |

## Walk one thing through

At the keep’s [Lady’s Favor table](../../keep-dungeon/design.md#mess-hall-and-ladys-favor), choose a noble, guard and merchant. Leave seats for players. Pick the merchant’s look from the site collection. A choice such as `dnd5e:npcs:village:male-01-style-03-b` becomes the placement’s `appearanceRef`, not the key for the person. Give this merchant a name, an individual greeting and assassin rules. A second merchant keeps the shared greeting and ordinary rules. Shuffle the merchant’s look and reopen the site. The name, rules, greeting and behaviour assignments still belong to the same actor (C2, C4, C5, C7).

Assign Duty to two guards. Put Leadership before Duty on just one. Both reference the same Duty definition; editing its steps changes both guards’ instructions for the next run. Removing Leadership from the first guard leaves Duty on both. Changing either guard’s role does not rebuild the list. In the QA castle, use the posted gate guard as the harder check: adding leadership must not transfer control of the doorway from the post routine. Where state-bound permissions need a source, `behaviorState` names one attachment. Another guard can run the same duty definition with independent progress (C8).

When relevant intel lands, the composer previews the machines. On an action opportunity the first requesting attachment in priority order gets the selection. Data-only transitions can commit alongside it. If its table has no eligible row, the next machine does not get a second draw. Adding leadership therefore needs an intentional position, not merely another checkbox.

At the next seat, give Nobles an arms-folded idle. Collect one look with no idle choice and another with a drinking idle. The first uses folded arms and the second drinks. Override just one seated noble’s idle; the other noble and both stored looks stay unchanged. A drinking animation spends no item and changes no intel (C9).

The placement’s `defaultActivityRef` can express the resolved activity, but it cannot by itself tell Studio where that choice came from. A list of exact body refs alone cannot distinguish two versions of the same outfit with different idles. Keep the editor’s saved look separate from the published appearance reference. Studio tracks the source separately from the resolved idle. Changing Nobles to Thoughtful shows how many people qualify. The author can update those people and the list together, or change the list alone. Two nobles can both have folded arms while only one qualifies: an explicit choice stays personal even when its value matches the default. An older placement without a source is never matched by costume or name (C10).

## The same choices as character creation

For a Village merchant, select the outfit and complexion, try a hairstyle, add a beard and change the hair color. Choosing bald keeps the beard. Choosing clean-shaven keeps the hair. Collect both versions in Nobles with different resting activities. Each portrait, preview, placement and observed character in play must show its own choices. Downing either person must not bring back the starting hairstyle (C11).

Reuse the player editor’s distinction between default, explicitly absent and a selected style. Share thumbnail and color controls where their inputs match. Player customization finds a profile by race and class; NPCs instead use the body’s published options. A player hairstyle is not evidence that it fits a Village head.

The provider supplies a body without permanent hair for composable looks, same-pack fitted parts and supported colors. The proposed catalog maps each complete appearance reference to a combination of shared resources. No model per permutation, no parsing names for parts and no private workshop URLs. The standing renderer needs a verified head binding, while the static downed model needs its own verified placement. The authored site and the observer’s roster still carry the opaque appearance reference under [NPC appearance R2–R6](../../npc-appearance-ref/design.md). Unsupported combinations are unavailable, not requests to draw a different person.

## Separations that look like one thing

| Question | Authority |
|---|---|
| Who belongs in the Merchant list? | The author’s role assignment, not `monsterRef`, costume or room. |
| What can a role draw next? | Its curated collection. A saved actor already has a concrete look. |
| Which behaviours run? | Materialized attachment list, with independent state per actor. |
| Which rows can a machine reuse? | Bundles expanded with `use` and `with` inside its decision tables. |
| What does a guard know? | Intel that reaches that actor, not the author’s omniscient view. |

## Approaches and trade-offs

| Approach | Benefit | Cost |
|---|---|---|
| Keep grouping by rules and shuffle one body’s palettes | Little editor work | Authors cannot distinguish two Commoner-based roles or curate across bodies. |
| Inherit lists from a cast role | One role edit changes many assignments | Authors must reason about overrides and conflicts when changing roles. |
| Assign reusable definitions explicitly | Authors see the actual list and can change one person without changing a role | Authors choose the order and must deliberately assign a new routine to each intended user. |

## Edges and changes

Cast roles do not supply behaviour. Existing sites have a separate engine rule: `behaviors` omitted uses the faction’s whole list; an explicit list replaces it, and `[]` clears it. Writing only Leadership for a guard whose faction supplies Duty loses Duty. Preserve omission on unrelated edits. To retain both explicitly, the list must name both and preserve the correct physical authority. A saved run retains its own materialized configuration and progress; editing the source site is not live mutation of that run.

New looks belong to the provider and catalog. New role collections and the scope of shuffle belong to Studio. New decision semantics belong to the toolkit. The open questions in [the design](design.md#open) separate those changes from a storage or migration commitment.

## Source map

| Concern | Source |
|---|---|
| Player controls and accessory requirements | `rpg-dnd5e-web/src/character/creation/components/HairStyleGrid.tsx`, `src/character/customization/hairCustomization.ts`, `src/components/hex-grid/skinnedAccessory.ts` |
| Role grouping, default family, shuffle | `rpg-dnd5e-web/src/concepts/world-building/cast.ts` — `defaultLookFamily`, `shuffleCastLooks` |
| Authoring surfaces | `rpg-dnd5e-web/src/concepts/encounter-studio/` — `StudioCast`, `StudioCreaturePalette`, `StudioArrangePanel`, `NpcLookPicker` |
| Shared speech and machine editing | Same directory — `StudioSharedLines`, `StudioInteractions`, `StudioBehaviours`, `MachineStateEdit` |
| Binding, replacement, body authority | `rpg-toolkit/rulebooks/dnd5e/encounter/dungeonspec/` — `behaviors.md`, `behaviors.go`, `bundles.go` |
| Selection and progress | `rpg-toolkit/mind/behavior/composer.go` — `Composer.Decide`, `Composer.Observe` |
