# Run — 2026-11-29 — material-channel review and partial release

## Shipped

- The private provider merged with 23 new placeable assets and verified channel bindings as `ee53b7b` — [Assets352](https://github.com/KirkDiggler/rpg-game-assets/pull/352).
- Encounter merged as `d10e3611`; CI published its genuine `v0.274.0` tag — [Encounter2618](https://github.com/KirkDiggler/rpg-toolkit/pull/2618).
- Session merged as `ee122d6b` and CI published `v0.233.0`; its five owned Toolkit worktrees and two local branches were archived/verified and removed at Kirk's request. Other worktrees and remote branches remain — [finalization record](https://github.com/KirkDiggler/rpg-toolkit/pull/2623#issuecomment-7263134493).
- API and Web remain unmerged because the official Go proxy/checksum service cannot yet verify the new Session tag; no checksum bypass or operator deployment occurred — [API handoff](https://github.com/KirkDiggler/rpg-api/pull/1299#issuecomment-7263134737).

## Decided

- Use one bounded independent read-only review of saved values and asset integrity because the operator accepted the visuals and wanted less review overhead; reuse recorded gates and browser evidence rather than rerun them for a new reviewer — [published scope and verdict](https://github.com/KirkDiggler/rpg-game-assets/pull/352#pullrequestreview-6104584170).
- Keep the existing malformed-present transport and shell-level refusal behavior because no broken current path was found; both Minor observations have explicit deferred dispositions and named coverage/playtest owners — [API thread](https://github.com/KirkDiggler/rpg-api/pull/1299#discussion_r4732971265), [Web review](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1503#pullrequestreview-6104587717).
- Preserve newer upstream code and genuine generated dependency pins through normal merges because a release must not erase another lane's work — [integration plan](../../ideas/material-channels/integration-assets.md).
- Initially stop at the red Session gate because the consumer failure needed diagnosis, not a version downgrade or relaxed assertions — [Toolkit2664](https://github.com/KirkDiggler/rpg-toolkit/issues/2664).
- Finish the owned Session integration because Kirk requested finalization and cleanup: follow the already-ruled immediate timing, correct the simultaneous-group fixture and keep strict ordering checks — [plan](https://github.com/KirkDiggler/rpg-toolkit/issues/2664#issuecomment-7262614231).

## Found

- The independent review found no Critical or Important defect in its bounded scope. It traced saved values and compared old catalog rows, additions, hashes and receipts; it did not recertify artwork or production readiness — [Encounter verdict](https://github.com/KirkDiggler/rpg-toolkit/pull/2618#pullrequestreview-6104584309), [Session verdict](https://github.com/KirkDiggler/rpg-toolkit/pull/2623#pullrequestreview-6104584463).
- Provider checks and complete Encounter tests/race/lint passed after catch-up, with Encounter remote CI green. Web `deca299f` adopted merged provider pins and SDK295 and passed full local CI: 11945 tests, 31 skipped — [Web1503](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1503).
- Four Session state-status tests fail with Encounter v0.274.0. An unchanged upstream Session reproduces the same failures using pre-channel v0.273.0; restoring its original v0.272.0 makes the same focused suites pass. The discriminator is the newly published immediate-sighting behavior, including a multi-recipient ordering discrepancy — [reproduction and control](https://github.com/KirkDiggler/rpg-toolkit/issues/2664).

## Mistaken

- The review-publication helper expected modern line coordinates from the review-comments list endpoint. That endpoint omitted them; fetching each comment's canonical URL supplied its actual path/line. Idempotent recovery reused already-published reviews and verified anchors without duplicating reviews — [API review](https://github.com/KirkDiggler/rpg-api/pull/1299#pullrequestreview-6104584601).
- The initial report suspected a production grouping regression. The test setup now caused separate givings, so it no longer exercised the claimed group. Correcting that setup passes with unchanged production code; exact shared ticks, state entries and both relocations before fade remain checked. A deliberate per-recipient mutant fails those checks — [correction and full gates](https://github.com/KirkDiggler/rpg-toolkit/issues/2664#issuecomment-7262925877).
