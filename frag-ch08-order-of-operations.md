# Who promised the ring was valid?

<!-- source: project thread 2026-12-19 on Hiroaki Yutani's "How Not to Break
     Polygons When Reprojecting MVT" (https://monowakari.com/blog/broken-polygons-mvt/),
     with numbers from the trianglewins dev draft tilewarp-polygons
     (https://mdsumner.github.io/trianglewins/dev-drafts/tilewarp-polygons/)
     and wkpool::split_at_vertices() (hypertidy/wkpool#23). -->
<!-- target: Ch 6 "Geometry as topology", after "The globe in the room" -->
<!-- status: DRAFT (first pass written in the project thread; needs the
     author's voice, a worked example on the author's own data, and figures) -->

## A stray triangle

When MapLibre GL JS gained custom coordinate reference systems, a web map no
longer had to be Web Mercator. The basemap tiles still were. Hiroaki
Yutani wrote a plugin, tilewarp, that fetches Mercator vector tiles and warps
them into another CRS in the browser, and wrote up what went wrong: polygons
grew triangles that were never in the data. Water was painted over land.

His diagnosis was careful and his fixes work. What is worth dwelling on is the
expectation behind the first question he asked, which was in effect "why did
the triangulator do that?" The triangulator did exactly what it promises. The
damage was done earlier, by steps that each assumed somebody else was keeping
the ring valid.

This is a problem that gets solved again and again, each time in a context that
feels new: web tiles, game engines, GPU renderers, 3D tiles. The fixes are
decades old. They are worth knowing by name.

## Four steps, four assumptions

Warping a vector tile is four operations, and each is a decision:

| step | what it assumes | what it does when the assumption fails | the known fix |
|---|---|---|---|
| clip to the tile | nothing much | Sutherland-Hodgman (1974) leaves zero-width "bridges" along the clip line | Weiler-Atherton (1977), Vatti (1992), or keep the bridge and node it |
| transform the vertices | edges stay where the vertices put them | a bridge's two passes bend differently and cross; a feature closer than the densify tolerance ends up on the wrong side | triangulate first, then transform |
| round to the tile grid | nothing moves far enough to matter | rings that touch or nearly touch cross | snap rounding (Greene and Yao 1986; Guibas and Marimont 1998; Hobby 1999) |
| triangulate (ear clipping) | the ring is simple | triangles across gaps | constrained triangulation with a winding rule |

Read down the second column. Only the first step makes no assumption about
validity, and it is the step that breaks it.

## Clipping throws away the topology it found

Sutherland-Hodgman clipping walks a ring and keeps what is inside the clip edge.
Where a polygon leaves the tile and comes back, the output ring runs along the
clip line to join the pieces, then back again. The two pieces look separate but
are joined by an edge of zero width. For drawing in the tile's own coordinates
that is harmless: a zero-width sliver fills nothing.

Look at what that bridge is. It is one stretch of boundary used twice, once in
each direction. The clipper knew, at the moment it made it, that the two pieces
shared that edge. It wrote the fact out as a path and forgot it. This is the
same pattern as the GIS origin story: topology built, used and discarded. Here it
is discarded inside a few lines of code, and the cost turns up two steps later.

In a vertex pool the bridge is easy to find, but not by exact vertex matching
alone. The clip line is run up once and down twice with different breaks, so
the long upward edge passes *through* vertices of the downward ones. Split each
segment at the pool vertices lying exactly on it (`wkpool::split_at_vertices()`
does this with an exact orientation test) and the doubled stretches become
ordinary shared edges, each run once each way. Their winding contributions
cancel. tilewarp's own fix for touching rings, inserting a vertex wherever one
ring touches another's edge, is the same step done by hand.

## Rounding is rasterization

Vector tile coordinates are integers, 0 to 4096 across the tile. After the warp,
every vertex has to be rounded back to that grid. That is projection into index
space, the same verb as rasterization: continuous coordinates sent to cells.

Rounding moves each vertex up to half a cell, independently. Two rings that were
a tenth of a cell apart can swap sides. tilewarp rounds to an 8192 grid instead,
which halves the distance a vertex moves. In 3000 trials of a hole vertex close
to an exterior edge, plain rounding broke 9.7% of polygons at 4096 and 6.2% at
8192. Halved, not removed: any grid has features closer than half a cell.

Snap rounding is the fix with a guarantee, and it has been known since the 1980s.
A cell that holds a vertex is a "hot pixel", and every segment that passes
through a hot pixel gets bent through its centre, so rounding adds vertices
rather than letting edges cross. Features can merge, and nothing crosses. GEOS
does it as a fixed-precision overlay, CGAL has `Snap_rounding_2`, and s2's
S2Builder does it on the sphere. In the same 3000 trials GEOS snap rounding broke
none.

About 3% of those polygons were already broken before any rounding. Densifying
an edge to a tolerance of one cell moves it by up to a cell, past a feature that
sits closer than that. No grid size helps there. The order of operations does.

## Ear clipping promises one thing

Ear clipping rests on the two ears theorem (Meisters 1975): every simple polygon
with more than three vertices has at least two ears, triangles that can be cut
off without crossing the rest of the polygon. Cut one, and what remains is still
simple, so repeat. Earcut, the mapbox implementation inside MapLibre and many
other renderers, adds holes by bridging them to the outer ring and is careful
about degenerate cases. But the promise rests on the precondition: a simple
ring. Give it a ring that crosses itself and the theorem no longer applies.
Earcut still returns triangles, because returning triangles is its job, but
nothing says where they go.

A triangulator is not a validator. Expecting earcut to notice that a ring is
invalid is like expecting a printer to notice a typo.

## Change the order, change the representation

The globe in the room already showed the other order: build the PSLG, triangulate
with enough Steiner points, and only then move the vertices onto the sphere. The
triangles are small enough to follow the curvature, and each one moves as a
unit. The same order fixes the tile.

Triangulate the clipped tile in its own integer coordinates, where it is exact.
A constrained Delaunay triangulation takes the ring's segments as they are,
bridge and all, and resolves the overlapping stretches itself. With a winding
rule, each triangle gets the number of times the boundary winds around it,
counting each input segment by its direction, and the bridge triangles come out
at zero: the two passes cancel. (cdtr does this with `edge_sources = TRUE` and
`cdt_winding()`, walking the mesh with no point-in-polygon test.) Then warp the
vertices. No triangle reaches further than it did in Mercator, so no triangle can
cross a gap. On the comb-shaped test tile, earcut after the warp put 6 of its 126
triangles over the gaps. The constrained triangulation before it put none, and
flipped none.

Refine that mesh to a minimum angle and the triangles near two close features
shrink to the distance between them. Then the warp is close to linear across each
triangle, and the before-rounding failures go away too: none in the 3000 trials.
Rounding the warped mesh still collapses some tiny triangles, which a fill does
not mind, and inverts a very few. Each inversion is one sub-cell triangle,
visible to an orientation test, so a snap rounding pass knows where to work.

The representation is the problem, again. A ring is a promise that nothing
crosses, and every step that moves vertices has to keep it. A mesh moves its
vertices and its connectivity together, so there is less to promise.

## The same problem, again

None of these are new. Noding, snap rounding, winding rules and constrained
triangulation are each a few decades old, and each was worked out because some
earlier pipeline met the same symptom. What is new each time is the context, and
in each new context the first instinct is to ask the last step in the pipeline,
the one that drew the picture, why the picture is wrong.

<!--
## Draft notes (not for publication)

Scope test (README): this needs the author's own data. Candidates:
- Antarctic coastline in Web Mercator tiles warped to EPSG:3031 (most of the
  coast is inside the Mercator latitude limit). Shows bridges at tile seams and
  near-misses among ice-shelf and island rings.
- DEA Waterbodies v1.1.0: 9,841 of 295,906 polygons are invalid ("Ring
  Self-intersection"), catalogued in the polygon validity work; a real-world
  population of rings that touch themselves.

Figures wanted:
1. The comb: source ring with the doubled clip line highlighted; warp then earcut
   with the gap triangles; triangulate then warp. (The trianglewins draft has
   this figure from synthetic data; remake on the author's data.)
2. Hot pixels: a segment passing a rounded vertex, before and after snap rounding.
3. The near-miss bar chart: rounded at 4096 / 8192, snap rounded, mesh.

Numbers above are from the trianglewins dev draft tilewarp-polygons (R: wkpool,
cdtr, decido, geos, s2; EPSG:3413, tile z4/4/3). Check them again if the example
changes.

References to check before publication:
- Sutherland and Hodgman 1974, Reentrant polygon clipping, CACM 17(1).
- Weiler and Atherton 1977, Hidden surface removal using polygon area sorting,
  SIGGRAPH.
- Vatti 1992, A generic solution to polygon clipping, CACM 35(7).
- Greene and Yao 1986, Finite-resolution computational geometry, FOCS.
- Guibas and Marimont 1998, Rounding arrangements dynamically, IJCGA 8(2).
- Hobby 1999, Practical segment intersection with finite precision output,
  CGTA 13(4).
- Meisters 1975, Polygons have ears, American Mathematical Monthly 82(6).

Link: tilewarp's other choices (adaptive densification, the d3/bigcurve midpoint
rule, a clip that never makes bridges) are good ones; the point of the section is
the expectation, not the plugin. MVT edges are straight in Mercator, so
geodesic densification (s2, bigcurve, GeographicLib) is the wrong reference here,
which could be a callback to Ch 2 (a CRS decides what a straight line is).
-->
