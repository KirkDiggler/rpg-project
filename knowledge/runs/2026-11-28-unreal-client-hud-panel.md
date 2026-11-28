# Run — 2026-11-28 — Unreal client S6 HUD and control panel

Slice [rpg-project#1297](https://github.com/KirkDiggler/rpg-project/issues/1297) of [rpg-project#1237](https://github.com/KirkDiggler/rpg-project/issues/1237). Client base `f504524`; validated head `31d4f67426ae79413cbeffbb2fb7c1adeb95e9d2`; fixture `40da1fc3`; store `053ee88`. Pending independent review and operator play; not merged.

## Shipped

- The client PR — the four-level eased camera with the player's yaw, engine-owned shadows, the Slate panel with the Wait/End Turn slot, the controls, and frame gates both with and without the store — merged to rpg-dnd5e-unreal main `5e7a8ce` after one review round (merge-ready at the first head; three Minors and the operator's legibility finding fixed before merge: the dead `move` arm, keys bound instead of polled so the no-key-ends-a-turn test sees them, the shadow fixture given its cell, the panel at the viewport's scale) — [client PR #9](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/9), [the closure](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/9#pullrequestreview-6100141612).
- Played by the operator twice: *"functional although it looks really tiny and hard to interact with"*, then on the scaled panel *"so better. we have proven the functionality of running from the same backend as the web uses"* — his runs' logs under `~/Pictures/rpg-unreal-s6/play*/` (local, licensed) — [the first turn](https://github.com/KirkDiggler/rpg-project/issues/1297#issuecomment-7245429115).

## Decided

- Use one commit slot: Wait on the world clock and End Turn on the turn clock, with no key ending a turn — [R17–R18](https://github.com/KirkDiggler/rpg-project/blob/9e8a89b/ideas/unreal-client/interaction.md#rulings).
- Offer Wait unconditionally in free roam; show the engine's refusal as returned, and keep unsupported Afford rows in developer diagnostics only — [open items](https://github.com/KirkDiggler/rpg-project/blob/9e8a89b/ideas/unreal-client/interaction.md#open).
- Clear a shadow only on gain or an engine sighting without position, not on a layout delta — [presence ruling](https://github.com/KirkDiggler/rpg-project/issues/1297#issuecomment-7244790707).

## Found

- 21 serverless registrations and one fixture-only registration grew the suite to 46/54; both suites were green both ways, as were all four scenarios and the castle camera, shadow, Wait and panel lines — [gate receipt](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/9).
- The pinned world-clock view returned pedlar standing but no self standing, and Afford returned Activate and Speak offers without S6 interactions — [follow-up law](https://github.com/KirkDiggler/rpg-project/pull/1300).

## Mistaken

- The panel's grey buttons were Slate's defaults — a stand-in that unlocked the seam (model → buttons → `PressVerb`) and should not be polished; the look is content, the Fantasy Warrior HUD the web's came from, and the pipeline that brings it is the next story — [the operator's direction](https://github.com/KirkDiggler/rpg-project/issues/1237).
- The first panel log used Slate layout coordinates rather than screenshot pixels, and the fixed frame's floor samples fell outside follow framing. Log window-pixel geometry and sample onscreen floor — [camera/frame commit](https://github.com/KirkDiggler/rpg-dnd5e-unreal/commit/35b9ce1).
- The fallback shadow nearly matched the floor when the swatch was passed as linear colour. Convert the display swatch to linear before setting the material parameter; compare the corrected picture with the logged footprint — [fallback shot fix](https://github.com/KirkDiggler/rpg-dnd5e-unreal/commit/31d4f67).
