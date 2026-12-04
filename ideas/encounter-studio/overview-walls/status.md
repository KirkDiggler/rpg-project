# Overview walls · final status

**State:** done

**Goal:** From the 3D overview, draw joined walls, fit a static window and an attached door, and ship the verified slice to web `dev`.

**Now:** [Web PR #1547](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1547) merged into `dev` at [`a046271c`](https://github.com/KirkDiggler/rpg-dnd5e-web/commit/a046271c9a4e8033ff1681404771aaf1516ee731). [Slice #1531](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531) is closed. The managed Studio on `localhost:3048` (API `:8168`) was refreshed to the merge commit and verified in an isolated Chromium profile. No web release to `main`.

**Next:** None for this slice. [#1548](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1548) tracks the nonblocking review findings separately.

**Needed:** none

### What was verified

- Two joined Castle Wall 01 legs previewed and saved at their neighbor’s authored height of **4.5**; a free start used the catalog height of **3.75**. The original wall was unchanged. This inheritance is for corner-snapped starts in 3D, so a builder can extend an existing run without retyping its height.
- A fitted window added one section and zero openings. A doorway added an opening with an attached door. Undo/Redo, exiting back to Props, switching to Layout, and downloading/reimporting YAML preserved the authored structure. [Final-head walk evidence](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7398114528). The same walk passed on the merge commit with no page exceptions.
- On the populated castle, narrowing the canvas from 752 to 639 px had reset orbit distance from 163.59 to 257.19. After the fix, distance stayed at 163.59 and the target stayed at `[0, 0.6, 0]`. Adding a wall after zooming again preserved distance 120.26.
- Final catch-up head `7b6f22ec`: local `ci-check` passed format, lint, types, build and **12,227 tests (31 skipped)**. [Hosted CI](https://github.com/KirkDiggler/rpg-dnd5e-web/actions/runs/47248256552) and [preview deployment](https://github.com/KirkDiggler/rpg-dnd5e-web/actions/runs/47248256548) passed. [Independent review](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1547#pullrequestreview-6181875229) and [final-head verdict](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1547#pullrequestreview-6182015108).

[Design](design.md) · [Acceptance plan](plan.md) · [Studio design](../design.md).
