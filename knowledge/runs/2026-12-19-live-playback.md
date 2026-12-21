# Run — 2026-12-19 — Live playback design

[Playback director #1378](https://github.com/KirkDiggler/rpg-project/issues/1378). Base: `rpg-project` `main` at [3bff848](https://github.com/KirkDiggler/rpg-project/commit/3bff84887ba16b770edea5e24d9ca9820fb5f39f).

## Shipped

- Design and walkthrough for the live buffer, illustrated with a corner walk and a lethal swing; no runtime changes — [walkthrough](../../ideas/live-playback/README.md).

## Decided

- KirkDiggler, 2026-12-19: the director writes ahead for renderers and a read-only inspector because a single queue stalls unrelated throws and separate timers cannot share one actual landing. Defer ownership of presented state until the web paths are traced — [R1–R6](../../ideas/live-playback/design.md#rulings).

## Found

- One observer's perception splits their walk while another observer receives one segment — [recipient fold test](https://github.com/KirkDiggler/rpg-toolkit/blob/c2d6d266/rulebooks/dnd5e/session/act_fold_internal_test.go#L312-L335).

## Mistaken

- The initial sketch treated causality as something to reconstruct; the delivered act tag already links the origin and consequences, though it is not an individual cue identity — [Act envelope](https://github.com/KirkDiggler/rpg-api-protos/blob/aba36e4/dnd5e/api/session/v1alpha2/act.proto#L27-L69).
