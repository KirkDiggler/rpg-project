# Walkthrough — the asset pipeline

The understanding of [design.md](design.md): how a pack becomes content in both
clients. It cites rulings by ID; the law lives there.

## What this is

Four owners divide one journey. game-dev **ingests** a pack once into an ignored
source tree. rpg-game-assets **declares** what the pack becomes — a recipe per
pack, kinds inside it — and **transforms** it with a handful of shared scripts
into two runtime roots and one catalog. The web **syncs** its root with pins and
generates its catalogs from the store's; the Unreal client **mounts** its root
and reads its manifest, generated from the same catalog. It reuses the ingest,
the Blender pipeline and the Kingdom promotion that exist, and introduces no
second catalog and no per-pack script.

## Component shape

```mermaid
flowchart LR
  I["ingest-assets.sh (game-dev)"] -->|assets/synty/<slug>| RP["recipes/<pack>.yaml (store)"]
  RP --> TX["transforms (store scripts)"]
  TX -->|web root| WR["harness/models/synty/"]
  TX -->|client root| UR["unreal/RpgGameAssets/Content/ (synced)"]
  RP --> CG["catalog generator (store)"]
  TX --> CG
  CG --> CAT["harness/catalogs/<pack>.json"]
  CAT -->|pinned sync + TS catalogs| WEB["sync-game-assets.sh + generate-*.mjs (web)"]
  CAT -->|manifest| MAN["RpgGameAssetsManifest.json (store, committed)"]
  MAN --> MNT["mount-content.sh (client)"]
```

## Ownership and contracts

| Component | Owns | Input → output |
|---|---|---|
| `scripts/ingest-assets.sh` (game-dev) | the source tree | a zip on the shelf → `assets/synty/<slug>/` extracted, FBX converted only where no export exists |
| `recipes/<pack>.yaml` (store) | what a pack becomes | the pack's kinds, inputs by pattern, transforms per consumer |
| the transforms (store) | how a kind is produced | inputs → outputs in each root; a native copy, an FBX→GLB, the checkpoints, sprites→textures |
| the catalog generator (store) | the contract | recipes + outputs → `harness/catalogs/<pack>.json`, every consumer's key per entry |
| `sync-game-assets.sh` + `generate-*.mjs` (web) | the web's copy | the store's roots and catalog → `public/models/synty/` and TS catalogs, pinned |
| `mount-content.sh` (client) | the client's copy | the client root → `Content/` link; the manifest is read by the play module |

**Refusals.** The ingest never promotes. A recipe never contains code. A
transform never decides what a pack contains. The catalog generator never reads
a consumer's output. A consumer never generates a catalog for another. The
client never edits the manifest.

## Walk one thing through

The Fantasy Warrior HUD. The shelf has its sprite pack and its Unreal export;
the ingest extracts the export natively into `assets/synty/interface-fantasy-warrior-hud-unreal-5-3/`.
The recipe names one kind, `ui`, with the export's `Content/…/Textures` as the
client input and the sprite pack's PNGs as the web's; the client transform is a
native copy into `unreal/RpgGameAssets/Content/…`, the web's a copy into
`harness/models/synty/ui/…`. The catalog generator writes one entry per sprite
and texture: the web's path and hash, the client's content path. The client's
manifest generator derives its slot manifest from it; the panel's skin step
binds slots to widgets. Nothing is typed by hand after the recipe.

## Separations that look like one thing

| Query | Source of truth |
|---|---|
| what a pack contains | the recipe's inputs |
| what was produced | the catalog |
| what the web shows | the web's synced root and its generated catalogs |
| what the client shows | the mounted root and the manifest |
| which rows the panel offers | the engine's `Afford` — never the skin, never the recipe |

An implementation that merges *what was produced* with *what a consumer shows*
lets a client invent an entry. One that merges *the panel's rows* with *the
skin* shows buttons the engine does not afford.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| declared recipes (R1) | a new pack is a YAML entry | a recipe schema to design and version | per-pack scripts |
| one catalog in the store (R2) | one truth for both clients; no inversions | the web's generators change their input | the web's catalog as the source |
| light committed, heavy synced (R3) | small diffs, reproducible trees | a sync step per consumer | everything committed |
| the export first (R4) | native fidelity, no conversion | a pack without an export takes the fallback | always converting |

## Edges

- Licensed bytes never leave the private store or the ignored trees.
- The characters kind's client side is open (design, Open).
- Animation has no recipe yet.

## Where a change lands

- *A new pack:* a recipe file; the transforms and the catalog generator are not
  touched.
- *A new kind:* one transform and one section in the recipe schema.
- *A new consumer key in the catalog:* the generator and that consumer's
  generator; no other consumer changes.

## Source map

| Concern | Where |
|---|---|
| ingest | `game-dev/scripts/ingest-assets.sh` |
| recipes, transforms, catalog | `rpg-game-assets/recipes/`, `rpg-game-assets/scripts/` |
| the web's copy | `rpg-dnd5e-web/scripts/sync-game-assets.sh`, `generate-*-catalog.mjs` |
| the client's copy | `rpg-dnd5e-unreal/scripts/mount-content.sh`, `RpgManifest.cpp` |
