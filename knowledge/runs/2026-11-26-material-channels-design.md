# Run — 2026-11-26 — Courtyard S7 material-channel design

Slice [rpg-project#1192](https://github.com/KirkDiggler/rpg-project/issues/1192) of [Courtyard#867](https://github.com/KirkDiggler/rpg-project/issues/867).

## Shipped

- Design, walkthrough and checked implementation plan published; product implementation and release are not complete — [Project#1189](https://github.com/KirkDiggler/rpg-project/pull/1189).

## Decided

- KirkDiggler selected existing authored-map controls before replacement maps/per-side looks and approved keeping source-zero emission fixed, 2026-11-26 — [agreement](https://github.com/KirkDiggler/rpg-project/pull/1189#issuecomment-7185560714).
- Shared arithmetic preserves the existing NPC material owner rather than introducing a second clone/replacement writer — [plan](https://github.com/KirkDiggler/rpg-project/blob/design/material-channels/ideas/material-channels/plan.md#plan-check-dispositions-and-explicit-exclusions).

## Found

- Published world metadata has26 normal-bearing GLBs and one emissive-bearing GLB whose emission factors are zero; source-image presence is not editable-channel eligibility — [design case file](https://github.com/KirkDiggler/rpg-project/pull/1189).
- An NPC appearance resolves standing and downed GLBs, so a channel target needs verified representation-specific selectors under one logical identity — [contract](https://github.com/KirkDiggler/rpg-project/blob/design/material-channels/ideas/material-channels/design.md#law).

## Mistaken

- A first draft could have treated one NPC appearance ref as one GLB; the author check caught the omitted representation contract before implementation and the design now requires both bindings — [design case file](https://github.com/KirkDiggler/rpg-project/pull/1189).

## 2026-11-28 — courtyard wall early view

**Question:** Can the completed controls move courtyard population forward without making lantern promotion the next milestone?

**Evidence:** Kirk redirected the work toward filling the courtyard, walls first, and confirmed that selecting a brick style should carry its matching normal map. The existing wall-only candidate runs on isolated Web3198/API8138 at Web7c822c5b/API f8369513. Two plain front courtyard walls in a reference-copy castle use the published Castle Wall01; the personal castle file was not supplied or changed.88 focused tests,14 provider checks and13 browser checks pass; a fresh browser imports the real Studio download with zero engine refusals/page crashes. Five looks carry matching color/normal images; normal modes/history preserve geometry bytes, trim and the second placement — [private evidence](https://github.com/KirkDiggler/rpg-game-assets/tree/feat/material-channels/evidence/material-channels/courtyard-walls).

**Interpretation:** Lantern preparation was useful capability proof but was becoming a delivery detour. Its promotion is parked, not a courtyard prerequisite. A first scratch copy used PyYAML and changed authored `on` keys to boolean keys; engine refusal exposed the mistake. Byte-preserving targeted edits corrected preparation without changing product code. A probe's allocation-ID assertion was also too strong for intentionally recreated fitted geometry; actual position/normal/index hashes are the correct invariant. Inline screenshots were omitted by the image reader, so numeric browser checks are not visual acceptance.

**Next:** Operator early look at <http://localhost:3198/_job_1192_courtyard.html>, then continue the courtyard work and the remaining acceptance/review gates on [1192](https://github.com/KirkDiggler/rpg-project/issues/1192). No provider publication, merge or deployment is authorized by this preview.

## 2026-11-28 — after the accepted wall look

**Question:** Does the accepted wall behavior hold through real save and captured Play, rather than only native editing?

**Evidence:** Kirk reports "works great" — [accepted look](https://github.com/KirkDiggler/rpg-project/issues/1192#issuecomment-7245412926). At the same Web/API heads, a separate owned walk copy starts inside the courtyard. UI strength0.5 survives Save-copy, Play, fresh-browser resume and reload. Its saved source is then changed to2 through authoring; warm and cold-host resumes still render captured0.5, without fetching the source. Two separate player/browser identities also receive and render0.5 with matching normals — [private receipts](https://github.com/KirkDiggler/rpg-game-assets/tree/feat/material-channels/evidence/material-channels/courtyard-wall-walk).

**Interpretation:** The actual wall journey supports dimensionless captured intent and source independence. An initial probe waited for network-idle despite persistent gRPC streams and timed out after the Play UI had resumed; the corrected check waits for the actual control and material state. The first two-player setup omitted the required campaign ID; the existing Studio constant corrected the fixture. Neither needed product changes. This does not stand in for hidden-NPC/frame checks or the standing castle ingress walk.

**Next:** Courtyard population remains the goal; lantern promotion stays parked. Independent review and remaining feature/provider/release gates still apply. No merge permission was inferred from the accepted look.
