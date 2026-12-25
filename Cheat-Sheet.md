# Cheat Sheet

Every statement, function and special variable on one page, with its arguments. Each links to its full description.

**†** marks an [extension](Language-Extensions): it isn't in OpenSCAD, or is only experimental there. Each has a name that [`supported_feature()`](Language-Extensions#feature-detection) accepts, so a script can check for it before using it.

## Syntax

| | |
|---|---|
| `var = value;` | [Variable](Language-Syntax#variables). Assigned once; the last assignment in a scope wins |
| `var = cond ? a : b;` | [Conditional](Language-Syntax#operators) |
| `var = function (x) x + 1;` | [Function literal](Language-Syntax#function-literals) |
| `f = function cos;`  `f = function_ref("cos");` † | [A named function as a value](Language-Extensions#functions-and-modules-as-values) |
| `m = module box;`  `m = module_ref("box");`  `m = module (s) { cube(s); };` † | [A module as a value](Language-Extensions#functions-and-modules-as-values); call it as `m(2);` |
| `module name(a, b = 2) { ... }` | [Module](Language-Syntax#modules) |
| `function name(a, b = 2) = expr;` | [Function](Language-Syntax#functions) |
| `include <file.scad>` | [Run](Language-Syntax#include-and-use) the file's statements here, as if pasted in |
| `use <file.scad>` | [Import](Language-Syntax#include-and-use) only its modules and functions |
| `// …`  `/* … */` | [Comments](Language-Syntax#comments) |

## Operators

| | |
|---|---|
| `+ - * / % ^` | [Arithmetic](Language-Syntax#operators). `*` on vectors is the dot product, and multiplies matrices |
| `\| & ~ << >>` | [Bitwise](Language-Syntax#bitwise-operators) or, and, not, shifts, on whole numbers |
| `< <= == != >= >` | Comparison |
| `&& \|\| !` | Logical |
| `v[i]`  `s[i]`  `v.x` `v.y` `v.z`  `obj.key` | [Index](Language-Syntax#indexing) a list or string, or read an object's key. Out of range is `undef`, not an error |

## Values and lists

| | |
|---|---|
| `undef`  `true`  `false`  `PI` | Constants |
| `[a, b, c]`  `[start : end]`  `[start : step : end]` | List, [range](Language-Syntax#for) |
| `[for (i = range) expr]` | [List comprehension](Language-Syntax#list-comprehensions) |
| `[for (i = range) if (cond) expr]` | …with a filter |
| `[for (init; cond; next) expr]` | …C-style |
| `[for (v = list) each v]` | …flattening one level ([`each`](Language-Syntax#each)) |
| `[for (i = range) let (k = i * 2) k]` | …with a `let` |

## Flow control

| | |
|---|---|
| `if (cond) { ... } else { ... }` | [Branch](Language-Syntax#if--else) |
| `for (i = [0 : 5]) { ... }` | [Loop](Language-Syntax#for), one copy per value, unioned |
| `for (i = [...], j = [...]) { ... }` | Nested loop |
| `intersection_for (i = [...]) { ... }` | [Loop](Language-Other-Modules#intersection_for), intersecting the copies |
| `let (a = 1, b = a * 2) { ... }` | [Local names](Language-Syntax#let), as a statement or an expression |
| `assert(cond, message)` | [Stop](Language-Other-Modules#assert) with an error when `cond` is false. Also an expression: `assert(cond, msg) expr` |
| `echo(...)` | [Print](Language-Other-Modules#echo) through the host's echo callback. Also an expression: `echo(...) expr` |
| `breakpoint(cond = true)` † | [Pause](Language-Other-Modules#breakpoint) an attached debugger here |

## 2D

| | |
|---|---|
| `circle(r = 1)`  `circle(d = …)` | [Circle](Language-2D-Primitives#circle) |
| `square(size = 1, center = false)`  `square([w, h], …)` | [Square or rectangle](Language-2D-Primitives#square) |
| `polygon(points, paths = undef)` | [Polygon](Language-2D-Primitives#polygon), with holes given by `paths` |
| `text(text, size = 10, font, halign, valign, spacing, direction, language, script, em)` | [Text](Language-2D-Primitives#text) |
| `import("file.svg"/"file.dxf", …)` | [2D import](Language-Other-Modules#import) |
| `projection(cut = false)` | [Flatten](Language-2D-to-3D#projection) a 3D shape to 2D |
| `offset(r = …)`  `offset(delta = …, chamfer = false)` | [Grow or shrink](Language-Transformations#offset) a 2D shape, or † a solid |
| `fill()` | [Fill](Language-Other-Modules#fill) a 2D shape's holes |

## 3D

| | |
|---|---|
| `cube(size = 1, center = false)`  `cube([w, d, h], …)` | [Cube or box](Language-3D-Primitives#cube) |
| `sphere(r = 1)`  `sphere(d = …)` | [Sphere](Language-3D-Primitives#sphere) |
| `sphere(r, style = "orig"/"aligned"/"stagger"/"octa"/"icosa")` † | [How it is tessellated](Language-Extensions#spherestyle) |
| `cylinder(h = 1, r = 1, center = false)` | [Cylinder](Language-3D-Primitives#cylinder) |
| `cylinder(h, r1, r2, …)`  `cylinder(h, d = …)`  `cylinder(h, d1, d2, …)` | Cone, or by diameter |
| `polyhedron(points, faces)` | [Polyhedron](Language-3D-Primitives#polyhedron) |
| `polyhedron(vnf)`  `polyhedron(obj)` † | …from a BOSL2 VNF or a [`render()` object](Language-Extensions#polyhedron-from-a-vnf-or-object) |
| `import("file.stl", convexity, center, repair = false, tolerance)` | [3D import](Language-Other-Modules#import): STL, OBJ, OFF, AMF, 3MF (`repair`, `tolerance` †) |
| `surface(file, center = false, invert = false)` | [Heightmap](Language-Other-Modules#surface) from a data file or image |
| `levelset(f, bounds, isovalue, edge)` † | [Implicit surface](Language-Extensions#levelset) from a function or a field of values |

## 2D to 3D

| | |
|---|---|
| `linear_extrude(height, v = [0, 0, 1], center, twist, scale, slices, segments, convexity)` | [Straight extrusion](Language-2D-to-3D#linear_extrude) |
| `rotate_extrude(angle = 360, start, convexity)` | [Spin](Language-2D-to-3D#rotate_extrude) around the Z axis |
| `roof(method = "voronoi")` | [Roof](Language-2D-to-3D#roof) over a 2D shape |

## Transformations

| | |
|---|---|
| `translate([x, y, z])` | [Move](Language-Transformations#translate) |
| `rotate([x, y, z])`  `rotate(a)`  `rotate(a, [x, y, z])` | [Rotate](Language-Transformations#rotate) in degrees: about each axis, about Z, or about an axis |
| `scale([x, y, z])` | [Scale](Language-Transformations#scale) |
| `resize([x, y, z], auto = false)` | [Resize](Language-Transformations#resize) to a size; `0` keeps that axis, unless `auto` |
| `mirror([x, y, z])` | [Mirror](Language-Transformations#mirror) across the plane with this normal |
| `multmatrix(m)` | [Apply](Language-Transformations#multmatrix) a 4×4, 4×3 or 3×3 matrix |
| `color("name"/"xkcd:name"/"#rrggbb"/[r, g, b, a], alpha = 1)` | [Color](Language-Transformations#color) |
| `hull()` | [Convex hull](Language-Other-Modules#hull) of the children |
| `minkowski()` | [Minkowski sum](Language-Other-Modules#minkowski): round or grow a shape by another |
| `minkowski_difference()` † | [Erode](Language-Extensions#minkowski_difference) the first child by the rest |

## Boolean operations

| | |
|---|---|
| `union() { ... }` | [Union](Language-Boolean-Operations#union) |
| `difference() { ... }` | [Subtract](Language-Boolean-Operations#difference) every other child from the first |
| `intersection() { ... }` | [Keep](Language-Boolean-Operations#intersection) only what all children share |

## Children and modules

| | |
|---|---|
| `children()`  `children(i)`  `children([a : b])`  `children([i, j])` | [All, one, a range or a selection](Language-Other-Modules#children) of a module's children |
| `children(separate = true)` † | [Spliced in as separate statements](Language-Extensions#childrenseparatetrue): `difference() children(separate=true);` subtracts children 1… from child 0 |
| `$children` | [How many](Language-Special-Variables#module-context-children-parent_modules) child statements were given |
| `parent_module(n)`  `$parent_modules` | [Name](Language-Functions#other) of the module `n` levels up, and how deep the nesting is |

## Mesh tools

| | |
|---|---|
| `render(convexity = 1) { ... }` | [Build](Language-Other-Modules#render) the children's geometry now |
| `obj = render() { ... };` † | [Measure](Language-Extensions#render-as-an-expression) the children without drawing them: `obj.volume` `area` `genus` `boundingbox` `vertices` `faces` `vnf` `dim` |
| `obj = render_module("name", args…);` `render_module(lib.mod.name, args…)` † | [The same measurement](Language-Extensions#render_module) of one module call, as a plain function call that parses in OpenSCAD |
| `simplify(tolerance) { ... }` † | [Fewer triangles](Language-Extensions#simplify), moving the surface at most `tolerance` |
| `mesh_repair(tolerance) { ... }` † | [Weld and close](Language-Extensions#mesh_repair) a broken mesh |
| `alpha_wrap(alpha, offset) { ... }` † | [Shrink-wrap](Language-Extensions#alpha_wrap) the children in one closed skin, bridging gaps narrower than about `2*alpha`; `points=` wraps a point cloud instead |
| `profile_time("label") { ... }`  `x = profile_time("label") expr;` † | [Time](Language-Extensions#profile_time) the script and geometry inside |
| `export_as("name") { ... }` † | [Name the part](Language-Extensions#export_as) as its own object in an exported 3MF, OBJ or AMF |

## Modifier characters

| | |
|---|---|
| `*` | [Disable](Language-Modifier-Characters): as if commented out |
| `!` | [Show only](Language-Modifier-Characters) this subtree |
| `#` | [Highlight](Language-Modifier-Characters): still part of the model, and tagged for the host to draw highlighted |
| `%` | [Background](Language-Modifier-Characters): tagged for display only, left out of every operation and of export |

## Mathematical functions

| | |
|---|---|
| `abs(x)` `sign(x)` `ceil(x)` `floor(x)` `round(x)` | [Rounding and sign](Language-Functions#mathematical) |
| `sqrt(x)` `pow(b, e)` `exp(x)` `ln(x)` `log(x)` | Powers and logs (`log` is base 10) |
| `min(a, b, …)` `min(list)` `max(…)` | Smallest, largest |
| `norm(v)` `cross(a, b)` | Vector length, cross product |
| `sin(°)` `cos(°)` `tan(°)` `asin(x)` `acos(x)` `atan(x)` `atan2(y, x)` | [Trigonometry](Language-Functions#trigonometry), in degrees |
| `rands(min, max, count, seed)` | [Random numbers](Language-Functions#rands) |
| `lookup(key, [[k, v], …])` | [Interpolate](Language-Functions#lookup) in a table |
| `linear_solve(A, b)` † | [Solve](Language-Extensions#linear_solve) `A·x = b`; returns an object with `x`, `det` and `singular` |

## String and list functions

| | |
|---|---|
| `str(…)` `chr(n)` `chr([n, …])` `ord(c)` | [To a string](Language-Functions#strings-and-lists), and between characters and codes |
| `len(x)` `concat(a, b, …)` | Length, joining lists |
| `search(match, table, num_returns = 1, index = 0)` | [Find](Language-Functions#search) a value or string |

## Type checks

| | |
|---|---|
| `is_undef(x)` `is_bool(x)` `is_num(x)` `is_string(x)` `is_list(x)` `is_function(x)` `is_object(x)` `is_module(x)` † | [Type tests](Language-Functions#type-checks). `is_undef()` is also the silent way to test whether a variable exists |

## Objects

| | |
|---|---|
| `object(key = value, …)` † | [An object](Language-Functions#objects) of named values, read as `obj.key` or `obj["key"]` |
| `object(base, [["key", value], ["drop"]])` † | [A copy](Language-Functions#deriving-one-object-from-another) with keys added, changed or removed |
| `has_key(obj, "key")` | Whether a key exists |
| `data = import("file.json");` † | [Read](Language-Extensions#import-in-expressions) a JSON, STL or SVG file as a value |
| `b = import("BOSL2/std.scad");` † | [A library as an object](Language-Extensions#libraries-as-objects): `b.cuboid(10);` `b.cyl(h=1, r=1)` `b.UP`, or `b.mod.` / `b.fn.` / `b.val.` |
| `object(x = 0, f = function() self.x)` † | [A method](Language-Extensions#self): a literal read off an object has it as `self` |

## Fonts and DXF

| | |
|---|---|
| `textmetrics(text, size, font, …)` `fontmetrics(size, font)` | [Measure](Language-Functions#font-functions) text, or a font |
| `dxf_dim(file, layer, name)` `dxf_cross(file, layer)` | [Read a dimension or crosshair](Language-Functions#reading-a-dxf-drawing) from a DXF drawing |

## Other functions

| | |
|---|---|
| `version()` `version_num()` | [OpenSCAD version](Language-Functions#other) this language matches |
| `fragments(r)` | [Sides](Language-Functions#other) a circle of radius `r` gets from `$fn`/`$fa`/`$fs` |
| `supported_feature("name")` † | [Level](Language-Extensions#feature-detection) of a named extension, or `0` |

## Special variables

| | |
|---|---|
| `$fn` `$fa` `$fs` | [Curve resolution](Language-Special-Variables#resolution-fn-fe-fa-fs): fixed count, minimum angle, minimum length |
| `$fe` † | Largest distance a curve may stray from the true circle (experimental in OpenSCAD) |
| `$t` | [Animation](Language-Special-Variables#animation-t) time, `0` unless the host sets it |
| `$vpt` `$vpr` `$vpd` `$vpf` | [Viewport](Language-Special-Variables#viewport-vpt-vpr-vpd-vpf) translation, rotation, distance, field of view, when the host supplies them |
| `$preview` | [`false`](Language-Special-Variables#preview-preview) unless the host sets it for a preview |
| `$export_name` † | [Default export filename](Language-Special-Variables#export-name-export_name), when the host supports it |
| `$_SUPPORTED_FEATURE` † | [`true`](Language-Special-Variables#feature-detection-_supported_feature) wherever `supported_feature()` exists. Check it first: `!is_undef($_SUPPORTED_FEATURE) && supported_feature("…")` |
| `$_BELFRYSCAD` † | [The evaluator's version](Language-Special-Variables#which-evaluator-_belfryscad), `[major, minor, patch]` |
| `$name = value;` | [Your own](Language-Special-Variables#defining-your-own): passed down to every module called from here |

---

The full reference is in [Language Reference](Language-Reference), and every extension, with examples, in [Language Extensions](Language-Extensions).
