# Special Variables

Names beginning with `$` are **dynamically scoped**: unlike an ordinary variable, a `$` variable set in a module call is visible inside that module and everything it calls, but not outside it.

```openscad
sphere(10, $fn = 64);        // applies to this call and its descendants

module part() { sphere(5); }
part($fn = 32);              // $fn reaches inside part()
```

Any `$`-prefixed named argument to any call — built-in or user-defined — merges into the dynamic context for that call and its children.

At the start of a run the evaluator defines `$fn = 0`, `$fa = 12`, `$fs = 2`, `$t = 0`, `$preview = false`, `$_SUPPORTED_FEATURE = true` and `$_BELFRYSCAD`. A host can seed any other `$` name, or override these, before the script runs (`Evaluator::evaluate()`'s `viewportParams`). A value seeded that way is told apart from one the script assigned itself, so a host can see afterwards which of them the script set.

---

## Resolution: `$fn`, `$fe`, `$fa`, `$fs`

These decide how finely circles, spheres, cylinders, revolves, `offset(r=)`, twisted extrusions and text are faceted.

| Variable | Default | Meaning |
|---|---|---|
| `$fn` | `0` | Fixed number of fragments. When > 0 it overrides the other three |
| `$fe` | unset | Most a curve may stray from the true circle, measured along a radius. When set it overrides `$fa`/`$fs` |
| `$fa` | `12` | Minimum angle per fragment, in degrees |
| `$fs` | `2` | Minimum length per fragment, in model units |

The exact rule for a curve of radius `r`:

```
if $fn > 0:        segments = ceil(max(3, $fn))
else if $fe set:   segments = ceil( π / acos(1 - $fe/r) )      (5 once $fe/r ≥ 0.191)
otherwise:         segments = ceil( max( 5, min( 360/$fa, 2·π·r/$fs ) ) )
```

So there are never fewer than 5 fragments in automatic mode, or 3 with an explicit `$fn`. A fractional `$fn` rounds up. `$fa` or `$fs` below `0.01` — zero, negative, or not a number at all — is clamped to `0.01` with OpenSCAD's warning (`$fa too small - clamping to 0.010000`), and a negative `$fn` is `0` with one too. An arc — `rotate_extrude(angle=)` — gets its share of the full circle's count. [`fragments(r)`](Language-Functions#other) returns the count a circle of radius `r` would get, so a script building its own curves can match the built-in ones.

**`$fe`** sizes facets by how far they may cut inside the true curve, so small and large curves come out equally smooth *to the eye* rather than equally many-sided: `$fe = 0.01` keeps every chord within 0.01 mm of its circle. It also sets how finely `linear_extrude(twist=)` is sliced. `$fe` is upstream OpenSCAD's too, but there it is experimental (`--enable=discretization-by-error`) and ignored without the flag; here it always applies. It is not predefined: read it with `is_undef($fe)`, which is silent, not bare. Feature name `discretization-by-error`.

```openscad
sphere(10);                     // default: 30 fragments
sphere(10, $fn = 6);            // a low-poly gem
sphere(10, $fn = 128);          // smooth, slow

$fa = 1; $fs = 0.4;             // global high quality
$fe = 0.01;                     // or: no facet more than 0.01 inside the curve
```

**Practical advice.** Set `$fa`/`$fs` globally for the whole model and leave `$fn` unset. `$fn` gives every curve the same fragment count regardless of size, so a 1 mm fillet gets as many facets as a 100 mm barrel — wasteful on one and coarse on the other. Reach for `$fn` only when you want a specific polygon (`circle(5, $fn=6)` for a hexagon) or to keep a `minkowski()` operand cheap.

Low values while modeling and high values before export is a common workflow — a single variable at the top of the file makes it a one-character edit:

```openscad
draft = true;
$fa = draft ? 6 : 1;
$fs = draft ? 1 : 0.3;
```

---

## Animation: `$t`

| Variable | Default | Meaning |
|---|---|---|
| `$t` | `0` | Animation time, `0 ≤ $t < 1` |

The evaluator sets `$t` to `0`. Animation is the host's job: it runs the script once per frame, seeding `$t` each time. OpenSCAD's convention, which BelfrySCAD follows, is `$t = step / steps` for `step` in `0 … steps−1`, so the cycle reaches `1 − 1/steps` and never `1`, which keeps `rotate([0,0,$t*360])` from stuttering as it wraps.

```openscad
rotate([0, 0, $t * 360]) translate([20,0,0]) sphere(3);

// Ping-pong instead of looping
z = 20 * (1 - abs(2*$t - 1));
translate([0,0,z]) cube(5, center=true);
```

With no host seeding it, `$t` is `0`.

---

## Viewport: `$vpt`, `$vpr`, `$vpd`, `$vpf`

OpenSCAD's camera variables. The evaluator does **not** define them: they exist only when the host seeds them, typically from its camera at the start of a run, so a model can read where the user is looking. With no host supplying them, reading one warns `Ignoring unknown variable "$vpt"` and gives `undef`; test with `is_undef($vpt)`, which is silent.

| Variable | Meaning |
|---|---|
| `$vpt` | Camera target `[x, y, z]` |
| `$vpr` | Camera rotation `[x, y, z]` in degrees; the Y component is roll |
| `$vpd` | Camera distance from the target |
| `$vpf` | Field of view in degrees |

```openscad
// A label that always faces the viewer
rotate([$vpr[0], $vpr[1], $vpr[2]])
    linear_extrude(0.5) text("front", size=5, halign="center");

// Level of detail based on zoom
$fn = $vpd < 100 ? 96 : 24;
```

**Assigning them** at the top level is how a script asks for a camera, as in OpenSCAD. The evaluator just records the assignment; moving the camera is up to the host. Because a seeded value is distinguishable from an assigned one (see above), a host can follow the script's camera only when the script actually set it, and leave the user's own navigation alone otherwise.

---

## Module context: `$children`, `$parent_modules`

| Variable | Meaning |
|---|---|
| `$children` | Number of child **statements** passed to the current module call |
| `$parent_modules` | Number of modules on the call stack, counting the current one: `1` inside a module called from top level. Undefined at top level |

```openscad
module maybe_wrap() {
    if ($children > 1) union() children();
    else children(0);
}

module debug_depth() { echo("nested", $parent_modules, "deep"); }
```

`$children` counts statements in the `{ }` block, **not** the geometries they produce:

```openscad
mod() { if (false) sphere(); }     // $children is 1, even though nothing is emitted
mod() { for (i=[0:9]) cube(1); }   // $children is 1, even though 10 cubes are emitted
```

A forwarded `children()` is one statement too — so `mod() { children(); }` gives `$children == 1` however many shapes are behind it, exactly as in OpenSCAD.

The one exception is [`children(separate=true)`](Language-Syntax#separatetrue--children-as-separate-statements), which splices the forward in as one statement per child, so `$children` counts them:

```openscad
mod() { children([0:2], separate=true); }   // $children is 3
```

That is an [extension](Language-Extensions#childrenseparatetrue) and the only place `$children` differs from OpenSCAD.

This is exactly OpenSCAD's rule, and it is what makes the common library idiom work:

```openscad
module attach_or_not() {
    base();
    if ($children > 0) translate([0,0,10]) children(0);
}
```

---

## Preview: `$preview`

**`false`** unless the host sets it.

The evaluator has no preview mode of its own — every run builds the full CSG — so by default the branch guarded by `$preview` is the one that never runs:

```openscad
if ($preview) fast_stand_in(); else the_real_thing();   // the real thing, by default
```

A host that offers a quick Preview beside a full Render, as OpenSCAD's F5 and F6 do, seeds `$preview = true` for the preview. BelfrySCAD does; the command-line tool and the Python bindings leave it `false` unless asked.

It is defined rather than left `undef` on purpose. Against `undef` the common `$preview ? cheap : real` idiom would take the real branch by accident rather than by rule, and warn about an unknown variable on the way.

---

## Export name: `$export_name`

> **Extension**, implemented by the **host**: feature name `export-name`. [`supported_feature("export-name")`](Language-Extensions#feature-detection) is `1` in every build of the evaluator, but the evaluator itself neither seeds nor reads `$export_name`. Needing no evaluator support is the point: any `$` name can be seeded, and read back after the run.

The convention, as BelfrySCAD implements it: the host seeds `$export_name` before the script runs with the input file's name, minus its extension, and uses its final value as the default filename for an export. The script can change it:

```openscad
// saved as bracket.scad
echo($export_name);                          // "bracket"

width = 40;
$export_name = str("bracket_", width);       // the export is offered as "bracket_40"
```

That makes the exported filename a property of the model rather than something to retype — a parametric part can name itself after the parameters it was built with.

### Characters that survive

A host turns the value into a filename. BelfrySCAD's rule, which another host should follow so a script means the same everywhere: letters, digits, spaces, underscore, dash, plus and period are kept, and spaces at either end are dropped. **Everything else becomes an underscore**, one per character, so the length still reads:

```openscad
$export_name = "Lid / Rev 3 (final)";        // -> Lid _ Rev 3 _final_
```

Both path separators, `/` and `\`, are included in that, so the name can never point somewhere else — `"../../etc/passwd"` becomes `.._.._etc_passwd`.

### The details

| | |
|---|---|
| A file never saved | Seeds `"Untitled"` |
| Set to `""`, or to nothing usable | Falls back to the file's own name |
| Set to a number | Stringified — `42` gives `"42"`, not `"42.0"` |

**The evaluator's own command-line tool does not seed it**, so there `$export_name` is undefined: reading it warns and gives `undef`, although `supported_feature("export-name")` is `1`. A script that may run under such a host should read it as `is_undef($export_name) ? "default" : $export_name`.

Because top-level assignments are hoisted, an `echo($export_name)` anywhere in the file reports the *final* value, not the seeded one.

---

## Feature detection: `$_SUPPORTED_FEATURE`

> **Extension**, but deliberately not an implementation-specific *name*.

`true` wherever [`supported_feature()`](Language-Extensions#feature-detection) can be called. It names the capability rather than the implementation, so any evaluator adding that function is meant to set this too.

```openscad
if (!is_undef($_SUPPORTED_FEATURE) && supported_feature("simplify-op"))
    simplify(0.05) children();
else
    children();
```

Check it *before* calling the function — you cannot safely call something you do not know exists.

Wrap it in `is_undef()` and that guard is **silent in OpenSCAD**: `is_undef()` is the one way to read an unknown variable there without a warning, and `&&` short-circuits so the unknown function is never called. A bare `if ($_SUPPORTED_FEATURE && …)` works too, but costs one warning line.

---

## Which evaluator: `$_BELFRYSCAD`

> **Extension.** Not part of upstream OpenSCAD. Named after BelfrySCAD, the app the evaluator was written for.

The evaluator's own version (openscad_cpp_evaluator's, not the host app's), as `[major, minor, patch]` — the same shape [`version()`](Language-Functions#other) uses:

```openscad
echo($_BELFRYSCAD);        // [1, 61, 0]
```

OpenSCAD leaves it undefined, which is the point — it is how a script tells where it is running:

```openscad
if ($_BELFRYSCAD == undef)
    echo("running in OpenSCAD -- extensions unavailable");
```

That works in both, because an unknown `$`-variable is `undef` rather than an error there. Reading it plainly does print `WARNING: Ignoring unknown variable "$_BELFRYSCAD"` in OpenSCAD — use `is_undef($_BELFRYSCAD)` instead and there is no warning at all.

For *what this build can do* rather than which build it is, ask [`supported_feature()`](Language-Extensions#feature-detection) instead — a version number is a poor proxy for a capability, and `$_SUPPORTED_FEATURE` above is the portable way to reach it.

---

## Defining your own

Any `$`-prefixed name works and gets dynamic scoping, which is the standard way to pass a setting down through a deep call tree without threading it through every module signature:

```openscad
module frame() {
    $wall = 2;
    panel();          // sees $wall = 2
}
module panel() { cube([50, 50, $wall]); }
```

By convention libraries prefix theirs, e.g. BOSL2's `$tags`, `$anchor`, `$slop`. Names starting `$_` are conventionally private.
