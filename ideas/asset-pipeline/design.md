# The asset pipeline

How a licensed pack becomes content in both clients with no hand work per pack.
Cross-repo law: game-dev's ingest, rpg-game-assets' recipes and catalog, and the
two consumers. Rulings are this design's own (R1–R6). The story is
[rpg-project#1331](https://github.com/KirkDiggler/rpg-project/issues/1331); the Unreal client's own laws —
[design.md](../unreal-client/design.md) R6, R10, R11 — stand beneath it.

## Shape

```mermaid
flowchart TD
  Z["~/Downloads/synty/<pack>.zip<br/>~/Downloads/synty/unreal/<pack>_Unreal_<ver>.zip"] -->|ingest (game-dev)<br/>extract · FBX→GLB only where no export| S["assets/synty/<slug>/ (ignored sources)"]
  S --> R["recipes/<pack>.yaml (rpg-game-assets)<br/>kinds · inputs · transforms per consumer"]
  R --> T["shared transforms<br/>native-copy · fbx→glb · checkpoints→glb · sprites→textures"]
  T --> W["harness/models/synty/  (web root)"]
  T --> U["unreal/RpgGameAssets/  (client root)"]
  R --> C["harness/catalogs/<pack>.json<br/>ONE catalog per pack, generated: every consumer's key"]
  C -->|generated| W2["web: TS catalogs + pinned sync"]
  C -->|generated| U2["client: RpgGameAssetsManifest.json + mount"]
  W --> WC["the web client"]
  U --> UC["the Unreal client"]
```

## Law

- A pack enters once: game-dev's ingest extracts it (and converts FBX to GLB only
  where no Unreal export exists) into the ignored source tree; nothing downstream
  reads `~/Downloads`.
- A recipe is data, declared per pack in the store, naming the pack's kinds, each
  kind's inputs by pattern, and its transforms per consumer. A new pack is a new
  recipe entry, never a new script.
- Transforms are code, shared across recipes, few: a native copy, an FBX→GLB
  conversion, the character checkpoints, a sprite-to-texture step.
- The store generates one catalog per pack from its recipes and their outputs;
  every entry carries every consumer's key. Both clients' generated artifacts —
  the web's TypeScript catalogs, the client's manifest — derive from that
  catalog; no consumer reads another consumer's output.
- The light is committed and the heavy is synced: catalogs, manifests and sprite
  images are tracked; native engine binaries and large converted files live in
  ignored, reproducible trees.
- The Unreal export is the source for native kinds; the FBX→GLB path is the
  fallback for a pack without one.
- A recipe run is reproducible from the extracted sources and writes its
  evidence beside its outputs: counts, hashes, and a frame per rendered asset.
- The panel renders the rows the engine affords — Say and the standard Activate
  rows today, whatever a class's features push down tomorrow — never a list of
  its own.

## Rulings

| ID | ruling | status | scope | ruled by | date |
|----|--------|--------|-------|----------|------|
| R1 | One recipe per asset kind, declared per pack in the store, over shared transforms — a new pack is an entry, not a script. | settled | asset-pipeline | KirkDiggler | 2026-11-29 |
| R2 | One catalog per pack, generated in the store, carrying every consumer's key; both clients generate their artifacts from it. | settled | asset-pipeline | KirkDiggler | 2026-11-29 |
| R3 | Commit the light, sync the heavy. | settled | asset-pipeline | KirkDiggler | 2026-11-29 |
| R4 | The Unreal export is the source for native kinds; FBX→GLB is the fallback. | settled | asset-pipeline | KirkDiggler | 2026-11-29 |
| R5 | The first proof is the HUD kind and the panel's functionality together: the Fantasy Warrior HUD to the client, Say and the standard Activate rows on the panel, every other feature row pushed down from the engine's `Afford`. | settled | asset-pipeline | KirkDiggler | 2026-11-29 |
| R6 | The ingest reads the shelf as it is: `~/Downloads/synty` and `~/Downloads/synty/unreal`. | settled | game-dev | KirkDiggler | 2026-11-29 |

## Open

- **Characters for the client.** The web's look is its Blender checkpoints; the
  client today wears Synty's native presets (the Unreal client's R11 keeps the
  modular kit its own story). Which the client shows for a class figure is that
  story's ruling; the catalog carries both keys meanwhile.
- **Animation** is a kind with no recipe yet.
- **Doors and the environment kind.** Clicking a door needs the door drawn; the
  environment kind's proof (the Kingdom's walls and floors) brings it.
- **Evidence per recipe run** — the frame oracle for a promoted asset — is
  settled by the first recipe that renders.
