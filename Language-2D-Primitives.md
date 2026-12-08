# 2D Primitives

2D shapes live in the XY plane. They can be combined with the same boolean and transform operations as solids, but a 2D shape and a 3D solid can't be combined: in an operation that mixes them, the first child decides, and the others are dropped with OpenSCAD's warnings. At the top level both kinds can sit side by side; the 2D-only export formats (SVG, PDF, DXF) refuse a model that is not all 2D.

Bad arguments follow OpenSCAD: a size or radius that isn't a number (or exactly two numbers) keeps the default of `1`, with a warning; a size of zero or less draws nothing; `center` counts only as a real `true`. A `polygon()` point that isn't two finite numbers becomes `[0, 0]`, and a path index that isn't a number or is out of range is skipped. Each is reported with OpenSCAD's message, at the same level OpenSCAD uses — a bad point is an `ERROR:` line — and none of them stops the script.

A 2D shape becomes a solid via [`linear_extrude`, `rotate_extrude` or `roof`](Language-2D-to-3D).

---

## `circle`

<img src="images/lang/circle.png" width="220">

```openscad
circle(r = 1)
circle(d = ...)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `r` | 1st | `1` | Radius |
| `d` | named only | — | Diameter; overrides `r` |

```openscad
circle(10);
circle(d=20, $fn=64);
circle(5, $fn=6);        // a hexagon
```

Low `$fn` values give regular polygons — `$fn=3` a triangle, `$fn=6` a hexagon, and so on.

---

## `square`

<img src="images/lang/square.png" width="220">

```openscad
square(size = 1, center = false)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `size` | 1st | `1` | A number (a square) or `[x, y]` (a rectangle) |
| `center` | 2nd | `false` | `true` centers on the origin |

```openscad
square(10);
square([10, 20]);
square([10, 20], center=true);
```

| `square([20,14])` | `square([20,14], center=true)` |
|:---:|:---:|
| <img src="images/lang/sq-origin.png" width="250"> | <img src="images/lang/sq-center-origin.png" width="250"> |

Same rule as [`cube`](Language-3D-Primitives#cube): by default a corner is at the origin and the shape fills the +X+Y quadrant.

---

## `polygon`

<img src="images/lang/polygon.png" width="220">

```openscad
polygon(points, paths = undef)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `points` | 1st | — | List of `[x, y]` vertices |
| `paths` | 2nd | `undef` | List of index lists, each a closed contour |

With no `paths`, the points form one closed contour in order.

```openscad
polygon([[0,0], [10,0], [10,10], [0,10]]);

// A square with a square hole
polygon(
    points = [[0,0],[20,0],[20,20],[0,20],  [5,5],[15,5],[15,15],[5,15]],
    paths  = [[0,1,2,3], [4,5,6,7]]
);
```

**Fill rule.** Polygons are filled with the even-odd rule, matching OpenSCAD: the interior is filled regardless of contour winding direction, and a contour nested inside another becomes a hole. This means clockwise-wound polygons — which some libraries produce, notably BOSL2's `teardrop2d()` — fill correctly rather than coming out empty.

`convexity` is accepted and ignored; it is only a hint for OpenSCAD's OpenCSG preview, which the evaluator does not have.

---

## `text`

<img src="images/lang/text.png" width="240">

*Three `text()` calls. The Arabic is joined and runs right to left, and the Devanagari carries its conjunct and matras — both are HarfBuzz shaping the string, not glyphs placed one after another.*

```openscad
text(text = "", size = 10, font = "", halign = "left", valign = "baseline", spacing = 1,
     direction = "", language = "", script = "", em)
```

| Argument | Positional | Default | Meaning |
|---|---|---|---|
| `text` | 1st | `""` | The string to render |
| `size` | 2nd | `10` | Font size in mm — roughly the height of a capital letter |
| `font` | 3rd | `""` | Font specification, e.g. `"Liberation Sans:style=Bold"` — see [Fonts](#fonts) |
| `halign` | named only | `"left"` | `"left"`, `"center"`, `"right"` |
| `valign` | named only | `"baseline"` | `"baseline"`, `"bottom"`, `"center"`, `"top"` |
| `spacing` | named only | `1` | Letter-spacing multiplier |
| `direction` | named only | `""` | `"ltr"`, `"rtl"`, `"ttb"`, `"btt"` |
| `language` | named only | `""` | e.g. `"en"`, `"ar"` |
| `script` | named only | `""` | e.g. `"latin"`, `"arabic"` |
| `em` | named only | | Font size as the em square, in mm — use instead of `size` |

Only the first three are positional — that is what OpenSCAD itself accepts, so
`text("Hi", 10, "Liberation Sans")` works and `text("Hi", 10, "…", "center")`
does *not* center anything. Note that [`textmetrics()`](Language-Functions#textmetrics)
differs: it takes all of its arguments positionally.

```openscad
linear_extrude(2) text("Hello", size=12, halign="center", valign="center");
linear_extrude(2) text("Bold", font="Helvetica:style=Bold");
```

### `size` or `em`

`size` is not the font's em size: OpenSCAD has always scaled it by 100/72,
which happens to make it close to the height of a capital letter, and years
of models depend on that. `em` sets the em square directly, the way a word
processor's point size does (`em = size × 100/72`):

```openscad
text("Hi", em=10);     // the same as text("Hi", size=7.2)
```

Give one or the other. With both, `size` is ignored with a warning. `em` is
new in OpenSCAD too, from 2026.11. The same argument works on
[`textmetrics()` and `fontmetrics()`](Language-Functions#font-functions).

The result is an ordinary 2D shape — extrude it, offset it, subtract it, or use it as a boolean operand like any other.

Text is shaped with HarfBuzz, so `direction`, `language` and `script` are
honored and complex scripts — Arabic, Hebrew, Devanagari — shape and join
correctly, provided a font on your machine has the glyphs.

Use [`textmetrics()` and `fontmetrics()`](Language-Functions#font-functions) to measure text before laying it out.

### Fonts

`font=` takes OpenSCAD's (fontconfig's) spec syntax, `"Family:style=Style"`, and is matched against the fonts installed on the system the same way on every platform; the evaluator does its own matching rather than calling fontconfig. A family that matches nothing falls back to **Liberation Sans**, which is built into the evaluator in all four styles (Regular, Bold, Italic, Bold Italic) and is also the default. [`fontmetrics()`](Language-Functions#fontmetrics)'s `font` key reports which font was actually used, which is the way to check a `font=` that did not do what you expected. A host can supply its own font provider instead.

---

## See also

- [`offset()`](Language-Transformations#offset) — grow, shrink or round a 2D shape
- [`projection()`](Language-2D-to-3D#projection) — flatten a solid back to 2D
- [`import()`](Language-Other-Modules#import) — load SVG or DXF as a 2D shape
