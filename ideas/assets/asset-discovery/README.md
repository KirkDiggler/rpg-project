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
    E --> S[Browser search and ranking]
    A -->|Region ID, intent, palette, placed looks| G[Goes well in]
    G --> S
    P -->|Look or reference pins| O[Object recommendations]
    O --> S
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
| Studio region editor | Region ID and author choices → optional `RegionPresentation.furnishingIntent` with `purposes: string[]` and `styles: string[]` | Guessing values from a name, palette or current selection |
| Studio room context | Region ID, `propPalette` and placement anchors → separate candidate looks and placed `PropLook` counts | Treating an unplaced palette choice as present or deriving gameplay membership |
| Library recommendations | Mode, eligible looks and either object references or region context → grouped `PropLook` results with reasons | Using a highlighted card as an implicit room reference |
| Local Lab intake | Source request → deduplicated review candidate | Marking a candidate Ready or publishing it |

## Walk one cupboard through

Take `dnd5e:env:keep-details:village_cupboard_02`. Its provider ref survives every step. The renderer derives a key for each verified finish. Suppose one is dark wood and another light wood. A description of the doors can be shared; the colors belong to separate observations. The export keeps the mapping from each observation back to its actual material choices.

For **dark wooden cupboard**, Studio ranks eligible finishes and shows the dark thumbnail on one card. Choosing the light swatch changes the pending selection. Dragging it saves the cupboard ref and that light finish. Reopening the room needs neither the query nor the model. Original clears the material override.

## Walk a captain’s quarters through

The author names a region *The Watch*, chooses **Bedroom** and **Private office**, then **Military** and **Refined**. The editor stores stable vocabulary IDs on the region’s presentation, beside its palette. The room name is for the author, not a search term. An old room needs no migration just to open. The first intent edit uses the same scene-version promotion as a palette edit. Clearing both sets removes only the intent. Undo, rename and save/reopen preserve the distinction (R7–R8).

Open **Goes well in** before selecting a prop. The library can suggest a bed and writing desk because both purposes count; one item need not serve both. A refined lamp might rank well for either. Each card names the reason it earned, such as *writing desk · private office*. Unspecified attributes contribute nothing. A matching finish is a preference, not a requirement, unless the author explicitly filters for it.

Search **nightstand**. Under **Direct matches**, a bedside table matches by its equivalent name. Under **Suggested alternatives**, a compact side table keeps its own name and shows a reason such as *bedside surface · 45 cm tall* (R9). A strict bedside table type filter removes it. A use filter for bedside surfaces can keep it. Both lists use the same result count and page limit. A banquet table does not qualify merely because its label contains *table*. Save a lamp to the palette: its finish can guide the room, but the lamp is not present. Place it: Studio resolves its anchor cell against the target region and can favor another missing role. It must still allow repeated pieces such as bunks. Moving the lamp changes that count, not either region’s attributes.

Switch to **Goes well with** on a bunk. It suggests a footlocker or a lamp; **Similar use** can suggest a different bed, not an insert. **Looks similar** can follow the bunk’s actual finish. Switching regions alone must not redirect those object modes when the same references and filters are held fixed (R6). See the [comparison cases](furnishing.md).

## Separations

| Question | Source of truth |
|---|---|
| Can I find it? | Audience-specific export and literal catalog |
| Can I place it? | Installed Studio catalog |
| What does it look like? | Rendered appearance, not the atlas filename |
| What did I place? | Room draft, not today’s top result |
| What belongs here? | Author intent, with palette preferences and existing placements as separate signals |
| Which limits are mandatory? | Explicit filters, availability and compatible appearance bindings, not a suggested room purpose |

Combining all colors and conditions on the object makes a clean light finish and a worn dark finish falsely match a clean dark query.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| R1 | No inference on the micro | Author downloads and runs an encoder | Server inference |
| R2 | Short filter lists | Curator reviews new concepts | Free-form filter labels |
| R3 | Useful previews | Workstation renders each candidate | Cross-pack permutations |
| R4 | Measurable value of each space | Trial runs multiple encoders | Always ship both |
| R6 | Distinct answers for substitutes and complements | The library needs separate ranking checks | One similarity list with different headings |
| R7–R8 | Useful suggestions before placement | Authors choose intent; curators maintain matching terms | Parsing the room name or requiring a complete profile |
| R9 | Authors can distinguish a synonym from a suggested use | Web retains the winning match reason through grouping and paging | Blending every result into one list |

## Edges and changes

When no purpose, style, palette or placed look is available, **Goes well in** invites the author to set intent rather than ranking from the first card. A room with no intent can still use its palette or placements as direct references without assigning labels. Unavailable vocabulary IDs survive save/reopen as unrecognized choices and do not affect scores. Malformed intent is rejected at the field path; duplicate IDs count once. Removing a region removes its intent. Missing discovery data never prevents editing the room or placing an installed prop.

R3 leaves arbitrary combinations to manual editing. A new texture family changes provider bindings, not retrieval. A synonym changes vocabulary, not room refs. A future Valkey reader consumes the versioned export; it needs its own compatibility and ranking checks (R1, R5). Moving the testing server to Valkey is independent of discovery.

## Source map

| Concern | Existing integration point |
|---|---|
| Source identity | rpg-game-assets: `library/source-catalog/v1.json` |
| Appearance inputs | rpg-game-assets: `scripts/world_asset_surfaces.py`, `scripts/render_world_asset_thumbnails.mjs` |
| Binding choices | rpg-dnd5e-web: `src/rendering/worldMaterialTypes.ts` |
| Literal search and paging | rpg-dnd5e-web: `src/concepts/world-building/WorldBuildingConcept.tsx` — `filteredCatalog`, `shownAssets` |
| Saved selection | rpg-dnd5e-web: `src/concepts/world-building/roomDraft.ts` |
| Region edits and validation | Web world-building: `authoringRegions.ts` — `validateRegionPresentation`; `serialization.ts`; `regionPalette.ts` — `setPalette`; `regionEdits.ts` |
| Region membership for display | Web world-building: `regionAtCell.ts` — `regionsAtCell`; `studioArrange.ts` |
| Library search and mode selection | Web world-building: `libraryCatalog.ts` — `searchLibrary`; `PaletteDiscovery.tsx`; `discoveryBridge.ts` |
