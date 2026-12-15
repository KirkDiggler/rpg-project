# Run — 2026-12-14 — World rendering

[Rendering story #1801](https://github.com/KirkDiggler/rpg-project/issues/1801)

## Shipped

- [Brainstorming, design and walkthrough](../../ideas/world-rendering/README.md) for the rendering discussion. No runtime changes.

## Decided

- KirkDiggler scoped the work to rendering after data availability and put richer ground authoring after the foundation. See [R1–R3](../../ideas/world-rendering/design.md#rulings).

## Found

- Isolating painted Layout coverage and repeated 3D wall bodies exposed different costs. The [diagnostic comparisons](https://github.com/KirkDiggler/rpg-project/issues/1801) are not pinned release budgets.

## Mistaken

- The plain keep does not exercise the textured Layout bottleneck. Restoring the gatehouse export's material layer brought the long frames back — [#1801](https://github.com/KirkDiggler/rpg-project/issues/1801).
