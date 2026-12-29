# Asset discovery

## Shape

```mermaid
flowchart LR
  S[Private source and published catalogs] --> V[Render intended appearances locally]
  V --> M[Observations and canonical facets]
  M --> T[Text vectors]
  V --> I[Image vectors]
  M & T & I --> E[Versioned export per audience]
  E --> B[Studio search and recommendations]
  L[Selected look or pinned references] -->|Object modes| B
  U[Explicit purposes and styles] --> G[Region context]
  D[Palette and placements] --> G
  G -->|Goes well in| B
  Q[Author query and filters] --> B
  C[Installed catalog] --> B
  B --> A[One card per asset with matching appearance]
  A --> P[Place with existing material choices]
  A --> R[Local conversion request]
```

## Law

**Identity.** Discovery describes assets and appearances; it does not define placement rights. Archive and member identities join to published refs through provider provenance. A published match replaces its source result, not its saved ref. The installed catalog decides placeability, including legacy entries. A library-only result offers a permitted preview and a local conversion request keyed by source identity, never a missing placement.

**Appearance.** Original means no override. Enumerate verified variants of the asset’s own pack texture family using declared surface bindings. A variant is a complete named set of surface choices, not a product of every possible override. Unknown mappings stay Original-only. Keep texture identities even when aligned renders share a preview and analysis. Never infer equivalence from suffixes. Manual material choices remain independent of search.

**Evidence.** Measure geometry once. Render consistent front, rear, side, elevated and overhead views under neutral lighting. Sample color only on visible object pixels. Supply dimensions to vision analysis. Separate measured facts, shared features, appearance observations, suggested uses and human corrections. Corrections take precedence and survive regeneration; conflicting new evidence flags review. One facet has one canonical value per concept, with aliases for search. Preserve free descriptions and multiple contexts. New terms wait for review without blocking ingestion. No inferred gameplay or support properties.

**Lifecycle.** Local enrichment runs on ingestion and backfill. Key derived work by relevant source, material, render, vocabulary, correction and model revisions. Reuse unchanged outputs, retire stale ones and retry failures independently. Missing evidence leaves literal results, explicitly name-only where appropriate. Enrichment never gates asset promotion.

**Distribution.** Export only audience-approved records and previews. Private inventory stays local. Deployed exports contain only permitted published assets; browser filtering is not access control. Bind each export to catalog revision, schema, vocabulary, counts, checksums and each space’s model pair, preprocessing, dimensions, normalization and metric. Reject incompatible or corrupt bundles before activation. Switch complete versions together, retain the last compatible version for rollback, otherwise use literal search. No session data, workstation dependency or game database import.

**Retrieval.** Only Studio loads search resources, on demand. Keep literal names and refs usable during load and failure. Filter eligible appearances before ranking; all finish predicates must hold on the same appearance. Preserve exact matches and object relevance. Rank each embedding space with its own compatible query encoder; combine ranks, not raw distances. Group by asset before paging. Preview the best matching finish. Selecting and placing it uses existing refs and material overrides; saved rooms never depend on the index.

**Typed search.** Direct matches precede a separate Suggested alternatives group. Equivalent names match the same concept; a possible use does not rename an object. Each alternative explains why it qualifies. Explicit filters apply to both groups. A ref appears once, in its strongest eligible group. Empty groups are omitted.

**Region intent.** A region has optional, independent sets of purposes and styles keyed by its stable ID. Empty means unspecified. Only an explicit author edit changes these values. Renaming a region, selecting a look, editing the palette and moving a prop do not classify the region. Intent travels with the authored region, not the search index or gameplay state.

**Recommendations.** Looks similar prioritizes visual resemblance to the selected finish. Similar use prioritizes substitutes for the selected object’s job. Goes well with complements explicit reference looks or, without pins, the selected look. Goes well in uses the target region independently of selection. Palette choices express preferences; only placements count as present. Region preferences influence ranking, not eligibility. Recommendations never place objects or alter the palette.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | Browser-first search and portable local generation; Valkey separately | Kirk | 2026-12-17 |
| R2 | settled | Canonical facets, aliases and descriptive observations | Kirk | 2026-12-17 |
| R3 | settled | Pack-native variants and multi-view analysis; unrestricted manual experimentation | Kirk | 2026-12-17 |
| R4 | settled | Compare literal, description, image and hybrid retrieval on 100–200 assets | Kirk | 2026-12-17 |
| R5 | deferred-until-comparison | Which encoders and spaces earn their browser cost | — | — |
| R6 | settled | Separate Looks similar, Similar use, Goes well with (object or pins) and Goes well in (region) | Kirk | 2026-12-28 |
| R7 | settled | Authors specify region intent first. Defer inferring it from names, palettes or placements. | Kirk | 2026-12-28 |
| R8 | settled | Optional, multi-value purposes and styles; defer occupant, wealth and condition as region fields | Kirk | 2026-12-29 |
| R9 | settled | [Typed search](vocabulary.md): direct matches first, then separately labeled alternatives with reasons | Kirk | 2026-12-29 |

## Open

R5: Which configuration finds the intended object and finish reliably on authors’ devices? Compare quality and cost using the [trial](trial.md). No model or second download is mandatory before that comparison.
