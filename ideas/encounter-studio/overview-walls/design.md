# Walls from the 3D overview

A builder can extend a courtyard wall from the floor without switching to Layout or entering coordinates. Wall temporarily replaces Props with wall bodies, static sections and attached doors. The choices depend on what a piece can do, not its name. Leaving Wall restores Props; the familiar camera controls remain available.

A drag shows the actual constrained line, height and thickness before release. A start snapped to a wall endpoint continues at that wall’s height so a run can be extended without a height edit. A free start uses the chosen body’s height. Neither operation rewrites the neighbor’s height. Release is one undoable edit and leaves Wall armed. Docking or resizing the inspector is not a request to reframe the site.

Layout and 3D use the same document and edit owners. Hex, corner and right-angle guides default on, are independent, and retain an explicit opt-out across view switches. Exact values remain in the inspector. A window changes appearance, not passage; only an attached door creates a working doorway. No new physics, grid, or gameplay visibility rule is introduced.

[Studio design](../design.md) · [Slice and operator refinement](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531).
