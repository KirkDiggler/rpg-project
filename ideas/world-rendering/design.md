# World rendering

## Shape

```mermaid
flowchart TD
  A[Studio document] --> S[Studio presentation]
  P[Player-visible presentation] --> G[Play presentation]
  S --> L[Layout ground and overlays]
  S --> R[3D rendering per view]
  G --> R
  R --> B[Static ground, structures and props]
  R --> D[Moving objects and effects]
  B --> V[View]
  D --> V
  S --> E[Editor previews and handles]
  E --> V
  V -->|pick by stable identity| S
  V -->|permitted target| G
```

## Law

- Rendering begins with the presentation available to a view. Studio and play share rendering techniques, not access to each other's data, interaction policies or live scene state.
- The document owns authored identities and transforms. Render geometry, texture caches, spatial indices and pick mappings are disposable. No batch, instance slot or cache key is a saved identity.
- An edit updates affected render data and its dependents. Moving the camera changes the view without reconstructing the authored world. Room boundaries do not constrain the camera.
- A visible object retains its appearance, selection semantics and independent editability regardless of how it draws. Preview and cancellation leave committed state untouched. Undo remains a document operation.
- Play draws and picks only permitted content. Removal and visibility loss invalidate stale visual and picking state together.
- Ground appearance is independent of tactical authority. A rendering optimization preserves texture placement, paint boundaries, planning overlays and hit testing without imposing a hex-shaped primitive on every future material.
- A doorway interrupts geometry, not the alignment of the wall finish. The same point on an unchanged face retains its pattern scale, orientation and offset when an opening moves. Batching preserves attached details, independent door motion and picking.
- An unchanged, settled view has no need to redraw static content continuously. Motion, animation, effects, edits and resource readiness remain visible without a second input.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | Rendering after data availability; loading and data movement separate | KirkDiggler | 2026-12-14 |
| R2 | settled | Large-world rendering across Studio and play without sacrificing authoring fidelity | KirkDiggler | 2026-12-14 |
| R3 | deferred-until-rendering-foundation | New ground authoring tools and materials | KirkDiggler | 2026-12-14 |
| R4 | open | Spatial granularity, batching, material reuse and frame scheduling | — | — |
| R4a | settled | Studio batches compatible rigid bodies per wall after fitting, in local coordinates; independent doors and unsupported parts keep their own draws | KirkDiggler | 2026-12-15 |
| R4b | open | Camera depth precision across overview and close work | — | — |
| R5 | open | Representative workloads, hardware and performance thresholds | — | — |

## Open

- R4: Which resources are safe to share, what is the smallest useful update unit for each layer, and how does each view retire stale resources? Which content needs continuous frames?
- R4: What additional evidence and lifetime rules does play require before adopting the [Studio wall approach](README.md#walk-a-doorway-through-a-wall-batch) for permitted and remembered stretches?
- R4b: What depth policy preserves nearby objects and distant overlays across supported devices without slowing navigation?
- R5: Which measured frame-time, edit-latency, idle and memory budgets hold for the furnished keep and for stress fixtures? What constitutes visual parity for each view?
