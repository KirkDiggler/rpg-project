# Rendering a furnished keep

[Story #1801](https://github.com/KirkDiggler/rpg-project/issues/1801) · [Design](design.md) · [Brainstorming](brainstorming.md)

The renderer makes a disposable picture of a world the caller can already show. It reuses the room presentation, ground resolver and model components. It does not own another copy of the document, a loader or a gameplay visibility policy. The diagram names the existing entry points where the proposed boundary fits.

## Component shape

```mermaid
flowchart LR
  subgraph Studio
    W[WorldBuildingConcept] --> V[WorldBuildingViewport]
    L[LayoutGroundOverlay] -->|resolve| T[groundTilesFromRegions]
    V --> F[WorkspaceFloorUnderlay]
    F -->|resolve| T
    V -->|selection intent| W
  end
  subgraph Play
    P[RoomSceneEnvironment]
    C[CapturedWallSurface]
    Y[SyntyHexFloor]
  end
  subgraph Shared visuals
    H[GroundFloor]
    M[WorldPropModel]
    S[StructuralWallSurfacePieces]
  end
  F --> H
  Y --> H
  V --> M
  P --> M
  C --> S
  V --> S
```

## Ownership and contracts

| Component | Owns | Input → output | Refuses |
|---|---|---|---|
| WorldBuildingConcept | Document transactions, selection and preview | Authored IDs and edit intent → preview or committed room | Never saves a GPU slot |
| WorldBuildingViewport | Studio camera, view and picks | Presented objects and pointer → selection IDs | Never substitutes render bounds for blocking |
| groundTilesFromRegions | Ground appearance resolution | RoomRegion collection → GroundTile collection | Does not decide walkability |
| LayoutGroundOverlay / WorkspaceFloorUnderlay | 2D and 3D representations of resolved ground | GroundTile coverage → SVG or scene surfaces | Neither representation defines the other's geometry |
| GroundFloor | Shared 3D surface construction | GroundTile collection → batches by material reference and memory state | Does not read Studio regions to fill in a player's unknown cells |
| RoomSceneEnvironment / CapturedWallSurface | Player-facing scene inputs | RoomScenePresentation or captured wall surface → permitted visuals | No lookup into the author's full draft |
| WorldPropModel / StructuralWallSurfacePieces | Model and finish presentation | WorldProp or wall pieces → drawable parts | No ownership of gameplay visibility, selection or Undo |

## Walk a table through Studio

A table has a `WorldProp.id`, an `assetRef` and a transform. Two tables can reference the same model. A renderer may reuse its geometry and draw compatible parts together, but the hit on a part still resolves to the particular table ID. A batch slot is valid only for the current mapping.

During a drag, the viewport shows the proposed transform once, including any supported decoration that follows the table. The old copy must not remain visible or pickable. Cancel restores the committed view. Release sends one edit to the document owner; Undo restores the prior transforms. The same exercise in the [QA castle](https://github.com/KirkDiggler/rpg-project/issues/639) checks the player-facing side: after a visibility change, an absent object cannot survive as a stale draw or target.

## Separations and costs

| Question | Authority | Trade-off |
|---|---|---|
| Which table is this? | Authored ID, not instance order | Renderer maintains a reverse mapping when batches change |
| Can the player see it? | Play presentation, not camera culling | Views need independent membership even with shared resources |
| Is this hex blocked? | Rules and declarations, not the floor texture | Editor maintains a distinct picking and planning layer |
| What changes when the camera moves? | View and visible draw set, not authored room membership | Renderer maintains bounds rather than baking one indivisible castle |

## What can share a draw?

Two wall faces can use the same stone texture and still need different parts of it. The texture coordinates (UVs) tell the renderer where each vertex lands on the stone pattern. Repeating one mesh exactly can restart the pattern at each joint. Keeping every fitted mesh and material separate can instead make the CPU submit the same work hundreds of times.

Under R4, a candidate renderer compares the finished parts, not just the source asset. Identical rigid parts can share geometry and vary their transforms. Faces with different texture coordinates can keep those coordinates in a combined mesh, at the cost of rebuilding that mesh when a finish changes. Both approaches need compatible shading, clipping and visibility. A swinging door still needs independent motion. The renderer can leave an unusual part on its existing path without denying the author that choice.

## Walk a doorway through a wall batch

The proposed unit of reuse is one wall in one view (R4a). `StructuralWallSurfacePieces` resolves spans and openings. `WorldAssetModel` fits each part and applies its finish charts and clipping. The renderer groups the resulting opaque, rigid parts **after** those steps. It does not fit a new wall across an opening.

1. Work in a local coordinate frame for the wall. Store the placement of that frame separately. Baking a distant world position into every vertex loses precision when the camera approaches the masonry.
2. Instance repeated geometry only when its vertex data and effective rendering state match. Otherwise, combine compatible fitted faces while keeping each vertex's existing texture coordinates, including the channels used by normal maps. A texture name or a material object reference alone cannot establish compatibility.
3. Leave unsupported materials, selection guides, moving leaves and interactive features on their existing paths. Replacing a mesh does not suppress its child details. Preserve the owner's pick targets and the current fallback when a part is missing.
4. When the opening moves, use the same wall origin for the finish pattern on either side. Replace only affected visual groups, including any dependent finishes. Retire superseded buffers owned by the batch, never the shared source model. A stale completion cannot reintroduce an old opening. Undo uses the same path.
5. In play, build only from the current permitted stretches and their memory state. If permission shrinks, remove obsolete visuals and targets immediately, even if the replacement is not ready.

The renderer pays for extra buffers when merging faces. Limiting their lifetime to the wall lets an edit replace those buffers without rebuilding the keep. Replacing the fitted wall with a procedural surface instead would also require reproducing chart boundaries, caps, cut-outs and provider-specific details.

## Camera depth and scheduling

Two surfaces can be far enough apart to look correct up close yet compete for the same depth value in an overview. Check the original and candidate under the **same** camera settings. Changing the depth range changes the reference image too. A fixed near plane tuned for the whole keep can clip the wall beside the author. Treat depth policy as a view-wide choice, not a side effect of batching (R4b).

A still view and a moving camera test different things. Scheduling fewer frames saves idle work. It cannot make an expensive moving frame fit its time budget. Conversely, a cheaper frame is still wasted if nothing changes.

## Edges and likely changes

A missing model needs the existing fallback, not a silently missing prop. A late model must not resurrect a removed object. Shared geometry must outlive its last active consumer, but not accumulate on repeated site switches. R4 leaves the precise resource policy open.

A new selection handle belongs to the viewport. A different way to draw painted ground belongs to the corresponding surface consumer. A new editable inlay belongs to the separate ground-authoring discussion (R3), not to an optimization of `GroundTile`.

## Source map

Paths under `rpg-dnd5e-web/src/`:

| Concern | Entry points |
|---|---|
| Studio ownership | `concepts/world-building/WorldBuildingConcept.tsx`, `WorldBuildingViewport.tsx` |
| Ground | `concepts/encounter-studio/LayoutGroundOverlay.tsx`, `concepts/world-building/regionGroundTiles.ts`, `WorkspaceFloorUnderlay.tsx` |
| Structural and prop visuals | `concepts/world-building/StructuralWallVisual.tsx`, `StructuralWallSurfaces.tsx`, `WorldPropModel.tsx` |
| Shared 3D ground | `components/hex-grid/GroundFloor.tsx`, `groundGeometry.ts`, `SyntyHexFloor.tsx` |
| Fitted model parts | `components/hex-grid/WorldAssetModel.tsx`, `concepts/world-building/StructuralWallSections.tsx` |
| Play | `components/session/DungeonEnvironment.tsx`, `RoomSceneEnvironment.tsx`, `CapturedWallSurface.tsx`, `SessionCanvas.tsx` |
