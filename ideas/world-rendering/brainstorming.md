# Furnishing a castle should be ordinary

[Story and measurements](https://github.com/KirkDiggler/rpg-project/issues/1801) · [Walkthrough](README.md) · [Design](design.md)

An author drags one chair away from a banquet table. The chair and anything sitting on it move under the pointer. The kitchen floor, gatehouse masonry and other ninety-nine chairs stay put. How much work should the browser do for the things that did not change?

## Three ways to approach it

- **Optimize each screen independently.** A fast way to test the Layout ground bottleneck. It leaves two places to solve wall rendering, picking and material lifetime in 3D.
- **Bake the whole keep into one scene.** Useful as a static comparison. A single edit, visibility change or material override can invalidate too much, and a single bound limits culling.
- **Share rendering work, retain separate views.** The preferred direction. Use bounded batches where repetition pays, ordinary objects where it does not, and a small live preview for edits. The price is tracking membership, lifetime and pick identity. Prove those costs against the existing paths.

## Questions worth experiments

| Experiment | What would make it worthwhile? | What could go wrong? |
|---|---|---|
| Combine same-material Layout coverage into contours or cached surface tiles | Pan and zoom without thousands of textured SVG polygons | Holes fill in, seams show, or painting rebuilds the map |
| Instance repeated wall pieces; batch compatible static geometry separately | Reduce CPU draw submission without changing silhouettes | Different finishes, cuts, doors or clipping planes share a batch incorrectly |
| Group repeated furniture by compatible model parts and material | Cost grows more slowly than chair count | Multi-material models, tint, attached objects or selection lose identity |
| Share compatible textures, compare arrays, atlases and mip levels | Fewer resident copies and stable detail at distance | Bleeding, incompatible sampling or memory held after a site closes; coordinate with [#380](https://github.com/KirkDiggler/rpg-project/issues/380) |
| Spatially bound draw and pick candidates | Camera movement and a nearby pick scale with visible complexity | Large walls cross partitions; off-screen bounds omit a visible end |
| Let still scenes sleep; measure lights, shadows and animations separately | Idle CPU drops and the first edit still appears immediately | Damping stops early, a light freezes or a late texture waits for a click |

Measure each lever separately. An idle win does not establish orbit performance. Fewer draws do not establish faster edits. See the [benchmark keep](../benchmark-keep/README.md) for the existing harness.

## The floor we want to make later

Start with a dark stone room. Lay a narrow white-stone walkway straight down the corridor and turn it through a doorway. Its edges cut across hexes. Widen one section, rotate the stone pattern, then remove the walkway to reveal the intact base. Rugs remain physical decorations above it.

Keep region fills and hex painting. Explore editable paths, polygons, room borders, material scale and orientation, alternating marble and winding outdoor trails. A cached surface could compose these layers without making each stroke a permanent draw call. The tactical grid still answers where a character can stand. This is a use case for testing the rendering boundary, not a request for a new file format or painting tools in this pass.
