# Python API

```bash
pip install openscad-cpp-evaluator
```

```python
import openscad_cpp_evaluator as oce
```

Python 3.12 or newer; NumPy is a dependency. Everything below is importable
from the top-level package. Every example on this page was run against the
1.61.0 wheel from PyPI; where the source has moved on since, the difference is
noted.

See [Library Overview](Library-Overview) for the pipeline and the threading
rules, and [Embedding Topics](Embedding-Topics) for longer explanations.

- [Evaluator](#evaluator)
- [Results](#results)
- [Mapping picks to source](#mapping-picks-to-source)
- [Errors](#errors)
- [Cancelling](#cancelling)
- [ManifoldCache](#manifoldcache)
- [Profiling](#profiling)
- [Coverage](#coverage)
- [Debugging](#debugging)
- [Export](#export)
- [Fonts](#fonts)
- [Parsing and formatting](#parsing-and-formatting)
- [Mesh utilities](#mesh-utilities)

## Evaluator

```python
Evaluator(echo_fn=None, debug_hook=None, error_break_fn=None, return_hook=None,
          manifold_cache=None, profile=False, fast_continue_signal=None, coverage=False,
          keep_minuend_color=False, flat_preview_height=1.0, cancel_signal=None)
```

| Argument | Meaning |
|---|---|
| `echo_fn` | Called with each output line: `ECHO: ...`, `WARNING: ...`, `PROFILE: ...`. See [when it is called](#when-echo_fn-is-called). |
| `debug_hook` | Turns on the debugger path; see [Debugging](#debugging). |
| `error_break_fn`, `return_hook`, `fast_continue_signal` | Debugger callbacks; only used together with `debug_hook`. |
| `manifold_cache` | A `ManifoldCache` to share between evaluations. |
| `profile` | Fill `profile_result` with per-call-site timing. |
| `coverage` | Fill `coverage_result` with what ran. |
| `keep_minuend_color` | `difference()` paints the faces a subtrahend exposes in the minuend's colour instead of the subtrahend's. A viewer option. |
| `flat_preview_height` | Thickness of the slab a top-level 2D shape is drawn as in the returned bodies. 1.0 is OpenSCAD's preview height; a viewer may pass something thinner. Export (`geometry`) always uses 1.0. |
| `cancel_signal` | A `CancelSignal`; see [Cancelling](#cancelling). |

```python
evaluate(source_path, viewport_params=None, generate=True, strict_commas=False)
    -> (bodies, id_to_node)
```

| Argument | Meaning |
|---|---|
| `source_path` | Path of a `.scad` file. There is no string form: write the source to a file (a temporary one is fine), which also gives `include`/`use` a directory to resolve against. |
| `viewport_params` | A dict seeding `$`-variables before the script runs: `$t`, `$vpt`, `$vpr`, `$vpd`, `$vpf`, `$preview`, or names of your own. Values may be `bool`, `int`/`float`, `str`, or (nested) lists/tuples of those; anything else becomes `undef`. |
| `generate` | `False` stops after the resolve pass: the script runs completely, with all its output and errors, but no geometry is built; `bodies`, `id_to_node` and `csg_tree` come back empty. |
| `strict_commas` | Make a trailing comma in a call's argument list or a `let`/`for` assignment list a syntax error, as OpenSCAD 2021.01 did. `[2, 4,]` and `module m(a, b,)` stay legal. |

`$preview` is `false` unless you seed it. To get OpenSCAD's preview (F5)
behaviour, pass `{"$preview": True}`.

The same `Evaluator` object can be used for several `evaluate()` calls; each call
builds a fresh evaluator internally. After a call, the object also holds:

| Attribute | Contents |
|---|---|
| `geometry` | Opaque handle to the evaluated bodies, kept in C++, for `export_model()`. Only exists after the first `evaluate()`; `None` after a debugger run. `len(geometry)` and `geometry.is_empty()` work. |
| `csg_tree` | The CSG tree: a list of nodes with `.kind`, `.params` (plain Python values), `.is_builtin`, `.children`. Format it with `format_csg_tree()`. |
| `dyn` | Every `$`-variable visible at top level after the run, as a dict. |
| `dyn_explicit` | The set of those names the script assigned itself, as opposed to only being seeded or defaulted. |
| `profile_result` | A `ProfileResult`, or `None` when `profile=False`. |
| `coverage_result` | A dict, or `None` when `coverage=False`. |

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator

Path("box.scad").write_text(
    'module part(s) { cube(s); }\n'
    'echo("hi", x=1);\n'
    'part(10);\n'
    'translate([20,0,0]) color("red") sphere(5);\n')

lines = []
ev = Evaluator(echo_fn=lines.append)
bodies, id_to_node = ev.evaluate("box.scad", {"$preview": True, "$t": 0.25})

print(lines)                          # ['ECHO: "hi", x = 1']
print(len(bodies))                    # 2
print(bodies[1].color)                # (1.0, 0.0, 0.0, 1.0)
print(ev.dyn["$t"], "$t" in ev.dyn_explicit)   # 0.25 False
```

### When `echo_fn` is called

- **Plain path** (no `debug_hook`): output is collected in C++ and passed to
  `echo_fn`, line by line, in batches during the run: at most every 50 ms,
  when the next line arrives or at the evaluator's next cancellation check.
  The rest is passed before `evaluate()` returns; if the run fails, the lines
  it produced are passed first, and then `EvalError` is raised. Raising from
  `echo_fn` stops the run within about 50 ms: `evaluate()` then raises
  `EvalError` with your exception's message, chained from it, which is how a
  host stops after N warnings. (Before 1.63.0, `echo_fn` was called only
  after the run, and could not stop it.)
- **Debugger path** (`debug_hook` set): `echo_fn` is called live, as each line
  is produced, on the evaluating thread.

## Results

`bodies` is a list of `ColoredBody`:

| Field | Meaning |
|---|---|
| `body` | The mesh: `body.to_mesh()` returns an object with NumPy arrays (see below); `body.is_empty()`. |
| `color` | `(r, g, b, a)` floats 0 to 1, or `None` when no `color()` applies: draw it in your theme's default colour. |
| `role` | `"normal"`, `"highlight"` (`#`), `"highlight_ghost"` (the see-through copy of a `#` operand an operation consumed: drawing only), `"background"` (`%`), or `"show_only"` (`!`: when present, the other bodies are dropped). |
| `flat_preview` | `True` for a top-level 2D shape, drawn as a slab `flat_preview_height` thick. |
| `tri_colors` | `None`, or a `(num_triangles, 4)` `float32` array when a boolean merged differently-coloured operands. Rows `[-1, -1, -1, 1]` and `[-2, -2, -2, 1]` mean "the theme's default colour" and "the theme's cut-face colour". |
| `section` | Always `None` in Python (2D shapes arrive already extruded). |

`body.to_mesh()` has the same attributes as a `manifold3d` mesh:

| Attribute | Shape and type |
|---|---|
| `vert_properties` | `(num_verts, num_prop)` `float32`; the first three columns are x, y, z |
| `tri_verts` | `(num_tris, 3)` `uint32` |
| `run_original_id` | `(num_runs,)` `uint32`: the `originalID` of each run of triangles |
| `run_index` | `(num_runs + 1,)` `uint32`: run *i* is `tri_verts.ravel()[run_index[i]:run_index[i+1]]`, three entries per triangle |
| `num_prop` | `int` |

These are plain arrays, not `manifold3d` objects: the extension has its own
statically linked Manifold, and its objects must never be mixed with the
`manifold3d` package's. `to_renderable_bodies(bodies)` exists for older code
and returns its argument unchanged.

## Mapping picks to source

`id_to_node` maps each `originalID` to a node with:

- `position`: where the geometry was produced, with `.origin` (file), `.line`
  and `.column` (1-based), and `.start_offset`/`.end_offset` (0-based offsets
  of the node's whole span in the source).
- `call_sites`: the calls that led there, innermost first. Each frame has the
  same position attributes plus `.is_module` (`False` for a function call). It
  is empty for geometry written at top level.
- `call_site`: the innermost frame, or `None`.

The producing node is often inside a library: with BOSL2 included even a plain
`cube()` is produced inside BOSL2. Walk `call_sites` outwards to find the frame
in the file the user is editing.

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator

src = 'module part(s) { cube(s); }\npart(10);\ntranslate([20,0,0]) sphere(5);\n'
Path("pick.scad").write_text(src)
bodies, id_to_node = Evaluator().evaluate("pick.scad")

for b in bodies:
    mesh = b.body.to_mesh()
    for oid in mesh.run_original_id:
        node = id_to_node[int(oid)]
        made_by = src[node.position.start_offset:node.position.end_offset]
        call = node.call_site
        written = src[call.start_offset:call.end_offset] if call else made_by
        print(f"{made_by!r} (line {node.position.line}), written as {written!r}")
# 'cube(s);' (line 1), written as 'part(10);'
# 'sphere(5);' (line 3), written as 'sphere(5);'
```

## Errors

`evaluate()` raises `EvalError` for everything that stops a run: a syntax
error, a missing file, a runtime error (`assert`, a type error, recursion), a
cancel (`"Render cancelled"`), or a debugger stop (`"Debugging stopped."`).
`str(e)` is the formatted text: `ERROR: ... in file F, line N` with `TRACE:`
lines, or for a syntax error `Syntax error in F at line L, column C:` with the
line and a caret.

`ParseError` is raised by the parsing functions (`parse`, `parse_ast`,
`parse_ast_string`, `format_source`), **not** by `evaluate()`. To tell a syntax
error from a runtime error before evaluating, call `parse()` first.

Warnings are not exceptions; they arrive through `echo_fn` as `WARNING: ...`.

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator, EvalError

Path("fail.scad").write_text('echo("before");\nassert(false, "boom");\n')
lines = []
try:
    Evaluator(echo_fn=lines.append).evaluate("fail.scad")
except EvalError as e:
    print(lines)                     # ['ECHO: "before"'] -- delivered before the raise
    print(str(e).splitlines()[0])    # ERROR: Assertion 'false' failed: "boom" in file fail.scad, line 2
```

## Cancelling

```python
CancelSignal()
CancelSignal.request()
```

Pass a `CancelSignal` as `cancel_signal`, then call `request()` from any
thread: the running `evaluate()` raises `EvalError("Render cancelled")` at its
next check (every statement and loop pass, every 1,024 VM instructions, and
between top-level geometry nodes). A single Manifold operation already under
way runs to its end. A signal stays requested; use a new one per evaluation.

```python
import threading
from pathlib import Path
from openscad_cpp_evaluator import CancelSignal, EvalError, Evaluator

Path("slow.scad").write_text(
    "function spin(n, acc=0) = n <= 0 ? acc : spin(n - 1, acc + 1);\nx = spin(2e8);\n")
cancel = CancelSignal()
threading.Timer(0.3, cancel.request).start()
try:
    Evaluator(cancel_signal=cancel).evaluate("slow.scad")
except EvalError as e:
    print(e)                         # Render cancelled
```

The GIL is released while the evaluation runs, so it can run on a worker
thread while the main thread stays responsive.

## ManifoldCache

```python
ManifoldCache(keep_renders=0)
ManifoldCache.size()
ManifoldCache.clear()
```

A content-hash cache of generated geometry. Create one and pass the same
instance to every `Evaluator` (render and debugger alike): a subtree whose
resolved content is unchanged since an earlier evaluation is reused instead of
rebuilt. With `keep_renders` N > 0, entries no evaluation has used in the last
N are dropped, which stops an animation (new keys every frame) from growing
without bound. 0 keeps everything until `clear()`.

```python
import time
from pathlib import Path
from openscad_cpp_evaluator import Evaluator, ManifoldCache

Path("mink.scad").write_text("minkowski() { cube(10); sphere(2, $fn=48); }\n")
cache = ManifoldCache(keep_renders=4)
for run in range(2):
    t = time.perf_counter()
    Evaluator(manifold_cache=cache).evaluate("mink.scad")
    print(run, f"{(time.perf_counter() - t) * 1000:.0f} ms", cache.size())
# 0 62 ms 3     (timings vary by machine)
# 1 5 ms 3
```

See [Embedding Topics](Embedding-Topics#manifoldcache) for what is and is not
cached.

## Profiling

With `profile=True`, `profile_result` is a `ProfileResult` after `evaluate()`:

| Field | Meaning |
|---|---|
| `call_sites` | List of `CallSiteProfile`, one per call site. |
| `paths` | The calling-context tree as a flat list of dicts; `paths[0]` is `<toplevel>`; `parent` and `children` are indices into the list. Keys: `parent`, `children`, `kind`, `name`, `call_origin`, `call_line`, `call_column`, `decl_origin`, `decl_line`, `call_count`, `self_time`, `cumulative_time`. Recursion is folded into one node. |
| `resolve_time`, `generate_time`, `total_time` | Seconds. |
| `unattributed_time` | Resolve time spent outside any user call. `resolve_time` = sum of `self_time` over `call_sites` + `unattributed_time`. |

`CallSiteProfile` fields: `kind` (`"module"`, `"child"` for a call reached
through `children()`, or `"function"`), `name`, `caller_name` (the enclosing
module or function, or `"<toplevel>"`), `call_origin`, `call_line`,
`call_column`, `decl_origin`, `decl_line`, `call_count`, `self_time`,
`cumulative_time` (seconds).

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator

Path("prof.scad").write_text(
    "function double(x) = x * 2;\nmodule m() { cube(double(2)); }\nm();\nm();\n")
ev = Evaluator(profile=True)
ev.evaluate("prof.scad")
for s in sorted(ev.profile_result.call_sites, key=lambda s: -s.cumulative_time):
    print(s.kind, s.name, "from", s.caller_name, "line", s.call_line, "x", s.call_count)
```

## Coverage

With `coverage=True`, `coverage_result` is a dict after `evaluate()`:

- `spans`: one dict per coverable node of every file the run touched, with
  `origin`, `line`, `column`, `start`, `end` (byte offsets), `kind`
  (`"statement"`, `"branch"` or `"body"`), `arm` (`True` for the first
  statement of an `if`/`else` arm) and `hits`.
- `files`: one summary dict per file, sorted by `origin`: `statements`,
  `statements_hit`, `branches`, `branches_hit`, `bodies`, `bodies_hit`,
  `spans`, `spans_hit`, and `percent`, `statement_percent`, `branch_percent`,
  `body_percent`.
- `total`: the same summary over all files.

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator

Path("cov.scad").write_text(
    "module a(x) { if (x) cube(1); else sphere(1); }\nfunction unused() = 1;\na(true);\n")
ev = Evaluator(coverage=True)
ev.evaluate("cov.scad")
cov = ev.coverage_result
print(round(cov["total"]["percent"], 1))                   # 66.7
for s in cov["spans"]:
    if s["hits"] == 0:
        print("never ran:", s["kind"], "line", s["line"])  # the else arm, and unused()'s body
```

## Debugging

Passing `debug_hook` switches `evaluate()` to the debugger path. On this path
the callbacks run live, on the evaluating thread, with the GIL held for each
call; a GUI debugger runs `evaluate()` on a worker thread and blocks inside the
hook (on a `threading.Event`, for example) while paused. `profile`, `coverage`,
`generate`, `strict_commas`, `keep_minuend_color` and `cancel_signal` are
ignored on this path, `csg_tree` is empty, and `geometry` is `None`.

### `debug_hook`

```python
def debug_hook(line, depth, forced=False, expr_level=False, expr_depth=0, origin=None,
               get_frames=None, generate_partial=None, get_children_positions=None,
               set_fast_continue=None):
    return ("continue", {})
```

Called at every statement, and at finer points within statements (`if` and
ternary arms, loop iterations, `let` bindings, comprehension clauses, function
calls). It must accept the keyword arguments above.

| Argument | Meaning |
|---|---|
| `line`, `origin` | Where execution is about to go. |
| `depth` | User call-stack depth (0 at top level). |
| `forced` | `True` for a `breakpoint()` call in the script: always pause. |
| `expr_level` | `True` for the finer, inside-a-statement stops; a stepping debugger normally treats only `expr_level=False` stops as steps. |
| `expr_depth` | Always 0. |
| `get_frames()` | Returns `((last_locals, frames), call_stack)`. `frames` is a list of dicts, innermost first, each with `local_scope` (dict), `outer_scope` (dict of unshadowed top-level variables) and `dyn_names` (set of names you may change). `last_locals` is the innermost frame's changeable variables. `call_stack` is a list of `(kind, name, call_pos, decl_pos)` tuples, `kind` being `"module"` or `"function"` and `call_pos` the call and `decl_pos` the declaration, each with `.origin`/`.line`/`.column` (either may be `None`). |
| `generate_partial()` | Builds geometry for everything resolved so far and returns it as body dicts; convert with `bodies_from_dicts()`. For a live view while paused. |
| `get_children_positions()` | For a module call with a `{ ... }` block, a list of `(origin, line)` for each child statement `children()` may forward to; otherwise `None`. |
| `set_fast_continue(breakpoints, hook_skippable=False)` | Lets the evaluator skip calling the hook; see below. |

Every helper is valid only during the hook call. Return `(command, mods)`:
`command == "stop"` aborts the run with `EvalError("Debugging stopped.")`; any
other command continues. `mods` is a dict of variable values to rebind before
continuing (a "set variable" command); keys should come from `dyn_names`.

**Skipping stops.** Calling into Python at every statement is the main cost of
debugging. `set_fast_continue({origin: {line, ...}, ...}, hook_skippable=True)`,
during a plain Continue, tells the evaluator not to call the hook at stops on
lines without a breakpoint. `set_fast_continue(None)` goes back to calling it
everywhere; do that as soon as a step starts or a pause is wanted. While the
hook is not being called, a UI asks for the next stop through a
`FastContinueSignal` passed as `fast_continue_signal`: `request()` it from any
thread and the next skippable stop calls the hook after all.

Since 1.62.0, `set_fast_continue` also takes `step_depth=None`: during a Step
Over or Step Out, pass the depth the step is waiting for, and deeper stops on
lines without a breakpoint skip the hook as well.

### `error_break_fn` and `return_hook`

```python
def error_break_fn(line, header, frames, call_stack, origin=None, generate_partial=None): ...
def return_hook(name, value, depth): ...
```

`error_break_fn` is called just before a runtime error is raised, so a
debugger can show the state at the failure; `header` is the formatted error
text, and `frames`/`call_stack` are shaped as in `get_frames()`. It is only
called on the debugger path, so pass a `debug_hook` too. `return_hook` is
called when a user function (or function literal) returns, with its name and
result.

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator

Path("dbg.scad").write_text(
    "width = 10;\nfunction sq(x) = x * x;\nmodule box(s) {\n  cube(s);\n}\n"
    "box(sq(2));\nbreakpoint();\necho(width);\n")

def hook(line, depth, forced=False, expr_level=False, origin=None, get_frames=None, **_):
    if not expr_level:
        (_, frames), stack = get_frames()
        names = [n for n in frames[0]["local_scope"] if not n.startswith("$")]
        print(f"line {line} depth {depth} forced={forced} locals={names} stack={[(k, n) for k, n, *_ in stack]}")
    if line == 8:
        return ("continue", {"width": 99})   # change width just before echo(width)
    return ("continue", {})

def returned(name, value, depth):
    print(f"{name} returned {value}")

echo = []
Evaluator(echo_fn=echo.append, debug_hook=hook, return_hook=returned).evaluate("dbg.scad")
print(echo)                                   # ['ECHO: 99']
```

## Values in Python

Variables seen through `dyn`, debugger frames, `return_hook`, and
`csg_tree` params are converted as follows: `undef` → `None`, booleans →
`bool`, numbers → `float`, strings → `str`, lists → `list`, `object()` values →
`OscObject` (an ordered mapping with `.data`, `.items()`, `.keys()`, `.get()`,
`len()` and iteration over keys), and ranges and function values → a wrapper
whose `str()` is their OpenSCAD text.

## Export

```python
export_model(path, geometry, format="", ascii_stl=False, strip_slivers=True,
             split_components=False, split_colors=True,
             svg_fill=False, svg_fill_color="white", svg_stroke=True,
             svg_stroke_color="black", svg_stroke_width=0.35,
             pdf_options=None, pov_camera=None) -> list[str]
export_extensions() -> list[str]
```

`geometry` is `Evaluator.geometry` from a plain (non-debugger) evaluation. The
format comes from the extension unless `format` gives one. The return value is
a list of warnings to show (open shells, mesh problems, slivers removed);
`EvalError` is raised only when there is no geometry, the format is unknown, a
2D-only format gets a 3D model (`Current top level object is not a 2D
object.`), an option is invalid, or the file cannot be written.

`.csg` writes the model as plain OpenSCAD calls with exact shapes, not a mesh,
and takes no options. See [Embedding Topics](Embedding-Topics#export).

| Argument | Meaning |
|---|---|
| `ascii_stl` | ASCII STL instead of binary. |
| `strip_slivers` | Remove zero-area faces from the single-mesh formats and repair the T-joints that leaves. |
| `split_components` | One object per disconnected piece in 3MF, AMF, OBJ, PLY, VRML and X3D. Off matches OpenSCAD. |
| `split_colors` | One object per colour, for multi-material printing. `False` welds everything into one solid. |
| `svg_*` | `.svg` only; OpenSCAD's `export-svg` settings. The stroke also pads the page. |
| `pdf_options` | `.pdf` only; a dict keyed as OpenSCAD names its `export-pdf` settings: `paper-size` (`a6`, `a5`, `a4`, `a3`, `letter`, `legal`, `tabloid`), `orientation` (`portrait`, `landscape`, `auto`), `show-scale`, `show-scale-message`, `show-grid`, `grid-size`, `show-filename`, `design-filename`, `fill`, `fill-color`, `stroke`, `stroke-color`, `stroke-width`, `add-meta-data`, `title`, `author`, `subject`, `keywords`. An unknown key raises. |
| `pov_camera` | `.pov` only; eight numbers: `$vpt` x, y, z, `$vpr` x, y, z, distance, field of view. `None` frames the model's bounding box. |

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator, export_extensions, export_model

print(export_extensions())
# ['.3mf', '.amf', '.csg', '.dxf', '.pdf', '.stl', '.obj', '.off', '.ply', '.pov', '.svg', '.wrl', '.x3d']

Path("parts.scad").write_text(
    'color("red") cube(10);\ntranslate([20,0,0]) color("blue") cube(5);\n')
ev = Evaluator()
ev.evaluate("parts.scad")
print(export_model("parts.3mf", ev.geometry))                    # []
print(export_model("parts.stl", ev.geometry, ascii_stl=True))    # []
print(export_model("parts.csg", ev.geometry))                    # []

Path("plate.scad").write_text("difference() { square(40); translate([20,20]) circle(5); }\n")
ev2 = Evaluator()
ev2.evaluate("plate.scad")
export_model("plate.pdf", ev2.geometry, pdf_options={"paper-size": "letter", "show-grid": True})
export_model("plate.svg", ev2.geometry, svg_fill=True)
```

## Fonts

```python
list_fonts() -> list[dict]
```

Every font `text()`, `textmetrics()` and `fontmetrics()` can resolve, as dicts
with `family`, `style`, `path` (`"<bundled>"` for the Liberation Sans, Serif
and Mono faces shipped inside the package) and `spec`, the exact string to pass
as `font=`. It scans the system font directories, so call it when the user asks
for the list rather than on every render.

```python
from openscad_cpp_evaluator import list_fonts

fonts = list_fonts()
print([f["spec"] for f in fonts if f["path"] == "<bundled>"][:2])
# ['Liberation Mono:style=Bold', 'Liberation Mono:style=Bold Italic']
```

Python cannot supply its own font backend; that is a C++-only option (see
[C++ API](Cpp-API#fonts-font_providerhpp)).

## Parsing and formatting

| Function | Returns |
|---|---|
| `parse(path)` | A `RootScope` with `.variables`, `.functions` and `.modules` dicts of the file's top-level declarations (including those brought in by `use`), each value having `.name` and `.position`; and `lookup_variable(name)`, `lookup_function(name)`, `lookup_module(name)`. For editor completion and go-to-definition. |
| `parse_ast(path, include_comments=False)` | The AST as plain nested dicts: `{"kind": ..., "position": {...}, ...fields}`. A snapshot, safe to keep and to share between threads. |
| `parse_ast_string(code, include_comments=False)` | The same for a string; every `position["origin"]` is `"<string>"`. |
| `format_source(code, indent=4, include_comments=True)` | The code reformatted by the parser's own printer. Idempotent. |

All four raise `ParseError` on a syntax error. AST positions carry
`start_offset`/`end_offset`, so a tool can copy the original text of any
sub-expression (`1.500` stays `1.500`) instead of printing a parsed value back.

```python
from openscad_cpp_evaluator import ParseError, format_source, parse_ast_string

ast = parse_ast_string("x = 1.500;\ncube([x, 2, 3]);")
print(ast[0]["kind"], ast[0]["position"])
# Assignment {'origin': '<string>', 'line': 1, 'column': 1, 'start_offset': 0, 'end_offset': 10}
print(ast[1]["kind"])                       # ModularCall

print(format_source("x=1; // c\ny=2;\n"))
# x = 1; // c
# y = 2;

try:
    parse_ast_string("cube(")
except ParseError as e:
    print(str(e).splitlines()[0])           # Syntax error in <string> at line 1, column 5:
```

`format_source()` drops a comment that follows a module body's closing brace on
the same line (`module m() { cube(1); } // note`; checked in 1.63.0).

`format_csg_tree(evaluator.csg_tree)` gives a readable dump of the CSG tree:

```python
from pathlib import Path
from openscad_cpp_evaluator import Evaluator, format_csg_tree

Path("tree.scad").write_text("difference() { cube(10); translate([1,2,3]) sphere(5); }\n")
ev = Evaluator()
ev.evaluate("tree.scad")
print(format_csg_tree(ev.csg_tree))
# difference()
#     cube(center=false, size=[10.0, 10.0, 10.0])
#     translate(args=[[[1.0, 2.0, 3.0]], OscObject({})])
#       sphere($fn=16.0, r=5.0, style='orig')
```

## Mesh utilities

| Function | Returns |
|---|---|
| `check_mesh(verts, tris)` | Diagnoses a triangle mesh (`verts` a flat `[x, y, z, ...]` sequence, `tris` a flat index sequence): a dict of counts (`boundary_edges`, `non_manifold_edges`, `pinched_vertices`, `inconsistent_edges`, `degenerate_faces`, `duplicate_faces`, `unwelded_vertices`), the booleans `watertight`, `manifold`, `orientable`, `ok`, and a one-line `summary`. |
| `strip_slivers(verts, tris)` | Removes zero-area faces and repairs the T-joints their removal leaves. Returns `(verts, tris, report)`; `report` has `removed`, `restitched`, `needles`, `left_behind`, `passes`. |
| `bodies_from_dicts(dicts)` | Converts the body dicts `generate_partial()` returns into `ColoredBody` objects. |

```python
from openscad_cpp_evaluator import check_mesh

print(check_mesh([0, 0, 0, 1, 0, 0, 0, 1, 0], [0, 1, 2])["summary"])   # 3 boundary edges
```
