# Shared vocabulary: finding a nightstand

[Discovery #1815](https://github.com/KirkDiggler/rpg-project/issues/1815) · [Design](design.md) · [Room walkthrough](README.md#walk-a-captains-quarters-through)

Search presentation follows R9. The specific asset assignments below are examples for evaluation. Start with the language an author uses when furnishing a room, not a category tree for the entire inventory.

```mermaid
flowchart LR
  Q[Author words] --> A[Aliases for one meaning]
  A --> T[Object type]
  A --> U[Possible use]
  T --> D[Direct matches]
  U --> S[Alternatives with reasons]
  U --> C[Complementary uses]
  R[Room purposes and styles] --> G[Room suggestions]
  U --> G
  L[Eligible finishes and measured size] --> D & S & C & G
```

## A small vocabulary with distinct jobs

| Question | Example terms | Scope |
|---|---|---|
| What is it? | bedside table, side table, dresser, bunk bed, lamp | Object type; keep the original pack label and ref |
| What else is it called? | nightstand, night stand → bedside table | Equivalent names for one concept; match whole phrases, not isolated words |
| What could I use it for? | bedside surface, personal storage, sleeping, reading light, writing | Several uses per object; distinguish primary uses from alternatives |
| Is it a complete piece? | standalone, component, unknown | An insert is searchable in its own right, not automatically a substitute for the whole |
| Where might it belong? | bedroom, barracks, private office, library | Several suggested contexts using the same purpose IDs the author selects |
| What style does it suit? | military, rustic, refined | Suggested styles share IDs with region choices. Pack names and craftsmanship do not automatically imply style |
| What does this finish look like? | dark brown, wood, brass, worn | Visible colors, apparent materials and condition per look. A wood appearance is not proof of physical composition |
| How big is it? | width, height, depth in meters | Measured catalog bounds, independent of the preview camera. Size is not proof of fit or support |

A term has a stable ID within a concept, a display label and search aliases. Keep names in their own language: `refined` as craftsmanship and `refined` as an intended style are different assertions. Preserve descriptions and unresolved observations rather than turning each phrase into a filter. Missing means unknown, not a negative claim. Human corrections take precedence. An unclassified prop still appears by name and ref.

## What typing “nightstand” should do

| Candidate | Proposed treatment | Reason shown to the author |
|---|---|---|
| Elven Bedside Table 01 | Direct match | Bedside table · 61 cm tall |
| Side Table 05 | Alternative | Compact side table · 45 cm tall |
| Kingdom Dresser 01 | Alternative if reviewed for bedside use | Bedside storage · 68 cm wide |
| Kingdom Dresser 02 | No automatic match | Shares a type with the smaller dresser but is 120 cm wide |
| Table Barrel 01 | No automatic match | Small dimensions alone do not establish bedside use |

These are ranking examples, not edits to the catalog. A measured width limit of 60 cm excludes the Elven bedside table and the small dresser even if they would otherwise rank well. A strict **Type: bedside table** filter excludes side tables. A broader **Use: bedside surface** filter can include multiple types. Exact names and refs remain available. Never claim a drawer can support a lamp in gameplay.

## How one vocabulary helps four questions

Start with Village Bed Bunk 01. **Looks similar** compares the selected finish and shape. **Similar use** considers complete sleeping options: a hammock may work without resembling a bunk. **Goes well with** can connect sleeping to personal storage or lighting and choose a complementary finish. A separately verified matching insert can be suggested as a component, not a second bed. **Goes well in** can recommend more bunks in a barracks even when a bunk is already present. The same bed in a private bedroom does not imply a need for rows of bunks.

Keep complement relationships between uses, with room context where helpful, rather than hand-pairing every model. A complementary use is neither a synonym nor a verified model attachment. An empty barracks needs no anchor object. A lamp in the palette is not a placed lamp.

## Comparison before broad enrichment

Compare literal-only results, a single blended list, and direct matches followed by labeled alternatives. Literal-only is predictable but misses substitutes. Blending is compact but can hide why a dresser appeared. The chosen split lets the author distinguish terminology from a suggestion. Show only sections with results and one appearance per ref. Do not pad a sparse result with unrelated furniture.

Check `nightstand`, `night stand`, `bedside table`, an exact ref, the width constraint and the two different filters. Repeat the bunk test with a different finish and two different room purposes. Record which candidates the author would actually use, which should be demoted, and why. Use those judgments to refine terms before paying for full backfill.
