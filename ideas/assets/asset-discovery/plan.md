# Asset discovery trial preparation implementation plan

> Direct execution with superpowers:executing-plans. [Approved design](design.md) · [Walkthrough](README.md) · [Trial](trial.md) · [Story](https://github.com/KirkDiggler/rpg-project/issues/1815)

**Goal:** Freeze a repeatable private input set and measure Studio’s literal baseline before tuning. **Finish line:** validated identities, contrast cases, frozen query split, ordered results, family eligibility and a sanitized story record. The operator judges relevance from renders, not filenames. Preparation is not a search-quality verdict.

**Architecture:** Read Web’s actual catalog through Vite and join to private Assets and local Lab inputs. Keep all scratch files under `game-dev/.worktrees/discovery-1815/envs/local/discovery-1815/` (working directory for commands below). Node 22, Vite, Python 3 standard library. No running stack needed.

## Global constraints

R1–R4 apply. Follow workspace, Assets and Web instructions. No Lab writes, licensed public data, model downloads, release pins, API changes or deployment. Development only; no merge dependency. R5 needs a separate measured comparison after preparation, not guesses from counts. See trial.md for the subsequent renderer, human judgments, encoder, import and browser checks. Valkey is independent.

## Review focus

Duplicate names must survive. A promoted source cannot appear as unpublished. Picker compatibility must not imply intended family. A query with no match stays empty. Private data never joins the public build.

## Tasks

### 1. Catalog and literal reference (R1, R4)

Web `2891d2a6`, checked against `58886017`: `src/concepts/world-building/catalog.ts` exports WORLD_BUILDING_CATALOG; `WorldBuildingConcept.tsx` defines filteredCatalog. Assets `d89bb4f8`. Set U and A to these local Web and Assets trees; Q to the untouched Lab queue, T to private kitchen evidence. Local trial owner only.

- [ ] Freeze `queries.json` with id, text and split. Include object, phrase, exact ref and nonsense controls. Create `check.py` assertions for a missing baseline, two Shelf 03 refs, exact lookup, zero nonsense hits and the known phrase misses. Run `python3 check.py` red.
- [ ] Create `catalog.mjs` to read the real catalog and evaluate the existing literal predicate in source order before paging. `node catalog.mjs` writes `baseline.json` with rows (ref, label, source, literal fields), query id → ordered ref lists. Abort on predicate drift or duplicate refs.
- [ ] Verify counts and ordering against all 832 entries, preserving the separate holdout. Record results locally, no generated catalog edits.

### 2. Private sample and family audit (R2–R4)

Depends on 1. Assets `harness/catalogs/synty-world-{assets,materials}.json`, `library/keep-details/v1/selection-1820.json`, local `kitchen-village.json` and kitchen `packs.json` provide identity, file hashes and bindings. No queue statuses change.

- [ ] Extend `check.py` with missing sample, counts, hashes, unpublished source exclusion and Original-only fallback. Run red before writing `prepare.py`.
- [ ] `python3 prepare.py` emits `sample.json`: 96 generated, eight legacy, 16 unpublished. Include shelf, dish, table and cupboard contrasts. Keep stable ref or archive/member identity, display label, provenance, status and model digest when available. Exclude published captures by archive/member and hash. Verify actual files. No variant from an unrestricted picker list. Report candidate families separately from proven mappings. Restrict trial baseline results by stable ID without reordering. Separate local inventory from Studio queries.
- [ ] `python3 check.py` must pass. Repeat both producers and compare file hashes. Record results and unresolved mapping gaps on #1815. No edits to game code or room state.

## Coverage and seams

| Requirement | Task | Proof |
|---|---|---|
| Literal fallback, exact and absent | 1 | Exact ref, duplicate names and nonsense assertions |
| Trial population and privacy | 2 | 120 unique identities, fixture hashes, ignored location |
| Appearance safety | 2 | Unknown mappings produce no inferred overrides |

| Provider | Consumer | Contract | Proof |
|---|---|---|---|
| Installed Web catalog | 1 | Ordered legacy/generated rows; absent query result is an empty list | Compare predicate and ordered refs |
| 1 | 2 | baseline.json refs and query IDs | Stable subset check |
| Private provenance and bindings | 2 | Archive ID + member + digest or installed ref, no display-name joins | Exclusion and digest checks |

**Plan check:** Lab picker suggestions span unrelated packs; treat them only as manual choices. No persistence, multiplayer, schema, release or production surface changes. Reconcile changed input revisions before repeating.
