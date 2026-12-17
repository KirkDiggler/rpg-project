# Finding a finish, not just a model

[Story #1815](https://github.com/KirkDiggler/rpg-project/issues/1815) · [Design](design.md) · [Trial](trial.md) · [Playtest #1816](https://github.com/KirkDiggler/rpg-project/issues/1816)

Discovery adds a searchable view of the provider catalog. An author can find a cupboard by its finish without adding twelve cupboards to the palette or introducing another room format.

## Component shape

```mermaid
flowchart LR
  subgraph Assets
    C[Source inventory and material bindings] --> R[Appearance renderer]
    R --> D[Descriptions and facets]
    R --> V[Visual encoder]
    D --> T[Text encoder]
    D & V & T --> E[Search export]
  end
  subgraph Web
    E --> S[Browser search]
    P[Studio palette] -->|Query and facets| S
    S -->|Grouped hits| P
    P -->|Placement| A[Room draft]
    P -->|Local source request| L[Review Lab intake]
  end
```

## Ownership and contracts

| Owner | Input → output | Refuses |
|---|---|---|
| Assets inventory and bindings | Source identity, ref and surface choices → appearance candidates | Filename guesses as binding evidence |
| Assets renderer | Candidate → aligned views, object mask, dimensions and appearance key | Treating whole-atlas differences as visible changes |
| Assets analysis | Views and dimensions → observations, canonical facets and per-space vectors | Generating authoritative geometry or overriding human edits |
| Assets export | Approved records → versioned manifest, previews and vector files | Shipping a private inventory behind a hidden tab |
| Web search | Compatible bundle, installed catalog, query and filters → ranked asset hits with appearance keys and match reasons | Comparing vectors from different spaces |
| Studio palette and room draft | Selected hit → existing ref and material selections | Storing vector IDs or scores in a room |
| Local Lab intake | Source request → deduplicated review candidate | Marking a candidate Ready or publishing it |

## Walk one cupboard through

Take `dnd5e:env:keep-details:village_cupboard_02`. Its provider ref survives every step. The renderer derives a key for each verified finish. Suppose one is dark wood and another light wood. A description of the doors can be shared; the colors belong to separate observations. The export keeps the mapping from each observation back to its actual material choices.

For **dark wooden cupboard**, Studio ranks eligible finishes and shows the dark thumbnail on one card. Choosing the light swatch changes the pending selection. Dragging it saves the cupboard ref and that light finish. Reopening the room needs neither the query nor the model. Original clears the material override.

## Separations

| Question | Source of truth |
|---|---|
| Can I find it? | Audience-specific export and literal catalog |
| Can I place it? | Installed Studio catalog |
| What does it look like? | Rendered appearance, not the atlas filename |
| What did I place? | Room draft, not today’s top result |

Combining all colors and conditions on the object makes a clean light finish and a worn dark finish falsely match a clean dark query.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| R1 | No inference on the micro | Author downloads and runs an encoder | Server inference |
| R2 | Short filter lists | Curator reviews new concepts | Free-form filter labels |
| R3 | Useful previews | Workstation renders each candidate | Cross-pack permutations |
| R4 | Measurable value of each space | Trial runs multiple encoders | Always ship both |

## Edges and changes

R3 leaves arbitrary combinations to manual editing. A new texture family changes provider bindings, not retrieval. A synonym changes vocabulary, not room refs. A future Valkey reader consumes the versioned export; it needs its own compatibility and ranking checks (R1, R5). Moving the testing server to Valkey is independent of discovery.

## Source map

| Concern | Existing integration point |
|---|---|
| Source identity | rpg-game-assets: `library/source-catalog/v1.json` |
| Appearance inputs | rpg-game-assets: `scripts/world_asset_surfaces.py`, `scripts/render_world_asset_thumbnails.mjs` |
| Binding choices | rpg-dnd5e-web: `src/rendering/worldMaterialTypes.ts` |
| Literal search and paging | rpg-dnd5e-web: `src/concepts/world-building/WorldBuildingConcept.tsx` — `filteredCatalog`, `shownAssets` |
| Saved selection | rpg-dnd5e-web: `src/concepts/world-building/roomDraft.ts` |
