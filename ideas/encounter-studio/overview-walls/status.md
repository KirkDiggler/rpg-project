# Overview walls · current status

**State:** active

**Goal:** From the 3D overview, draw two joined walls, fit a static window and an attached door, and ship the verified slice to web `dev`.

**Now:** Web `7289d125` continues a corner-snapped start at the existing wall’s authored height; a free start uses catalog height. Red/green checks cover ghost, committed geometry, unchanged neighbor and explicit corner opt-out. All six previous gate failures pass in a focused run: four assumed the old toggle state or no-op value; two free-coordinate cases now explicitly disable the interfering guides. No web PR yet.

**Camera check:** On the populated castle, six wheel inputs zoomed the orbit distance from 222.55 to 163.59. Opening Wall and selecting a body preserved it. Narrowing the canvas from 752 to 639 px by dragging the inspector sent the distance to 257.19. The fit effect treated an aspect change as a new workspace. A regression test failed before the fix and passed after. The earlier workshop-floor trace found no reset on either wall commit.

**Verified on :3048:** On `da2a984e`, the same 752 → 639 px inspector drag kept distance 163.59 and target `[0, 0.6, 0]`. After zooming again, adding a wall (24 → 25) kept distance 120.26 and the same target.

**Next:** Inspect the full web ci-check for 7289d125; resolve any remaining failures before review.

**Then:** Verify joined and freestanding heights in an isolated browser on the refreshed managed preview. Open the web PR, obtain independent review and green CI before merge.

**Needed:** none

**Where:** Both repos use `feat/overview-walls`. [Slice and acceptance plan](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531) · [Studio design](../design.md) · [browser evidence at `b9f9d282`](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7388066417). Operator preview: `localhost:3048`.

Update this snapshot in place when the state or next owner changes. The branch history carries earlier snapshots.
