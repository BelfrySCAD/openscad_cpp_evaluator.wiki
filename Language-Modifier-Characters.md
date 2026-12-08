# Modifier Characters

Four single-character prefixes change how a statement takes part in the model. They are debugging tools; remove them before exporting.

```openscad
difference() {
    cube(20, center=true);
    #cylinder(h=30, r=6, center=true);     // show the cutter
}
```

| Prefix | Name | What the evaluator does |
|---|---|---|
| `*` | disable | The statement is never evaluated and produces nothing |
| `!` | show only | This subtree becomes the whole model |
| `#` | highlight | Built and used normally, and tagged so the host can draw it highlighted |
| `%` | background | Built, tagged as background, and left out of every operation and of export |

The evaluator returns every body with a **role**: `Normal`, `Highlight`, `Background`, `ShowOnly` or `HighlightGhost`. The roles say what each body *is*; how a host draws them (OpenSCAD and BelfrySCAD draw `#` in translucent pink and `%` as a translucent grey ghost) is the host's choice.

---

## `*` — disable

```openscad
union() {
    cube(10);
    *sphere(8);        // as if commented out
}
```

Equivalent to commenting the statement out, but it stays syntactically part of the file — handy for toggling a branch on and off without disturbing the surrounding structure or breaking a `difference()`'s operand order. A disabled statement is not an operand at all: `intersection() { cube(10); *sphere(8); }` is the cube.

---

## `!` — show only

```openscad
difference() {
    cube(20, center=true);
    !cylinder(h=30, r=6, center=true);     // just the cylinder
}
```

Makes the marked subtree **the whole model**. Everything else goes: its siblings, and every operation wrapped around it. So the example above gives the bare cylinder, not the cylinder somehow differenced; `translate([50,0,0]) !cube(5);` puts the cube at the origin; and `linear_extrude(10) !circle(10);` gives a 2D circle, because the extrude is an ancestor and ancestors are discarded.

`!` works at any depth, not just at the top level. `#` and `%` bodies inside the marked subtree keep their own roles.

**Only one `!` counts.** With several, the first in the source wins and the evaluator warns `More than one Root Modifier (!)`, as OpenSCAD does.

---

## `#` — highlight

<img src="images/lang/highlight.png" width="240">

*The example below, as BelfrySCAD draws it. The cylinder cuts the cube — the hole is there — and is drawn again in pink over the top, including the part of it that sticks out into thin air.*

```openscad
difference() {
    cube(20, center=true);
    #translate([0,0,5]) cylinder(h=30, r=6);
}
```

The subtree still takes part in the model exactly as it would without the marker — this is the key difference from `%`. Its bodies carry the `Highlight` role.

When an operation (`difference`, `intersection`, `hull`, …) merges a `#` operand into its result, the evaluator also returns a copy of the operand beside the result, with the role `HighlightGhost`, so the host can still show where the operand sits. That copy is for display only: it is never an operand of an enclosing operation and is never exported. A `#` body that nothing merges stays an ordinary `Highlight` body and is exported like any other geometry.

This is the everyday tool for debugging a `difference()` that isn't removing what you expected.

---

## `%` — background

<img src="images/lang/background.png" width="240">

*The example below, as BelfrySCAD draws it. The plate is ghosted and is not part of the model: it does not union with the part, and it will not appear in an export.*

```openscad
%cube([100, 100, 1], center=true);        // a reference plate
translate([0,0,10]) my_part();
```

The subtree is evaluated and returned with the `Background` role, but is **excluded from every operation** — `union`, `difference`, `intersection`, `hull`, `minkowski`, the extrusions and `offset()` all ignore it — and it is not exported. A `%` child is not an operand at all, so in `difference() { %a; b; c; }` the minuend is `b`.

Use it for reference geometry: a build-plate outline, the mating part your bracket has to clear, an envelope you must stay inside.

---

## Interaction with export

`%` and `*` geometry is never exported, and neither is a `HighlightGhost` copy. `#` geometry **is** exported, exactly as it would be without the `#`: the highlight is only a role. So a `#`-marked cutter in a `difference()` is cut away in the file, not added to it: `difference() { cube(2); #translate([1,1,1]) cube(2); }` exports a volume of 7, as OpenSCAD does. `!` restricts the export to the shown subtree, since it restricts the model itself.

If an export comes out missing parts or containing an unexpected extra, search the source for stray modifier characters first.
