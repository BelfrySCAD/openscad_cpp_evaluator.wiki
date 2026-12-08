# Transformations

Every transformation applies to all of its children, which are implicitly unioned. They work on both 2D shapes and 3D solids unless noted.

Arguments follow OpenSCAD's rules exactly. One a transform can't use (`translate(5)`, `scale([2])`, a NaN offset) is **ignored**, with OpenSCAD's warning, rather than half-applied. A transform whose final matrix holds NaN or infinity **removes** its children (`Transformation matrix contains Not-a-Number and/or Infinity - removing object.`).

**2D shapes and 3D transforms.** A 2D shape moved out of the XY plane — `translate([0,0,5])`, `rotate([30,0,0])` — keeps that placement for display (the 2D body carries the out-of-plane part of its transform beside its contours). Every 2D operation (`union`, `offset`, `hull`, `linear_extrude`, …) sees it projected back onto the plane, as OpenSCAD's render does: rows and columns x, y and translation of the matrix, z dropped. A transform whose projection is singular — a quarter turn about X, `scale([0, 1])` — removes the shape with OpenSCAD's warning, `Scaling a 2D object with 0 - removing object`.

```openscad
translate([10,0,0]) cube(5);            // one child, no braces needed

translate([10,0,0]) {                   // several children
    cube(5);
    sphere(3);
}
```

---

## `translate`

```openscad
translate(v)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `v` | 1st | `[0,0,0]` | Offset vector `[x, y, z]` or `[x, y]`; anything else is ignored with a warning |

```openscad
translate([10, 0, 5]) cube(5);
translate([10, 20])   square(5);
```

---

## `rotate`

```openscad
rotate(a)              // Euler angles, or a single angle about Z
rotate(a, v)           // angle a about arbitrary axis v
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `a` | 1st | `0` | A number (degrees about Z) or `[x, y, z]` Euler angles |
| `v` | 2nd | — | Rotation axis; when given, `a` must be a number |

Angles are in **degrees**. Euler rotations are applied X, then Y, then Z.

```openscad
rotate(45)              cube(5);     // 45° about Z
rotate([0, 0, 45])      cube(5);     // same
rotate([90, 0, 0])      cube(5);     // tip onto its side
rotate(45, [1, 1, 0])   cube(5);     // 45° about the diagonal axis
```

---

## `scale`

```openscad
scale(v)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `v` | 1st | `1` | A number (uniform), or `[x, y, z]` / `[x, y]` factors; anything else is ignored with a warning |

```openscad
scale(2)            cube(5);
scale([1, 2, 0.5])  cube(5);
```

A negative factor mirrors along that axis.

---

## `mirror`

```openscad
mirror(v)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `v` | 1st | `[1, 0, 0]` | Normal of the mirror plane, which passes through the origin. `[0, 0, 0]` leaves the object unchanged |

```openscad
mirror([1, 0, 0]) translate([10,0,0]) cube(5);   // reflected across the YZ plane
```

`mirror()` does not keep the original — combine with `union` if you want both:

```openscad
module both() { children(); mirror([1,0,0]) children(); }
both() translate([10,0,0]) cube(5);
```

---

## `multmatrix`

```openscad
multmatrix(m)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `m` | 1st | identity | A 4×4 (or 4×3 / 3×3) affine transformation matrix |

```openscad
// shear along X proportional to Z
multmatrix([[1, 0, 0.5, 0],
            [0, 1, 0,   0],
            [0, 0, 1,   0],
            [0, 0, 0,   1]])
    cube(10);
```

Missing entries come from the identity matrix, so a 3×3 or a short row works as you would hope (`multmatrix([[2,0],[0,3]])` scales X by 2 and Y by 3, leaving Z). If the bottom-right entry is not `1`, the whole matrix is divided by it, as in OpenSCAD — so `[...,[0,0,0,2]]` halves the object. The rest of a projective fourth row is ignored.

---

## `resize`

```openscad
resize(newsize, auto = false)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `newsize` | 1st | — | Target bounding-box size `[x, y, z]` |
| `auto` | 2nd | `false` | Proportionally scale the axes left at `0` |

Scales the children so their bounding box matches `newsize`. A component of `0` — or a negative one — leaves that axis unscaled, unless `auto` says otherwise. `newsize` must be a list (`resize(10)` is ignored). Works on 2D shapes too, using X and Y.

```openscad
resize([30, 0, 0]) sphere(5);      // stretched along X only
resize([30, 10, 5]) cube(1);
```

### `auto`

`auto` scales the axes you left at `0` instead of leaving them alone. `true` applies to all three axes; a list applies element-wise.

```openscad
resize([20, 0, 0], auto = true) cube(5);              // 20 × 20 × 20 — all scaled by 4
resize([20, 0, 0], [false, true, false]) cube(5);     // 20 × 20 ×  5 — only Y follows
```

The factor comes from whichever axis asked for the **largest** new size — not the first one you specified:

```openscad
resize([20, 30, 0], true) cube([5, 10, 20]);
// X: 20/5 = 4    Y: 30/10 = 3    Z: auto → 3 (Y's factor, since 30 > 20)
// → 20 × 30 × 60
```

With no axis specified at all, `auto` has nothing to derive a factor from and the call is a no-op.

---

## `color`

```openscad
color(c = [1,1,1,1], alpha = 1)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `c` | 1st | white | A color name, a `#`-hex string, `[r,g,b]` or `[r,g,b,a]` |
| `alpha` | 2nd | `1` | Opacity, 0–1. Ignored when `c` is a 4-element list |

Components are 0–1, not 0–255.

```openscad
color("red")            cube(5);
color("SteelBlue")      cube(5);
color("#3366ff")        cube(5);
color("#36f")           cube(5);     // 3-digit shorthand
color([1, 0, 0])        cube(5);
color([1, 0, 0, 0.25])  cube(5);     // translucent
color("green", 0.5)     cube(5);
```

Names are case-insensitive: every CSS color name (plus `rebeccapurple`), and the 949 names of the xkcd color survey written `xkcd:<name>` (`color("xkcd:dark mint")`), as in OpenSCAD. Hex is `#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa`, alpha last.

An inner `color()` overrides an outer one. Color is carried into export by 3MF, AMF, OBJ (with a `.mtl`), PLY, VRML and X3D; STL and OFF are geometry only. As in OpenSCAD, a face that a `difference()` cuts takes the color of the child that cut it, or OpenSCAD's cut-face green when that child has no color. A host can ask for the minuend's color on cut faces instead (`keepMinuendColor`, a viewer option rather than a language feature).

---

## `offset`

<img src="images/lang/offset.png" width="220">

```openscad
offset(r = ...)         // rounded offset
offset(delta = ..., chamfer = false)    // straight offset
```

A 2D shape or, as an [extension](Language-Extensions#offset-of-a-solid), a solid.

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `r` | 1st | `1` | Radial offset — outside corners are rounded |
| `delta` | 2nd | — | Straight offset — outside corners stay sharp, however acute |
| `chamfer` | 3rd | `false` | With `delta`, cut the corners off instead of extending them. Only a real `true` counts |

Positive values grow the shape, negative values shrink it.

```openscad
offset(2)       square(10);      // same as offset(r = 2)
offset(r = 2)   square(10);      // rounded corners
offset(delta = 2)  square(10);   // sharp, mitred corners
offset(delta = 2, chamfer = true) square(10);
offset(r = -1)  square(10);      // inset

// A 1 mm wall
difference() { offset(r=1) circle(10); circle(10); }
```

`r` wins if both are given, with OpenSCAD's warning. A bare `offset()` — or one whose `r` is not a number — means `offset(r = 1)`, not a pass-through.

### Offsetting a solid

<img src="images/lang/offset-3d.png" width="260">

The same three modes work on a 3D child: every face moves the distance along its normal, `delta`
keeps edges and corners sharp, `chamfer = true` cuts them flat, and `r` rounds them.

```openscad
offset(delta = 2)                 block();   // sharp
offset(delta = 2, chamfer = true) block();   // edges cut flat
offset(r = 2, $fn = 24)           block();   // rounded
offset(delta = -1) my_part();               // shrink: thin walls vanish
```

The first real child decides whether the offset is 2D or 3D, as for a boolean; a child of the
other kind is ignored with a warning. OpenSCAD has no 3D offset and ignores a solid here, so see
[the extension](Language-Extensions#offset-of-a-solid) for details and how to guard a script.

---

## See also

- [Boolean Operations](Language-Boolean-Operations)
- [Modifier Characters](Language-Modifier-Characters) — `#` `%` `!` `*`
