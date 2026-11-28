# Courtyard dressing implementation plan

> Execute directly with executing-plans. This is native content authoring using
> existing owners, not delegated implementation or a new asset capability.

**Goal:** Populate an editable copy of the accepted courtyard with shipped props,
keeping its routes, walls and encounter readable and intact.

**Operator correction:** assets must be available to place; authoring a courtyard
layout was not requested. Kirk says the demo looks good, but explicitly says
"we do not need to do the layout, we just want the assets placeable". Retain the
preview as an example only. Do not continue its layout/movement/fold-back work.
This pass ingested zero new models; it reused11 of the314 published world entries
(215 props,99 environment pieces). Focus returns to asset availability and missing
courtyard candidates, not composition approval.

Tasks1/2 produced a checked example at <http://localhost:3198/_job_1306_courtyard.html>:
22 placements, preserved prior facts,159 focused tests and browser checks. Those
facts remain evidence, not justification for continuing an unwanted deliverable.

**Architecture:** Existing catalog identities → `addProp` / `reconcileRoomDraft`
and explicit `seedDeclarations` → normal native YAML codec → real Studio import
and authoring validation. The renderer and engine retain their existing ownership.

**Tech stack:** Existing TypeScript authoring helpers, native YAML, Playwright,
Three measurements and ordinary authoring RPCs. No new dependencies.

**Spec/authority:** [story867](https://github.com/KirkDiggler/rpg-project/issues/867),
[slice1306](https://github.com/KirkDiggler/rpg-project/issues/1306), operator's
instruction to continue courtyard population after accepting the wall preview.
The arrangement below is the builder's first-pass composition for inspection,
not a reconstruction of the operator's personal tree-containing castle.

## Approach and constraints

Use published Kingdom well/benches/table presets/containers/planters. New market
stalls require separate human selection and promotion; they do not belong on this
path. Canonical personal-document fold requires the actual file; this pass remains
a clearly named reference copy. No trees are invented to stand in for that file.

- Input: accepted preview YAML SHA
  `f797b677c7995f2be244e5e118b3ec0e78c945aa2461301b7987ada8ae3edd11`.
- Served Web7c822c5b / API f8369513, existing isolated3198/8138. Preserve its
  `_job_1192_courtyard.*` entry and every other environment.
- Only new props/declarations and preview key/title may change. Retain existing
  scene items, wall appearances, ground paint, doors, NPCs, start and behavior.
- No model bytes, catalog pins, new palettes, scene lights, trading or sight
  blockers. All new solids explicitly block movement; this is an authored choice,
  not a filename/material inference. Each footprint uses its own measured bounds.
- Ground placements only. The chosen table assets have no support enrollment;
  use an existing complete table preset, not invented tabletop attachments.
- Positions use scene units, yaw radians, scale1 and ground-relative Y0.
- Keep X±3 around the gate→hall approach and Z±2 around the east↔west path free.
  New bounds remain inside X±23/Z±8.5, disjoint and away from existing props/doors.
- Candidate composition stays local/private until the operator's look. No merge,
  provider publication or operator-stack deployment is implied.

## Task 1: Author and verify a bounded native composition

**Files:** private Assets `.stage/courtyard-dressing/placements.json`,
`_job_prepare_courtyard.mjs`; output `courtyard-dressing.yaml` and `preparation.json`.

**Consumes:** `readDraftYaml(text)` → draft/scope/key; `addProp(scene, assetRef,
transform, id)`; `reconcileRoomDraft(draft, scene)`; `seedDeclarations(ids,boundsFor)`;
`exportDraftYaml({draft,scope},key)`; generated asset identity/hash/bounds.
**Produces:** one native document with stable `courtyard-1306-*` placement IDs,
explicit per-item movement footprints and unchanged prior document facts.

- [x] Specify three small zones: southwest water/seating, northeast tables,
  northwest/southeast supplies. Exact refs/transforms live in the private recipe.
- [x] Check recipe refs are in the served pin and compare all new rotated bounds
  against corridor/yard limits, each other, existing props and door approaches.
- [x] Author via existing helpers, not a second YAML parser. Validate the native
  document and round-trip; strip only newly added IDs/declarations plus title and
  require equality with the decoded input, including scope and prior wall values.
- [x] Compile with normal `PutDungeon(validate_only)` under a new preview key;
  require zero errors. Preserve full output and exact native/source hashes.

**Verification:** `node .../_job_prepare_courtyard.mjs`; assertions refuse missing
refs, overlaps, blocked reserved corridors, mutated old content or failed native
round-trip. This is content verification, not a new application implementation.

## Task 2: Real Studio early view

**Files:** served Web local `public/_job_1306_courtyard.{html,yaml}`; private Assets
`_job_verify_courtyard.mjs`, evidence under `evidence/courtyard-dressing/`.
**Consumes:** Task1 native file. **Produces:** reproducible import entry, actual
renderer measurements, source/consumer identities and operator Try-it steps.

- [x] Reuse the existing explicit-import launcher pattern at the same origin.
  Do not reset browser storage or replace the accepted wall entry.
- [x] Import in a fresh browser through the real Studio and wait for all named
  loaded prop groups. Assert no missing-model fallbacks, measured rotated bounds
  match expectations, ground contact, correct pinned resources and zero refusals.
- [x] Exercise one ordinary prop move with Undo/Redo and native download, showing
  the result remains authorable, not a baked scene or substitute renderer.
- [x] Show courtyard-scale screenshots and the live entry. Do not claim an image
  was inspected if the image tool omits it. Commit private evidence and public
  tracking only, keeping source binaries out of public repos.

**Verification:** `node .../_job_verify_courtyard.mjs`; fresh real UI import,
model/bounds/round-trip assertions and named history transition.

## Task 3: Parked after the operator's correction

Layout refinement, its movement walk and canonical fold are not requested. Keep
the example and evidence; do not delete worktrees or alter the operator's draft.
Continue the owning courtyard asset-availability work on867/870. No new ingestion
or publication approval is inferred from the favorable comment about the demo.

## Review focus and plan check

1. Apparent furniture must not silently become a new sight/trading rule — T1
   compares old scope and only authors explicit movement declarations.
2. New footprints must not shrink to one shared rectangle — T1 compares each to
   its own provider dimensions; T2 checks real loaded bounds.
3. Dressing must not block approaches or disguise a personal composition overwrite
   — T1 corridor/old-document checks, T2 separate entry and explicit import.
4. Source codecs must retain authored words such as `on` — existing native codec
   only, T1 full scope equality and T2 server compilation.
5. Provider presence is not tabletop eligibility — ground-only placements and
   complete published presets; no inferred support relationships.

Self-check: this adds no consumer/provider interface or content field. Task2 reads
Task1's exact file; both use the existing pinned catalog. The broader S7 review/
release gates remain on1192 rather than becoming hidden work in this content pass.
