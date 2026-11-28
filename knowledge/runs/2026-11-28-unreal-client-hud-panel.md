# Run — 2026-11-28 — Unreal client S6 HUD and control panel

Slice [rpg-project#1297](https://github.com/KirkDiggler/rpg-project/issues/1297) of [rpg-project#1237](https://github.com/KirkDiggler/rpg-project/issues/1237). Client base `f504524`; validated head `31d4f67426ae79413cbeffbb2fb7c1adeb95e9d2`; fixture `40da1fc3`; store `053ee88`. Pending independent review and operator play; not merged.

## Shipped

- Opened the client PR with the four-level eased camera, player-controlled yaw, engine-owned shadows, Slate panel, and frame gates both with and without the store — [client PR #9](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/9).

## Decided

- Use one commit slot: Wait on the world clock and End Turn on the turn clock, with no key ending a turn — [R17–R18](https://github.com/KirkDiggler/rpg-project/blob/9e8a89b/ideas/unreal-client/interaction.md#rulings).
- Offer Wait unconditionally in free roam; show the engine's refusal as returned, and keep unsupported Afford rows in developer diagnostics only — [open items](https://github.com/KirkDiggler/rpg-project/blob/9e8a89b/ideas/unreal-client/interaction.md#open).
- Clear a shadow only on gain or an engine sighting without position, not on a layout delta — [presence ruling](https://github.com/KirkDiggler/rpg-project/issues/1297#issuecomment-7244790707).

## Found

- 21 serverless registrations and one fixture-only registration grew the suite to 46/54; both suites were green both ways, as were all four scenarios and the castle camera, shadow, Wait and panel lines — [gate receipt](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/9).
- The pinned world-clock view returned pedlar standing but no self standing, and Afford returned Activate and Speak offers without S6 interactions — [follow-up law](https://github.com/KirkDiggler/rpg-project/pull/1300).

## Mistaken

- The first panel log used Slate layout coordinates rather than screenshot pixels, and the fixed frame's floor samples fell outside follow framing. Log window-pixel geometry and sample onscreen floor — [camera/frame commit](https://github.com/KirkDiggler/rpg-dnd5e-unreal/commit/35b9ce1).
- The fallback shadow nearly matched the floor when the swatch was passed as linear colour. Convert the display swatch to linear before setting the material parameter; compare the corrected picture with the logged footprint — [fallback shot fix](https://github.com/KirkDiggler/rpg-dnd5e-unreal/commit/31d4f67).
