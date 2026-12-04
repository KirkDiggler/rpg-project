# Overview walls · current status

**State:** active

**Goal:** From the 3D overview, draw two joined walls, fit a static window and an attached door, and ship the verified slice to web `dev`.

**Now:** Web `7289d125` continues a corner-snapped start at the existing wall’s authored height; a free start uses catalog height. Red/green checks cover ghost, committed geometry, unchanged neighbor and explicit corner opt-out. Full local gate passed: format, lint, types, build, 12,058 tests passed and 31 skipped. [Web PR #1547](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1547) targets `dev`; not merged. All four hosted checks passed on `7289d125`: [lint/type check, tests and security audit](https://github.com/KirkDiggler/rpg-dnd5e-web/actions/runs/47245649571), and [preview deployment](https://github.com/KirkDiggler/rpg-dnd5e-web/actions/runs/47245649605). The [independent review](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1547#pullrequestreview-6181875229) marked that head MERGE-READY; all seven Minor threads have dispositions in [#1548](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1548). Branch protection required catching up with web `dev` before merge. The new head `7b6f22ec` incorporates `e0323ad1` without changing the reviewed wall implementation; the overlapping wall-controls test was split upstream.

**Camera check:** On the populated castle, six wheel inputs zoomed the orbit distance from 222.55 to 163.59. Opening Wall and selecting a body preserved it. Narrowing the canvas from 752 to 639 px by dragging the inspector sent the distance to 257.19. The fit effect treated an aspect change as a new workspace. A regression test failed before the fix and passed after. The earlier workshop-floor trace found no reset on either wall commit.

**Verified on :3048:** On `da2a984e`, the same 752 → 639 px inspector drag kept distance 163.59 and target `[0, 0.6, 0]`. After zooming again, adding a wall (24 → 25) kept distance 120.26 and the same target.

**Final browser walk:** On `7289d125` the two joined legs previewed and saved at 4.5, the freestanding leg at 3.75. The source wall stayed unchanged. Window = section, door = attached opening; Undo/Redo and a Layout YAML download/reimport preserved the walls. No page exceptions. [Evidence](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7398114528).

**Next:** Verify local and hosted gates on catch-up head 7b6f22ec, record the focused head verdict, then merge PR #1547 into dev.

**Then:** Merge the approved web head into `dev` and retain the final feature snapshot on project `main`.

**Needed:** none

**Where:** Both repos use `feat/overview-walls`. [Slice and acceptance plan](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531) · [Studio design](../design.md) · [browser evidence at `b9f9d282`](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7388066417). Operator preview: `localhost:3048`.

Update this snapshot in place when the state or next owner changes. The branch history carries earlier snapshots.
