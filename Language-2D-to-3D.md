# 2D to 3D

Turning 2D shapes into solids, and solids back into 2D shapes.

---

## `linear_extrude`

<img src="images/lang/linear-extrude.png" width="220"> <img src="images/lang/linear-extrude-twist.png" width="220">

*A plain extrude, and the same square with `twist=90`.*

```openscad
linear_extrude(height = 100, v = [0, 0, 1], scale = 1, center = false, twist = 0,
               slices, segments, convexity)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `height` | 1st | `100` | Length of the extrusion. `h` is accepted as an alias |
| `v` | 2nd | `[0, 0, 1]` | Direction to extrude along — see below |
| `scale` | 3rd | `1` | Top-face scale — a number or exactly `[x, y]`; anything else warns and is 1 |
| `center` | 4th | `false` | `true` centers the extrusion on its own midpoint. Only a real boolean counts |
| `twist` | 5th | `0` | Total rotation in degrees from bottom to top |
| `slices` | 6th | auto | Number of layers; raise for smoother twists |
| `segments` | 7th | auto | Splits each outline edge into this many pieces so a twisted or unevenly scaled side bends instead of cutting a corner; `0` turns the splitting off |
| `convexity` | | | Preview hint; accepted for compatibility and has no effect |

The positional order is OpenSCAD's own, so `linear_extrude(10, [1, 0, 1])` means
the same in both programs.

```openscad
linear_extrude(10) square(20, center=true);
linear_extrude(height=10, center=true) circle(5);
linear_extrude(height=30, twist=180, slices=60) square([10,2], center=true);
linear_extrude(height=20, scale=0)   square(10, center=true);   // pyramid
linear_extrude(height=20, scale=[2,0.5]) circle(5);
```

A negative `twist` rotates the other way. `scale=0` collapses the top face to a point.

### Extruding along a vector: `v`

`v` tilts the extrusion: the top face is the bottom one moved along `v`, so a
square becomes a slanted prism rather than a box. How far it goes:

- with `height` given, `v` sets only the **direction** and the extrusion is `height` long;
- without `height`, it is `v`'s own length;
- with neither, `100` straight up.

```openscad
linear_extrude(v=[10, 0, 20]) square(5);           // top face lands at [10, 0, 20]
linear_extrude(height=10, v=[1, 0, 1]) square(5);  // 10 long, at 45°
```

`twist`, `scale` and `center` all work along the slanted axis; `center` moves
the solid back by half of the whole vector. A vector pointing downward
(negative Z) extrudes nothing.

---

## `rotate_extrude`

<img src="images/lang/rotate-extrude.png" width="240">

```openscad
rotate_extrude(angle = 360, start, convexity)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `angle` | 1st | `360` | Sweep angle in degrees about the Z axis. `a` is accepted as an alias |
| `start` | 2nd | `0`, or `180` with no `angle` | Angle the sweep starts from, measured from +X |
| `convexity` | | | Preview hint; accepted for compatibility and has no effect |

The 2D child is swept around the Z axis. **It must lie entirely on one side of the Y axis.** A profile at `x ≤ 0` is swept where it lies, like one at `x ≥ 0`. One that crosses the axis cannot be revolved: OpenSCAD's error is printed, that `rotate_extrude()` draws nothing, and the rest of the model still renders.

```
ERROR: Children of rotate_extrude() may not lie across the Y axis (Range of X coords for all children [-1.00 : 2.00])
```

```openscad
// A torus
rotate_extrude($fn=64) translate([20, 0]) circle(5, $fn=32);

// A half-revolved profile
rotate_extrude(angle=180) polygon([[5,0],[10,0],[10,20],[5,15]]);
```

`$fn` / `$fa` / `$fs` control the number of steps around the sweep.

### Where the sweep starts: `start`

The sweep runs from `start` to `start + angle`. A negative `angle` sweeps
clockwise; one outside −360…360 becomes a full turn; `angle=0` draws nothing,
and an `angle` that is not a number is a full turn.

```openscad
// A quarter turn from 45° to 135°
rotate_extrude(angle=90, start=45) translate([5, 0]) square(2);
```

With **no `angle` and no `start`**, a full turn starts at **180°** (the −X
axis), as in OpenSCAD. You only see the difference with an odd `$fn`: the
facets then sit half a step round from where a start of 0 puts them, and
OpenSCAD's own `DEPRECATED:` note is printed, since a future OpenSCAD will
start at 0 instead. Write `start=0` or `start=180` to choose for yourself
and silence it.

> Positional arguments follow OpenSCAD 2026.02: `rotate_extrude(90, 45)` is
> `angle=90, start=45`. Older OpenSCAD builds (2022.08 checked) read the first
> positional argument as a DXF filename, so name `angle` if the script must run
> there.

---

## `roof`

> Feature name **`roof-op`** — `supported_feature("roof-op")` is `1` here. `roof()` is experimental in OpenSCAD (`--enable=roof`); here it is always available. Both of OpenSCAD's methods are implemented: `"voronoi"` (the default) and `"straight"`, neither using CGAL.

```openscad
roof(method = "voronoi")
```

Raises a 2D shape into a roof-like solid: every point of the outline rises at 45°, meeting in ridges along the shape's medial axis. Useful for chamfers, pyramidal caps, and self-supporting overhang treatments.

| `roof() square([30,18], center=true);` | a cross-shaped outline |
|:---:|:---:|
| <img src="images/lang/roof.png" width="250"> | <img src="images/lang/roof-complex.png" width="250"> |

A rectangle gives the familiar hipped roof — a ridge down the middle, the ends sloping in. Anywhere the outline is more involved, the ridges follow the medial axis and valleys appear where two slopes meet, which is what the cross on the right shows.

Text is where that gets interesting, since a letter is all branching strokes and holes:

```openscad
roof() offset(r=2)
    text("R", size=60, font="Helvetica:style=Bold",
         halign="center", valign="center");
```

<img src="images/lang/roof-letter.png" width="300">

Every stroke gets its own ridge down the middle; the ridges **branch** where
strokes meet, at the shoulder and where the leg leaves the bowl. The counter —
the hole in the bowl — is an outline too, so it slopes *inward* from its own
edge and the roof falls away on both sides of it.

It also shows the height rule below at work. That letter is about 54 × 64, but
its roof peaks at only **9.6**, because the peak is set by the thickest *stroke*
and not by the letter's size. Scaling the text up doesn't change that ratio;
thickening it with `offset()` does, which is why the example fattens the glyph
before roofing it — an unmodified light-weight font roofs almost flat.

Height is not a parameter and cannot be one: every face rises at exactly 45°, so a roof is exactly as tall as the **radius** of the largest circle that fits inside the outline. Measured:

| outline | inradius | peak |
|---|---|---|
| `square([30,18])` | 9 | 9 |
| `square([40,10])` | 5 | 5 |
| `circle(d=20)` | 10 | 9.99 — the tessellated polygon's inradius, just under the true one |

A circle therefore roofs into a cone, and a long thin rectangle into a low ridge however long it is.

### `method="straight"`

The default roof rises from every **point** of the outline, so it rounds off
over a reflex (inward) corner. `method="straight"` is the straight skeleton:
every **edge** of the outline rises as one flat 45° face, and the faces meet in
straight ridges and valleys. On a convex outline the two are the same; on a
concave one the straight roof is all flat facets, and lower over an inside
corner. An L-shape with 2-unit arms:

| method | peak | faces |
|---|---|---|
| `"voronoi"` | 1.17 | curved fans around the inside corner |
| `"straight"` | 1 | one flat face per edge |

The straight roof matches OpenSCAD's: same volume, height and vertices.
OpenSCAD crashes on some outlines whose pieces touch along an edge; this
handles those too.

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `method` | named only | `"voronoi"` | `"voronoi"` or `"straight"`; anything else warns and uses `"voronoi"`. `$fa`/`$fs` set how finely the voronoi roof's curved faces are split, with OpenSCAD's clamping warnings |

```openscad
roof() square(20, center=true);          // a pyramid
roof() offset(r=3) square([40,20], center=true);

// Chamfer the top of an extrusion
union() {
    linear_extrude(10) square(20, center=true);
    translate([0,0,10]) roof() square(20, center=true);
}
```

Holes in the input shape are handled correctly and produce interior valleys.

`$fa` / `$fs` control how finely curved sections of the roof are discretised.

---

## `projection`

The one that goes the other way: it takes a **3D solid and returns a 2D shape** — the shadow it would cast on the XY plane, seen from directly above.

| `projection()` | `projection(cut=true)` |
|:---:|:---:|
| <img src="images/lang/projection.png" width="250"> | <img src="images/lang/projection-cut.png" width="250"> |
| the whole silhouette from above | only what crosses `z = 0` |

*The solid is drawn lifted clear so its 2D result is visible underneath; the projection itself is of the unlifted shape.*

```openscad
projection(cut = false)
```

Every other module on this page turns a 2D shape into a solid. This is the inverse, and the result is 2D — you can `offset()` it, `linear_extrude()` it, or export it as SVG/DXF, but you cannot treat it as a solid without extruding it first.

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `cut` | named only | `false` | `true` takes the cross-section at `z = 0`; `false` takes the shadow |

```openscad
// Silhouette from above
projection() rotate([45,0,0]) cube(10, center=true);

// Cross-section through the middle
projection(cut=true) translate([0,0,-5]) sphere(10);

// Turn a slice back into a plate
linear_extrude(2) projection(cut=true) my_model();
```

**`cut=false`** — the default — is the shadow: the outline of the solid seen looking straight down Z, flattened with no perspective, as if lit by parallel light from directly above. Height is irrelevant: a tall thin spike and a flat plate of the same footprint project identically. Overhangs are included, so the shadow can be far wider than the shape stands on — an upward-flaring cone `cylinder(h=10, d1=6, d2=20)` casts a shadow of area **312**, while its slice at the base is **28**.

**`cut=true`** is not a shadow at all but a **slice**: only material actually intersecting the `z = 0` plane is kept. That is what you want for cross-sections and 2D drawings. Move the model through Z to take the slice somewhere else — `projection(cut=true) translate([0,0,-5]) part()` cuts the part at `z = 5`.

The two coincide only for a prism standing on the plane.

---

## See also

- [2D Primitives](Language-2D-Primitives) — what you extrude
- [`offset()`](Language-Transformations#offset) — shrink or grow the profile before extruding
- [Special Variables](Language-Special-Variables) — `$fn` / `$fa` / `$fs` govern every curve here
