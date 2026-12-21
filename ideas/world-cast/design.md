# World cast

## Shape

```mermaid
flowchart LR
  subgraph Private assets
    Inventory[Source bodies and motions] --> Lab[Motion Lab]
    Archive[Verified activity checkpoint] --> Lab
    Provider[Runtime appearances and profiles] --> Lab
    Inventory --> Review[Functional checks]
    Review -->|playable promotion| Provider
  end
  Provider --> Catalog[Generated web catalog]
  Catalog --> Studio[Studio placement]
  Studio -->|appearance and optional idle and walk refs| Saved[Authored encounter]
  Saved --> Playback[Visible NPC]
  Catalog --> Playback
```

## Law

- **R1.** Coverage counts distinct standalone world NPC and monster bodies by pack. Palettes, accessories, alternate exports and animation variants are not additional bodies. Animals and modular player assets are outside this roster.
- **R2.** The private Motion Lab distinguishes inventory, playable previews and published appearances. Missing or ambiguous matches remain visible with a reason. Preview does not publish, and licensed source files stay outside browser routes.
- **R3.** Each promoted body has a functional idle and walk. A shared motion requires compatible binding; pack, species, joint count and clip name alone confer no compatibility. The appearance supplies natural defaults independently of the other motions it supports.
- **R4.** A placement optionally overrides idle and walk independently. Each absent choice inherits its appearance default. Only supported choices are offered. An explicit unsupported choice is reported, never silently replaced. Saved choices survive reopening; existing placements need no edits.
- **R5.** The selected walk accompanies visible travel; the resting activity resumes after travel under the [NPC activity rules](../npc-activities/design.md). Neither choice changes rules, speed, route, another placement or the underlying appearance.

- **R6.** Discovered means inventoried, Playable means usable in Studio and play, and Polished adds visual review and refinement. During pre-playtest, load failures, broken rigs, severe deformation, missing baseline motion and licensing violations block promotion. Minor clipping, sliding, transitions, texture and equipment issues do not. The lab aids diagnosis; a lab review is not a prerequisite.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | World cast scope and coverage | KirkDiggler | 2026-12-18 |
| R2 | settled | Private preview and publication boundaries | KirkDiggler | 2026-12-18 |
| R3 | settled | Baseline motions, compatibility and defaults | KirkDiggler | 2026-12-18 |
| R4 | settled | Per-placement idle and walk | KirkDiggler | 2026-12-18 |
| R5 | settled | Presentation only | KirkDiggler | 2026-12-18 |
| R6 | settled | Playable before polish during pre-playtest | KirkDiggler | 2026-12-18 |

## Open

No outstanding product rulings. Unverified body and motion pairings remain review work, not approved defaults.
