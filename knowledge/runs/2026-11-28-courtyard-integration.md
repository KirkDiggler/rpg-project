# Run — 2026-11-28 — Courtyard integration and remaining assets

## Shipped

- No feature PR or asset release merged; current-base catch-up checkpoints are pushed on the existing draft branches, and21 requested asset inputs are accounted for — [integration plan](../../ideas/material-channels/integration-assets.md).

## Decided

- Execute catch-up → exact remaining-asset preparation → integrated verification/independent review → dependency-order merge because Kirk approved that sequence; the deliverable is assets available to place, not layout, and source/review gates still apply — [parent867](https://github.com/KirkDiggler/rpg-project/issues/867).
- Retain current upstream rules0.254.0/resolution0.88.0/SDK294 and use normal Go tooling for pushed feature-provider pins, because catch-up must not revive older behavior or invent versions — [Session2623](https://github.com/KirkDiggler/rpg-toolkit/pull/2623).
- Preserve the original28-row Lab queue and operator browser state; request the genuine Ready-provider export rather than manufacture human decisions, because eligibility and visual/calibration approval are different facts — [source selection870](https://github.com/KirkDiggler/rpg-project/issues/870).

## Found

- Assets b5d7f5e includes main053ee88; Encounter57e98136 and Session3a33c1cf include mainf6c51605; API48f38183 includes devcf7c60e6; Web7c822c5b already includes the fetched dev base. All showed zero commits behind those fetched bases — [plan](../../ideas/material-channels/integration-assets.md).
- 44 Assets capability/catalog/publication checks pass; Encounter and Session full tests/race/lint pass, and the full API ci-check passes, including a post-commit task-done run. Web code/pins are unchanged, so its existing exact-head full gate is retained rather than claimed as a new run — [slice1192](https://github.com/KirkDiggler/rpg-project/issues/1192).
- Normal Go pins resolve Encounter `v0.267.1-0.20261128222854-57e981363714` and Session `v0.225.1-0.20261128224707-3a33c1cfa968`; no replacement directives or hand tags — [API1299](https://github.com/KirkDiggler/rpg-api/pull/1299).
-20 exact Kingdom source-cache GLBs and all20 Lab copies match trusted manifests; a fresh browser loads every requested row without page errors. The prepared lantern matches its204348-byte verified runtime. No Ready export was found in checked Downloads/release locations, and no workspace registration exists — [private input checkpoint](https://github.com/KirkDiggler/rpg-game-assets/tree/feat/material-channels/evidence/material-channels/remaining-assets).

## Mistaken

- A whitespace check against the feature's old first parent included upstream's verbatim CRLF Unreal logs and failed. The incoming logs are exact; checking the actual PR delta against incoming main passes. No unrelated evidence was reformatted and no hook/check configuration changed — [Assets352](https://github.com/KirkDiggler/rpg-game-assets/pull/352).
- An immediate short-SHA Go query failed to resolve the nested Encounter module; the pushed full SHA and its module file were verified, then normal Go resolution returned the genuine nested-module version. The failed query remains in the log rather than being relabeled success — [Session2623](https://github.com/KirkDiggler/rpg-toolkit/pull/2623).
- Session/API conflict resolution was limited to generated dependency files and overlapping scoped-error/listener cleanup in the opt-in Unreal test helper; newer upstream StoryService coverage was retained, with no test assertions or timeouts changed — [API1299](https://github.com/KirkDiggler/rpg-api/pull/1299).
