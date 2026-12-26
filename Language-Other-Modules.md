# Other Modules

Topology, file loading, control and diagnostics. Modules marked **Extension** are not in OpenSCAD; see [Language Extensions](Language-Extensions) for all of them, including [`alpha_wrap()`](Language-Extensions#alpha_wrap), [`export_as()`](Language-Extensions#export_as), [`levelset()`](Language-Extensions#levelset) and [`profile_time()`](Language-Extensions#profile_time), which are documented only there.

---

## `hull`

<img src="images/lang/hull.png" width="240">

```openscad
hull() { ... }
```

The convex hull of all children. Works on 2D shapes (giving a 2D hull) or 3D solids.

```openscad
hull() {
    translate([ 0, 0, 0]) sphere(3);
    translate([20, 0, 0]) sphere(3);
}

// A rounded rectangle, cheaply
hull() for (x = [0, 30], y = [0, 15]) translate([x, y]) circle(4);
```

Background (`%`) and show-only (`!`) children are excluded from the hull rather than merged into it.

---

## `minkowski`

<img src="images/lang/minkowski.png" width="240">

```openscad
minkowski() { ... }
```

The Minkowski sum of the children: the first child swept by every subsequent child.

```openscad
// Round every edge of a box by 2 mm
minkowski() {
    cube([20, 30, 10]);
    sphere(2, $fn=24);
}

// 2D rounding
linear_extrude(5) minkowski() { square([20,10]); circle(3); }
```

The result grows by the size of the sweeping shape — subtract it from your nominal dimensions if you need an exact outer size.

`minkowski()` is expensive. Cost rises steeply with the facet count of the sweeping shape, so keep its `$fn` low, and prefer `offset(r=…)` for 2D rounding where it applies.

---

## `minkowski_difference`

<img src="images/lang/minkowski-difference.png" width="240">

*An L-bracket eroded by `sphere(5)`. Erosion keeps the convex edges sharp and fillets the concave one: the sphere's center can never sit within 5 mm of both walls of the notch at once, so a 5 mm radius is left behind.*

> **Extension**: feature name `minkowski-diff`. OpenSCAD has no equivalent. Detect it with [`supported_feature("minkowski-diff")`](Language-Extensions#feature-detection), which is `0` where it is missing. See [Language Extensions](Language-Extensions).

```openscad
minkowski_difference() { ... }
```

**Erosion** — the inverse of `minkowski()`. The first child is the body; every child after it is a tool eroded away from it in turn. Each surface moves *inward* by the tool's reach.

```openscad
// Shrink a part by a 0.2 mm clearance so it drops into its pocket
minkowski_difference() {
    my_part();
    sphere(0.2, $fn=16);
}

// Hollow a shell: the original, minus what is left after eroding by the wall thickness
difference() {
    my_part();
    minkowski_difference() { my_part(); sphere(2, $fn=16); }
}
```

**3D only.** For 2D, `offset(r=-N)` already erodes.

There is no way to write this in the OpenSCAD language: `minkowski()` only ever sums, and there is no minkowski-difference module to pair with it. That is the whole reason this exists. To shrink a solid by a ball, cube or octahedron, [`offset()` of a solid](Language-Extensions#offset-of-a-solid) is simpler; this one erodes by any shape.

Eroding by a `cube()` is exact. Eroding by a `sphere()` leaves the result very slightly large, because a polyhedral sphere's inradius falls a little short of `r` — raise `$fn` to close the gap. Same cost profile as `minkowski()`: cheap on convex bodies, and rising with how concave the input is.

---

## `fill`

<img src="images/lang/fill.png" width="240">

*`text("BOP")` above, `fill()` of the same text below. Each counter is an enclosed hole, so each one goes; the glyph outlines themselves are untouched.*

```openscad
fill() { ... }
```

Unions the children and then **discards every hole**, keeping only the outer boundaries. 2D only.

```openscad
// The plate's outline, holes and all, as one solid region
fill() import("bracket.dxf");

// A hole that opens to the outside was never enclosed, so nothing fills it
fill() difference() { circle(10); square(3); }     // still the full disc
```

Two outlines that overlap once the holes between them are gone come back as **one** region, not two loops. A 3D child warns `fill() not yet implemented for 3D` and contributes nothing — matching OpenSCAD.

---

## `simplify`

> **Extension**: feature name `simplify-op`. OpenSCAD has no equivalent. Detect it with [`supported_feature("simplify-op")`](Language-Extensions#feature-detection), which is `0` where it is missing. See [Language Extensions](Language-Extensions).

| 1984 triangles | `simplify(0.25)` — 848 |
|---|---|
| <img src="images/lang/simplify-dense.png" width="250"> | <img src="images/lang/simplify-coarse.png" width="250"> |

*A Ø20 sphere with an 8 mm bore at `$fn=48`. Same camera, same silhouette, same hole — only the triangulation changed.*

```openscad
simplify(tolerance) { ... }
```

Reduces the **triangle count** of its children, moving the surface by no more than `tolerance`. Works on 2D regions as well as 3D solids.

```openscad
simplify()     my_part();     // tolerance from the model's own size
simplify(0.25) my_part();     // absolute, in model units
```

Library-generated and imported geometry is often far denser than the model needs. Every later boolean pays for that, and so does the exported file.

**With no argument, the tolerance is 0.1% of the object's bounding-box diagonal.** That is deliberately scale-relative: a fixed default that suits millimeters would wreck a model built in meters. Give an explicit tolerance when you know what deviation you can accept.

On a drilled sphere of 4764 triangles:

| | triangles | volume error |
|---|---:|---:|
| original | 4764 | — |
| `simplify()` | 3732 | under 0.1% |
| `simplify(0.1)` | 3580 | 0.07% |
| `simplify(0.25)` | 2272 | 0.8% |
| `simplify(0.5)` | 2030 | 2.0% |

Two things worth knowing:

- **The reduction is not monotonic.** A larger tolerance can occasionally give *more* triangles than a smaller one, because simplification may re-triangulate a region. `0.5` gave 2030 above where `1.0` gave 2150.
- **Holes stay holes.** Simplification preserves topology, so a drilled part does not have its holes welded shut.

---

## `mesh_repair`

> **Extension**: feature name `mesh-repair`. OpenSCAD has no equivalent. Detect it with [`supported_feature("mesh-repair")`](Language-Extensions#feature-detection), which is `0` where it is missing. See [Language Extensions](Language-Extensions).

| open — the top face is missing | `mesh_repair()` |
|---|---|
| <img src="images/lang/mesh-repair-open.png" width="250"> | <img src="images/lang/mesh-repair-closed.png" width="250"> |

*Left, an open `polyhedron()`, drawn with its back faces in magenta: you are seeing the **backs** of the far walls through the opening. It is returned, but it is not a solid. Right, step 4 has spanned the one boundary loop with a triangle fan — `mesh_repair: 1 hole filled (2 triangles)` — no back faces are reachable any more, and the result can take part in a boolean.*

```openscad
mesh_repair(tolerance) { ... }
```

Turns a mesh that is *almost* closed into a real solid, so it can take part in `union()`, `difference()` and `intersection()`. Until it does, an open mesh is returned but is display-only — see [`polyhedron`](Language-3D-Primitives#polyhedron) and the "mesh is not closed" warning.

Six steps, in the only order that works:

1. **Weld** vertices closer together than `tolerance`
2. **Drop** degenerate and duplicate faces
3. **Orient** every face consistently with its neighbors
4. **Fill** each remaining boundary loop with a triangle fan
5. **Flip** outward, by signed volume
6. **Strip** zero-area faces, splitting neighbors to close the T-joints that leaves

Welding comes first because it decides which edges are shared: unwelded duplicates split one shared edge into two boundary edges, which is the usual reason a mesh that looks closed isn't.

It reports what it changed:

```
WARNING: mesh_repair: 12 vertices welded, 1 hole filled (7 triangles)
```

### Choosing a tolerance

**With no argument the tolerance is `GRID_FINE`** — 2⁻²⁰, about `9.5e-7`, the same constant OpenSCAD uses to decide two points are one. That is deliberately tight, and unlike [`simplify()`](#simplify) it is *not* scale-relative: welding **discards** vertices, and a default that quietly merged real detail would be worse than one that leaves a mesh open.

**Watertight is not the same as clean.** A gap whose rim is two vertices that should be one — the usual result of a generator computing the same point twice and drifting — closes either way, but not identically:

- **Welded**, when the tolerance covers the drift: the duplicate disappears and the surrounding faces meet exactly. No new geometry.
- **Filled**, when it doesn't: the pair survives and step 4 stitches a triangle across the gap. The mesh is watertight, but that triangle is a **needle** — two corners a hair apart, one far away.

Step 6 will *not* remove the needle. It strips faces that are genuinely zero-area, and a needle across a `2e-5` gap with its third corner `0.25` away has an area around `2.5e-6`. That is thin, not degenerate.

So **if a repaired mesh is closed but full of slivers, the tolerance was too small.** Measure the real gap and pass a little more than it — the `polyhedron()` warning names one boundary edge's endpoints, so the number is there to read:

```
WARNING: polyhedron: mesh is not closed -- 3 boundary edge(s), first at
[0, 2, 0.249988] - [-0.0000111048, 2, 0.25]; ...
```

Those two points are `2e-5` apart, so `mesh_repair(0.0001)` welds them and `mesh_repair()` does not.

### One shape it cannot fill

A boundary loop of fewer than three edges has no fan to build, and is reported as a hole left open. That is the shape you get when exactly two near-coincident vertices split a single shared edge: a **crack**, not a hole. Only welding closes it, so raise the tolerance.

```
WARNING: mesh_repair: 1 hole(s) left open -- a crack too narrow to fill needs
a larger tolerance to weld shut instead
```

### It is not a substitute for a correct generator

`mesh_repair()` patches a mesh that is already wrong, and costs a full pass over the geometry on **every run**. Where the mesh comes from your own code, fixing the code that emits the duplicate vertices gives a better model than repairing it afterwards.

---

## `import`

```openscad
import(file, layer = undef, convexity = 10, origin = [0,0], scale = 1,
       center = false, dpi = 72, id = undef, class = undef, repair = false)
```

Loads an external file. What you get depends on the extension and on whether you call it as a **statement** or as an **expression**.

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `file` | 1st | — | Path, resolved relative to the `.scad` file |
| `layer` | 2nd | `undef` | DXF: import only that layer. SVG: import only that Inkscape layer (a `<g>` with `inkscape:groupmode="layer"`, matched by its `inkscape:label`) |
| `convexity` | 3rd | `10` | Accepted and ignored (a preview hint) |
| `origin`, `scale` | 4th, 5th | `[0,0]`, `1` | DXF only — shift, then scale, the drawing as it is read |
| `dpi` | named only | `72` | SVG only — what a unitless length means; below 0.001 warns and uses 72 |
| `center` | named only | `false` | Center the import on its bounding box. Every format; only a real `true` counts |
| `id` | named only | `undef` | SVG only — import one element by its `id` |
| `class` | named only | `undef` | SVG only — import every element carrying that class. **Not an OpenSCAD parameter** — see below |
| `repair` | named only | `false` | Try to make a broken 3D mesh manifold. **Not an OpenSCAD parameter** — see below |
| `tolerance` | named only | `GRID_FINE` | With `repair`, how far apart two vertices may be and still be welded. **Not an OpenSCAD parameter** |

The positions are OpenSCAD's, so `import("plate.dxf", "outline")` reads one layer.
BelfrySCAD 1.122.1 (evaluator 1.75.1) and earlier took `layer`, `origin` and
`scale` by name only and ignored them by position, so the names work everywhere.

### As a geometry statement

| Extension | Result |
|---|---|
| `.stl` `.obj` `.off` `.3mf` | A 3D solid |
| `.amf` | A 3D solid, with OpenSCAD's `DEPRECATED` notice. Numbers are millimeters whatever the file's `unit` says, as in OpenSCAD |
| `.svg` | A 2D shape (Y axis flipped from the SVG convention), sized and placed by the page's `width`/`height`/`viewBox`/`preserveAspectRatio` |
| `.dxf` | A 2D shape from `LINE`, `ARC`, `CIRCLE`, `ELLIPSE`, `LWPOLYLINE` and `INSERT` entities (and `POLYLINE`, which OpenSCAD ignores) |

`filename=` and `layername=` still work as old spellings of `file=` and
`layer=`, with OpenSCAD's `DEPRECATED` notice.

**A file that can't be imported does not stop the run.** A missing file,
an unreadable or empty STL, a broken OFF or SVG, an unknown extension, or
`import()` with no file at all prints OpenSCAD's error, draws nothing for that
`import()`, and the rest of the model is built. For example:

```
ERROR: STL format not recognized in '/path/part.stl'.
ERROR: Unsupported file format while trying to import file '"part.xyz"', import() at line 3
```

**SVG** follows OpenSCAD's reading of the file:
- **Strokes:** open paths, `<line>` and `<polyline>` are drawn as their
  outline, using `stroke-width`, `stroke-linecap` and `stroke-linejoin`.
- **Elements:** `<use>` (of a shape in `<defs>`) and `display:none` are
  honored.
- **Fill:** each element fills even-odd on its own, and overlapping elements
  are merged, not canceled.
- **Curves:** Béziers use at least 20 segments, or `$fn` if larger. Arcs and
  circles follow `$fn`/`$fa`/`$fs` like `circle()`.
- **Pictures:** an SVG whose only content is an embedded bitmap (an
  `<image>`, no shapes) imports nothing, with a warning. Trace it into paths
  first, for example with Inkscape's **Path ▸ Trace Bitmap**.

**DXF** joins loose segments into outlines as OpenSCAD does.
- **Points:** every point is snapped to a 1/1024 grid.
- **Open chains** are closed with a straight edge.
- **Fill:** the result is filled even-odd.
- **Warnings:** an unsupported entity, an illegal value, or an entity short of
  values gets OpenSCAD's warning.

**OFF:** `COFF` and other prefixed headers, counts on the header line, and
per-vertex colors all import.

```openscad
import("bracket.stl");
linear_extrude(3) import("logo.svg");
linear_extrude(3) import("plate.dxf", layer="outline");
linear_extrude(3) import("plate.dxf", "outline", 10, [5, 5], 2);   // moved by origin, then doubled
```

### Importing part of an SVG

A drawing usually holds more than one thing — a cut outline, score lines, an
engraved logo. **`id=` takes one element; `class=` takes every element marked
that way.**

```openscad
linear_extrude(3)  import("panel.svg", id = "outline");   // one element
linear_extrude(0.5) import("panel.svg", class = "score"); // all of them
```

- **`id=` matches any element's `id`.** Naming a `<g>` takes everything inside
  it, so a whole group comes in as one import.
- **`class=` matches one entry of the space-separated `class` list**, so
  `class="cut outline"` is found by either `cut` or `outline`. This is how a
  drawing marks "every cut line" without naming each one — and it is **not an
  OpenSCAD parameter**, so guard it with
  `supported_feature("svg-class")` if the script must also run there.
- Give both and an element matching *either* is imported.
- **A transform above the selected element still applies.** An element inside
  `<g transform="translate(10,0)">` arrives at x+10, where it sits in the
  drawing — so a filtered import lines up with an unfiltered one.
- **A filter that matches nothing imports nothing, and says so.** It does not
  fall back to the whole drawing, which would be the wrong geometry delivered
  in silence.

> **`layer=` works for SVG too**, as in OpenSCAD: it selects an Inkscape layer
> by its label. On its own it takes that layer's own group; together with
> `id=` or `class=` it keeps only matches inside that layer. A miss warns and
> imports nothing. `id=` and `class=` work on any SVG, whatever drew it.

Both ASCII and binary STL are supported. STL vertices are welded on load, since STL has no vertex-index concept and an unwelded triangle soup could never close into a solid.

A mesh file that isn't a closed solid — one with holes — still loads and is returned **as a display-only surface**, with a warning, so a host can show what's wrong with it. It has no solid, so it can't be used in a boolean. See [3D Primitives](Language-3D-Primitives#when-the-mesh-isnt-a-closed-solid).

The warning names what is actually wrong, rather than just "not manifold":

```
WARNING: import: mesh is not a closed solid (4 boundary edges); drawing the
object as an open surface rather than a solid -- nothing is patched.
hull() can still use its points, but it cannot take part in
union/difference/intersection. Try import(..., repair=true)
```

### Repairing a broken mesh

`repair=true` makes a best-effort attempt to turn a broken 3D mesh into a
solid, and reports what it changed:

```openscad
difference() {
    import("scanned-part.stl", repair=true);
    cylinder(h=20, d=4);
}
```

```
WARNING: import: repaired the mesh -- 12 vertices welded, 1 hole filled (7 triangles)
```

In order: coincident vertices are welded, degenerate and duplicate faces
dropped, the winding made consistent and turned outward, boundary loops
filled, and zero-area faces stripped. Welding comes first because it decides
which edges are shared — unwelded duplicates split one shared edge into two
boundary edges, which is the usual reason a mesh that looks closed isn't.

Stripping a zero-area face is not just a deletion. Its three corners are
collinear, so one sits between the other two; removing the face would leave
that middle vertex on the interior of its neighbor's edge and open a gap,
so the neighbor is split there to keep the surface closed. Nothing moves —
the split point already lay on that edge.

A zero-area face whose corners are not all distinct is simpler: two of them
occupy the same point, so its two long edges already run between the same
pair of points and the faces either side meet as soon as it is gone.

If it improves the mesh without closing it, you get both messages: what it
did, and what remains.

`tolerance=` sets how far apart two vertices may be and still be welded
into one, exactly as it does for [`mesh_repair`](#mesh_repair) — the same
question answered the same way in both places. It defaults to `GRID_FINE`
(2⁻²⁰, about `9.5e-7`); raise it when a scan's vertices have drifted further
apart than that, and read [Choosing a tolerance](#choosing-a-tolerance)
first, because the same watertight-but-ugly trade applies here.

```openscad
import("scanned-part.stl", repair=true, tolerance=0.001);
```

> **`repair` is not an OpenSCAD parameter.** OpenSCAD warns `variable "repair" not specified as parameter`
> and imports the mesh unrepaired, which is why it's off by default. Guard it with
> `supported_feature("mesh-repair")`. Repair is also
> best-effort: a hole with a tangled boundary can be filled with geometry
> that is watertight but not what you wanted. Check the result.

SVG support covers `<path>` (every command, elliptical arcs included), `<polygon>`, `<polyline>`, `<line>`, `<rect>`, `<circle>` and `<ellipse>`, with nested `transform=` attributes. Shapes inside `<defs>` are drawn only where a `<use>` places them.

### As an expression

> **Extension**: feature name `expr-import`. Upstream `import()` produces geometry only. Detect it with [`supported_feature("expr-import")`](Language-Extensions#feature-detection), which is `0` where it is missing.

```openscad
data  = import("config.json");        // object / list / scalar
vnf   = import("part.stl");           // [ [verts…], [faces…] ]
paths = import("outline.svg");        // [ [[x,y], …], … ]
```

| Extension | Value |
|---|---|
| `.json` | Objects become [objects](Language-Functions#objects), arrays become lists, `null` becomes `undef` |
| `.stl` `.obj` `.off` `.3mf` | A VNF: `[vertices, faces]` |
| `.svg` `.dxf` | A region: a list of closed paths |
| `.scad` | The library as one object, its names never colliding with yours: see [Libraries as objects](Language-Extensions#libraries-as-objects) |

Using `import("x.json")` as a geometry statement draws nothing and prints OpenSCAD's "Unsupported file format" error — JSON returns data, not geometry.

**The SVG filters work here too**, which is how you get a *region* for one part
of a drawing and then do region algebra on it:

```openscad
include <BOSL2/std.scad>

cut = import("panel.svg", id = "outline");      // a region
echo(region_area(cut));
linear_extrude(3) region(offset(cut, r = -1));  // inset it, then extrude
```

That is the shortest route from an SVG to path data you can compute with: no
`render()`, no index resolving — `import()` hands back closed paths directly.

---

## `surface`

<img src="images/lang/surface.png" width="240">

*`sin(r)/r` as a 25×25 `.dat`, at `scale([1,1,1.5])`. The resolution is the file's, not `$fn`'s — and the skirt down to a base just below the lowest point is why this is a solid rather than a sheet.*

```openscad
surface(file, center = false, invert = false)
```

Builds a closed solid from a heightmap.

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `file` | 1st | — | `.dat` text matrix or an image file |
| `center` | 2nd | `false` | Center the result on X and Y. Only a real `true` counts |
| `invert` | named only | `false` | Images only: negate the heights, so bright is low |

```openscad
surface("terrain.dat", center=true);
scale([1,1,0.2]) surface("heightmap.png", center=true, invert=true);
```

**`.dat` format** — whitespace-separated numbers, one row per line. Blank lines and lines beginning with `#` are ignored. The **first line is `y = 0`**, matching OpenSCAD; a short row is padded with `0`; a value that isn't a number warns and the surface draws nothing.

**Images** — a PNG (recognized by its signature, whatever its name) gives each pixel the height `100 × (0.2126R + 0.7152G + 0.0722B) / 65535`, from 16-bit channels; `invert` negates that height, as upstream OpenSCAD does since its fix #6949 (the 2026.02 release still offsets it by 100 instead). JPEG, BMP and GIF are read too, by extension.

**The solid** — each grid cell is four triangles meeting at a center point at the cell's average height, and the walls drop to a flat base **1 below the lowest height** (for a `.dat`, below `min(lowest, 1)`, so all-positive data still stands on `z = 0`). A file that can't be read gives OpenSCAD's warning and draws nothing; the rest of the model is still built.

---

## `children`

Emits the geometry passed to a user module. See [Syntax → Children](Language-Syntax#children) for the full description.

```openscad
children()            // all children
children(0)           // the first
children([1:3])       // a range
children([0, 2])      // a selection
children(separate=true)  // spliced in as separate statements
$children             // how many child statements were given
```

`separate=true` is what makes `difference() children(separate=true)` subtract children 1..n from child 0 — see [Syntax → separate=true](Language-Syntax#separatetrue--children-as-separate-statements).

---

## `intersection_for`

<img src="images/lang/intersection-for.png" width="240">

*The example further down: four bars at 0°, 45°, 90° and 135°, ghosted with `%` for the picture. The solid core is the only volume all four share.*

```openscad
intersection_for (var = range) { ... }
```

Iterates like `for`, but intersects the results instead of unioning them. **Every child statement of every iteration is its own operand**, as in OpenSCAD: `intersection_for (i = [0:1]) { a(i); b(i); }` is `a(0) ∩ b(0) ∩ a(1) ∩ b(1)`, not `(a(0) ∪ b(0)) ∩ (a(1) ∪ b(1))` — wrap a body in `union() { ... }` to get the second.

```openscad
intersection_for (a = [0:45:135])
    rotate([0, 0, a]) cube([100, 20, 20], center=true);
```

---

## `render`

`render` does two different jobs depending on where you write it.

```openscad
render(convexity = 1) { ... }        // statement — draws, as in OpenSCAD
obj = render() { ... };              // expression — MEASURES, draws nothing
```

### As a statement

Accepted for OpenSCAD compatibility and passes its children through unchanged. In OpenSCAD it forces full CSG evaluation of a subtree during the OpenCSG preview; the evaluator always builds the full CSG, so there is nothing for this to do. `convexity` is accepted and ignored.

### As an expression — measuring your own geometry

> **Extension**: feature name `render-expr`, level `2` (the object carries `_type`). Detect it with [`supported_feature("render-expr")`](Language-Extensions#feature-detection). Unlike most extensions, it changes what *parses*, and **no guard can help with that**: OpenSCAD reads the whole file before running any of it, so a file holding this form anywhere, even inside an `if` that never runs, does not load there at all. A library that must also load in OpenSCAD uses [`render_module()`](Language-Extensions#render_module) instead, which is an ordinary function call.

In expression position, `render()` builds its children's geometry, measures it, and **discards the geometry** — nothing is drawn. It evaluates to an [object](Language-Functions#objects) holding both the measurements and the mesh itself.

This is the only way a script can inspect geometry it has just built. Those numbers only exist *after* the CSG runs, and the language otherwise has no way to reach them.

```openscad
part = render() difference() {
    cube([60, 40, 20], center = true);
    cylinder(h = 40, r = 12, center = true, $fn = 48);
};

echo(part.volume);        // 38978
echo(part.genus);         // 1  -- one through-hole
echo(part.boundingbox);   // [[-30, -20, -10], [30, 20, 10]]

polyhedron(part);         // the mesh goes straight back in
```

#### Keys

The keys come in this order, and `echo()` prints them in it.

For 3D geometry:

| Key | Meaning |
|---|---|
| `_type` | Always `"geom"`, so a script can tell a measurement from any other object |
| `vertices` | List of `[x, y, z]` points |
| `faces` | List of index lists, **clockwise from outside** — the [`polyhedron`](Language-3D-Primitives#polyhedron) convention |
| `vnf` | `[vertices, faces]` as one list, the shape BOSL2 functions take |
| `volume` | Enclosed volume |
| `area` | Surface area |
| `genus` | Topological genus — `0` for a ball, `1` for one through-hole |
| `boundingbox` | `[[minx, miny, minz], [maxx, maxy, maxz]]` |
| `dim` | `3` |

(`vnf` comes last, after `dim`.)

For 2D geometry:

| Key | Meaning |
|---|---|
| `_type` | `"geom"` |
| `vertices` | List of `[x, y]` points |
| `paths` | List of index lists, one closed contour each — the [`polygon`](Language-2D-Primitives#polygon) convention |
| `area` | Enclosed area |
| `perimeter` | Total contour length |
| `boundingbox` | `[[minx, miny], [maxx, maxy]]` |
| `dim` | `2` |

When there is no geometry at all, you get the 3D key set with `dim` `0`, the measurements `0`, empty `vertices` and `faces`, and `boundingbox` `undef` — not an empty box, which would poison any arithmetic done with it.

#### It never draws, anywhere

Because nothing is drawn, the rule is the same at top level, in a module body, in a function body, in a list comprehension and in a ternary. In particular **function purity survives**, so a fit check works:

```openscad
function fits(r) = (render() { sphere(r, $fn = 32); }).volume < 1000;

if (fits(5)) sphere(5, $fn = 32);
```

#### Two things that will catch you out

**`render` is a reserved word.** It cannot be used as a variable, module, function, argument or member name. This is not a stylistic choice: the parser cannot otherwise tell `render(` in expression position apart from an ordinary function call, and the ambiguity would silently reinterpret every function call in every expression. BOSL2 is unaffected.

**Braces are required.** A bare call swallows the semicolon that should end your assignment:

```openscad
obj = render() { cube(1); };            // OK
obj = render() difference() { … };      // OK — ends in }
obj = render() cube(1);                 // PARSE ERROR
```

This falls out of OpenSCAD's own grammar — `cube(1);` *is* the child statement, semicolon included — so the assignment is left unterminated.

#### Notes

- `genus` is Manifold's, for the whole result. A cube with a **sealed internal cavity** reports `-1`, not `0`, because its boundary has two separate surfaces. A through-hole reports `1`.
- The mesh is always built, even if you only read `.volume`. Building it costs one small allocation per vertex and per face; the measurements themselves are essentially free.
- Geometry built for measurement is never drawn and never appears in an export, but it *is* real CSG work — a measurement of an expensive model costs what drawing it would. It does go into the geometry cache, so a later real render of the same subtree can reuse it.
- A closed mesh that is inside out is turned right side out (with a warning) when it is built, so `volume` is not negative for one.

---

## `echo`

```openscad
echo(...)              // statement
echo(...) expr         // expression form — passes expr through
```

Prints its arguments, through the host's echo callback (the command-line tool writes them to its output), as `ECHO: ...`.

```openscad
echo("width =", w, "height =", h);
echo(str("computed: ", v));

function f(x) = echo("f called with", x) x * 2;   // trace a function
```


---

## `assert`

```openscad
assert(condition, message)          // statement
assert(condition, message) expr     // expression form
```

Stops the evaluation with an error carrying `message` when `condition` is false.

```openscad
assert(wall > 0, "wall thickness must be positive");

function safe_div(a, b) = assert(b != 0, "divide by zero") a / b;

module gear(teeth) {
    assert(teeth >= 4, "need at least 4 teeth");
    // ...
}
```

A host with an error hook installed (the CLI's `--debug` REPL, BelfrySCAD's debugger) stops at the failing line with the whole call stack intact, rather than just printing an error.

---

## `breakpoint`

```openscad
breakpoint(condition = true)
```

**Extension.** Pauses an attached debugger at this point in the source: it calls the host's debug hook unconditionally, bypassing whatever step or breakpoint-line filtering the hook applies. With no debug hook installed it does nothing at all, so it is safe to leave in a file. A `condition` that is given and false skips the pause. It has no feature name; OpenSCAD warns `Ignoring unknown module 'breakpoint'` and carries on.

```openscad
for (i = [0:100]) {
    breakpoint(i == 57);        // stop only on the interesting iteration
    place_part(i);
}
```

This is often easier than a conditional breakpoint set in a debugger, because the condition is written in the model's own language and has access to every variable in scope. The command-line tool's `--debug` REPL honors it.

---

## See also

- [Language Reference](Language-Reference)
- [Modifier Characters](Language-Modifier-Characters)
