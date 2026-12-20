# World cast: from a source body to a walking NPC

[Story #1871](https://github.com/KirkDiggler/rpg-project/issues/1871) · [Design and rulings](design.md) · [Operator playtest](https://github.com/KirkDiggler/rpg-project/issues/1872)

The Motion Lab lets a reviewer find a body by pack and inspect its motion alongside in-game playtesting (R6). The lab reuses the private checkpoint demo and the runtime provider. There is no second publisher and no separate movement-style system.

For the author’s side of the library, see [Site cast authoring](cast-authoring/README.md): [brainstorm](cast-authoring/brainstorm.md) and [design](cast-authoring/design.md). A body supplies a look; a cast member is the person who wears it.

## Component shape

```mermaid
flowchart TB
  subgraph rpg-game-assets
    R[Body and motion inventory] --> S[serve.py]
    A[Checkpoint manifest] --> S
    P[NPC manifest and activity profiles] --> S
    S -->|review metadata and allowed GLBs| L[Motion Lab]
    R --> V[Provider verification and promotion]
    L -. optional feedback .-> V
    V --> P
  end
  subgraph rpg-dnd5e-web
    P --> C[npcAppearanceCatalog]
    C --> F[StudioArrangeFields]
    F -->|placement choices| E[Encounter save and reload]
    E --> B[activityPlayback]
    C --> B
  end
```

## Ownership and contracts

| Component | Owns | Input → output | Refuses |
|---|---|---|---|
| Private inventory | Candidate identity and provenance | Archive, member and body name → roster row; animation archive, target and member → motion row | A filename group is not a playable activity. |
| Lab server | Local review projection | Roster row plus explicit runtime match → pack, body, availability, allowlisted file handles or reason; checkpoint manifest → demo models | No arbitrary filesystem paths, ZIP downloads or inferred rig matches. |
| Lab viewer | Selected preview and playback | Model handle plus embedded clips or a verified activity library → visible model and available controls | No previous model under a new label; no promotion by clicking play. |
| Asset provider | Binding, reviewed defaults and publication | Standing GLB, joint hierarchy, rest transforms, inverse binds and functional checks → playable appearance and activity metadata | No new compatibility from identical joint counts. |
| Studio and encounter storage | Individual placement intent | Catalog choices → appearance ref, optional resting `defaultActivityRef` and optional walk ref → saved placement | No GLB paths or changes to monster rules. |
| Playback | Visible motion | Placement refs, `NpcActivityProfile` and travel state → sequenced clips | No pathfinding or gameplay speed decisions. |

## Walk one thing through

Find **Prisoner 02** under Goblin War Camp. The provider identifies the published look through `dnd5e:npcs:goblin:prisoner-02`. The roster retains its pack and source body even if an exporter renames the file. The checkpoint demo also offers Prisoner 02; its embedded stance tour demonstrates sequencing, not the content of every published GLB.

In the runtime preview, play the selected body's own idle, walk and return to idle. A shared stance needs the selected appearance's profile binding. In Studio, place the same look twice. Give only the first a different supported walk. After save and reload the two placements share a look but the first carries a walk choice. Its exit finishes before travel and its resting choice survives the walk. Resetting the walk removes that choice only (R4–R5).

## Separations that look like one thing

| Question | Authority |
|---|---|
| Do we own the source? | Inventory, including the pack version |
| Can this file play now? | Loaded GLB and verified clip bindings |
| Does Studio offer the look? | Generated appearance catalog |
| Which motion is natural, and which did the author choose? | Appearance default versus placement override |

A shared pack name cannot tell a human prisoner how to walk. A checkpoint and a published model with the same label may contain different clips.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| Extend the private lab incrementally | Reviewers compare previews with published looks | Assets maintain the inventory-to-provider mapping | Manual imports pack by pack; rebuilding the animation system first |
| Keep unsupported rows visible | Missing bodies stay countable | Reviewers see some entries without a preview | Hide everything that cannot load |
| Independent placement choices | Authors can change gait without losing a stance | Consumers retain two optional choices | One style preset replacing both |

## Edges

A source-only body has no preview until converted. A missing file, failed load or ambiguous mapping leaves the row inspectable and playback disabled. An embedded-only body can demonstrate its own motion without borrowing the checkpoint's tours. A new selection supersedes an unfinished load. Existing demo controls remain available in the checkpoint view (R2–R3).

## Where a change lands

A renamed body changes the private mapping. A new shared stance goes through provider verification. A new author choice affects placement storage and playback, not the source roster.

## Source map

| Concern | Path |
|---|---|
| Private inventory | `rpg-game-assets/docs/world-cast/{bodies,motions}.csv` |
| Checkpoint and lab | `rpg-game-assets/library/animation-donors/npc-activities-v1/manifest.json`, `tools/npc-motion-lab/{serve.py,config.js,app.js,sequencer.mjs}` |
| Published bodies and binding checks | `rpg-game-assets/harness/models/synty/npcs/manifest.json`, `scripts/npc_activity_profile.py` (`rig_facts`, `require_same_binding`) |
| Catalog and authoring | `rpg-dnd5e-web/src/generated/npcAppearanceCatalog.ts`, `src/concepts/encounter-studio/StudioArrangeFields.tsx` |
| Presentation | `rpg-dnd5e-web/src/npc-activities/{activityProfile,activityPlayback,activitySequencer}.ts` |
