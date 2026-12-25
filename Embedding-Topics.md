# Embedding Topics

How the evaluator's host-facing features behave, and how to use them well. The
signatures are in [C++ API](Cpp-API) and [Python API](Python-API); the
pipeline and threading rules are in [Library Overview](Library-Overview).

- [Output: echo, warnings and errors](#output-echo-warnings-and-errors)
- [Cancellation](#cancellation)
- [Debugging](#debugging)
- [ManifoldCache](#manifoldcache)
- [Profiling](#profiling)
- [Coverage](#coverage)
- [Fonts](#fonts)
- [Export](#export)

## Output: echo, warnings and errors

All of a script's console output goes through one callback, one line (or one
multi-line message) per call, already formatted the way OpenSCAD prints it:

| Line | Source |
|---|---|
| `ECHO: "hi", x = 1` | `echo()` |
| `WARNING: variable "bogus" not specified as parameter in file F, line N` | a warning from the evaluator or a built-in |
| `PROFILE: label: 1.23 ms (script 0.20 ms, geometry 1.03 ms)` | `profile_time()` (see [Extensions](Language-Extensions)) |

Lines arrive in the order the script produced them. Warnings raised while
building geometry, which happens after the script itself has finished running,
arrive after the echo lines of the resolve pass.

A warning raised inside a library names the library's line, and then
(`, from F, line N`) the user's own line that led there, followed by `TRACE:`
lines. That second location is a deliberate addition over OpenSCAD, which
names only the line where the warning happened.

An error is not sent to the callback. It ends the run with an `EvalError`
whose text is the complete message: `ERROR: ... in file F, line N` and the
`TRACE:` lines. Very deep call stacks (thousands of recursive calls) are
shortened to the innermost and outermost frames with one
`... N more frames ...` line, so an error never becomes megabytes of text.

**C++** calls your `EchoFn` synchronously, on the evaluating thread, as each
line is produced.

**Python** batches, during the run (1.63.0 and later): on the plain path the
lines are collected in C++ and handed to `echo_fn` at most every 50 ms, when
the next line arrives or at the evaluator's next cancellation check, so a few
lines followed by slow geometry still arrive within about 50 ms. Anything left
is delivered before `evaluate()` returns or raises, so the output that led up
to an error is never lost. Batching keeps a script that prints a lot from
paying a GIL round trip per line. On the debugger path, `echo_fn` is called
for every line as it is produced. (Before 1.63.0 the plain path delivered
everything after the run.)

A script can print a great deal. A GUI host should not append one widget
update per line; batch them (BelfrySCAD flushes every 100 ms and caps how
many lines one render shows), and collapse exact repeats.

### Stopping on warnings

There is no built-in warning limit. In C++, an `EchoFn` that throws aborts the
evaluation, with the exception propagating out of `evaluate()`. A host that
wants "stop after N warnings" counts `WARNING:` lines in its callback and
throws (or sets the cancel flag) when the count is reached. In Python,
raising from `echo_fn` does the same: the run stops within about 50 ms and
`evaluate()` raises `EvalError` carrying your exception's message, chained
from it (`__cause__`). Before 1.63.0 the plain path's `echo_fn` ran after the
run was over, so it could not stop one.

## Cancellation

A host's Cancel button sets a flag; the evaluation notices at its next check
and fails with `EvalError("Render cancelled")`.

- **C++**: `Evaluator::setCancelFlag(std::shared_ptr<std::atomic<bool>>)`;
  store `true` from any thread.
- **Python**: `Evaluator(cancel_signal=CancelSignal())`, then `request()` from
  any thread.

The checks are at every statement and loop pass, every 1,024 bytecode
instructions, and between top-level nodes of the geometry pass. That covers a
script that never prints anything, such as a deep recursion or a long
comprehension. What it cannot interrupt is a single Manifold operation already
under way (one large `minkowski()` or boolean, for example): that finishes
first.

The flag is sticky. The evaluator never clears it, so use a fresh flag for
each evaluation. On the Python debugger path `cancel_signal` is ignored; a
debugger stops by returning `"stop"` from its hook.

Runaway recursion stops by itself: more than 16,384 nested user module calls
raise `Recursion detected calling module 'm'`, OpenSCAD's message.

## Debugging

The debugger interface is a set of callbacks; the evaluator has no stepping
logic of its own. It calls your hook at each stop and does what the hook
returns: continue, continue with some variables changed, or stop. Breakpoints,
step over/into/out and pausing are all decisions the hook makes. The CLI's
`--debug` REPL (`debug_repl.cpp`) and BelfrySCAD's debugger pane are both built
this way.

**Where it stops.** At every statement (`exprLevel`/`expr_level` false), and
at finer points within statements: the arm a ternary or `if` takes, each loop
iteration, each `let` binding, each list-comprehension clause, and each call
to a user function (`exprLevel` true). A `breakpoint()` call in the script is a
stop with `forced` true. A typical stepping debugger:

- treats only `exprLevel == false` stops as steps and breakpoint locations,
  and always pauses on `forced`;
- implements Step Over as "the next statement at this depth or shallower" and
  Step Out as "the next statement shallower than this", using `depth`.

When a call such as `x = f(y);` sits on the same line as its statement, the
call-site stop is merged into the statement's, so a breakpoint on that line
fires once per execution.

**Inspecting.** The hook receives the call stack, and a function that builds
variable snapshots for every frame on demand. Building them costs time, so call
it only when you will show them. Each frame separates its own locals and
`$`-variables from the unshadowed top-level variables, and lists which names a
"set variable" command may change.

**Changing variables.** Return them in `mods`; they are rebound in the paused
statement's scope before it runs.

**Partial geometry.** While paused, `generatePartialTree()` (Python:
`generate_partial()`) builds the geometry resolved so far, so a viewer can show
the model growing as the user steps. With a ManifoldCache, the final generate at
the end of the run reuses whatever partial generates already built.

**Errors.** `errorBreak` (Python: `error_break_fn`) is called just before a
runtime error is raised, with the same inspection data, so a debugger can show
the state at the failure.

**Function results.** `returnHook` reports each user function's return value
and depth, for a "finish"/"step out" display.

**Making Continue fast.** Calling the hook at every statement costs time, and
in Python each call also takes the GIL. During a plain Continue, call
`setFastContinueBreakpoints(breakpoints, hookSkippable=true)` (Python:
`set_fast_continue(breakpoints, hook_skippable=True)`) from inside the hook;
the evaluator then calls the hook only at lines in `breakpoints` (and at
`breakpoint()` calls). Since nothing is calling your hook during that time, a
Pause button, or a breakpoint added mid-run, has to reach the evaluator
another way: set the interrupt flag (`setFastContinueInterruptFlag()`, Python
`FastContinueSignal.request()`), and the next stop calls the hook after all.
The hook then decides afresh and calls `setFastContinueBreakpoints` again (with
`std::nullopt`/`None` to go back to every stop). Since 1.62.0 a `stepDepth`
argument extends the same skipping to Step Over and Step Out: stops deeper than
the given depth, on lines without a breakpoint, skip the hook.

See `examples/minimal_debugger.cpp` for the smallest C++ debugger, and
[Python API](Python-API#debugging) for the Python callback shapes.

## ManifoldCache

Every render builds a new AST and a new CSG tree, but each tree node is plain
data (its kind, its resolved arguments, its children), so it can be hashed.
A `ManifoldCache` maps that hash to the generated result. On the next render,
any subtree whose content is unchanged is taken from the cache instead of being
rebuilt, wherever it appears. Editing one part of a model regenerates that part
and the nodes above it; the rest is reused.

To use it, create one cache for the life of your session and pass the same
instance to every evaluator: render, debugger and partial generates alike. It
is thread-safe.

What the key covers and what it does not:

- **Covered**: every node's kind, resolved arguments and children, recursively.
  Data a node reads from disk (an `import()`ed mesh, a `surface()` height map)
  is read during the resolve pass and is part of the arguments, so an edited
  file gives a new key.
- **Not covered**: the AST itself and where a node was called from. Two
  identical subtrees reached from different places share one entry.
- **Never cached**: any subtree whose resolution called `rands()`.
- The `keepMinuendColor` viewer option is keyed separately, since it changes
  the result.

A cache hit must be indistinguishable from a rebuild, so an entry also stores:

- the warnings its subtree raised while being built, which are replayed on a
  hit (otherwise a defect would warn on the first render and silently not on
  the second);
- which node made each body, so that the reused bodies get fresh `originalID`s
  attributed to the current tree's nodes, and picking and call chains still
  point at the right source.

**Memory.** By default nothing is evicted, and an animation, where `$t` changes
every frame's keys, grows without bound. Construct the cache with
`keepRenders`/`keep_renders` N to drop, at the start of each render, every
entry that none of the last N renders used. Parts that do not move between
frames are used every frame and stay. BelfrySCAD uses 4. `clear()` empties the
cache, for example when the user asks for a full re-render.

Nodes built rather than reused in the last run are counted in
`Evaluator::generatedNodeCount` (C++), which is the reliable way to tell hits
from misses in a test.

## Profiling

Profiling is off unless you construct the evaluator with it, and costs
nothing when off. It times the resolve pass by **call site**: a specific place
in the source that calls a specific user module or function.

- Two calls to the same function from different places are separate entries;
  one call site executed many times (in a loop, or recursively) is one entry
  with `callCount` above 1.
- `kind` is `module`, `function`, or `child` (a call reached through
  `children()`).
- `selfTime` is time spent in the call's own code; `cumulativeTime` includes
  everything it called. Recursion is guarded, so a recursive function is not
  counted once per level.
- `unattributedTime` is resolve time outside any user call: top-level code
  and built-ins' own work. `resolveTime` always equals the sum of `selfTime`
  plus `unattributedTime`, so percentages add up to 100.
- `generateTime` is the whole geometry pass; it is not attributed to call
  sites.
- `paths` is the calling-context tree: the same measurements kept separate per
  path from the top level, so `cuboid` called from `bracket` and from `rail`
  are two nodes. Recursion is folded into one node rather than unrolled.

All times are in seconds. For a single region of a script, `profile_time()`
inside the script prints a `PROFILE:` line through the echo callback instead,
and needs no host support.

## Coverage

With coverage on, the evaluator counts how many times each part of the source
ran, across the script and every file it includes or uses. The unit is a
**span**:

- **statement**: every statement in a statement list (top level, module
  bodies, `if`/`for`/`let` bodies). A modifier (`%`, `#`, `!`, `*`) counts as
  the statement it prefixes. The first statement of each `if`/`else` arm is
  marked `arm`.
- **branch**: a ternary arm, a list-comprehension `if`/`else` arm, the right
  operand of `&&` or `||`.
- **body**: a function, module or function-literal body; was it ever entered?

The per-file summary counts `branches` as branch spans plus arm statements
(an `if` arm is a branch too), while those arm statements still count among
`statements`. `percent` is over every span in the file. A file with nothing to
count reports 100%.

Coverage only measures script code, which all runs in the resolve pass, so
running with generation off (Python `generate=False`) gives the same answer
faster. To measure a test suite, run each test with coverage, merge the spans by
(origin, start, end, kind) adding up `hits`, and summarise the merged list
(C++ `summarizeCoverage()`). BelfrySCAD's `--test --coverage` does exactly this,
and also lets a `/* nocov */` comment exclude a span, by reading the source
itself; the evaluator does not know about that marker.

Let-bindings and plain list-comprehension elements are not spans.

## Fonts

`text()`, `textmetrics()` and `fontmetrics()` go through a `FontProvider`. The
built-in one, `FreetypeFontProvider`, uses HarfBuzz to shape text and FreeType
for outlines and metrics, and matches OpenSCAD's fontconfig-style `font=`
specs itself, without needing fontconfig:

- `"Liberation Sans"`, `"Liberation Sans:style=Bold Italic"`,
  `"Helvetica,Arial,sans-serif:style=Bold"`; `weight=`, `slant=`, `width=`,
  `spacing=mono` and `fontfeatures=` work as in fontconfig.
- It searches the platform's font directories plus every directory in
  `OPENSCAD_FONT_PATH`, as OpenSCAD does.
- It never fails to find a font: an unmatched spec falls back to the nearest
  face, finally to the bundled Liberation Sans, so `text()` always draws
  something even on a machine with no fonts installed. Liberation Sans, Serif
  and Mono (all styles) are compiled into the library.
- Fonts are opened lazily: a script that never uses text opens nothing, and one
  that uses only the default font never scans a directory.

The name a system font dialog shows is often not the name `font=` takes. To
offer users a list, use `FreetypeFontProvider::listFonts()` (Python:
`list_fonts()`), which gives each face's family, style, file and (in Python)
the exact `font=` spec, from the same index `text()` matches against. The scan
takes real time on a machine with hundreds of fonts, so do it on demand.

A C++ host that already has a font stack can implement `FontProvider` itself
(five methods: resolve a spec, global metrics, shape a string, glyph ink
bounds, glyph outline) and pass it to the `Evaluator` constructor, so that only
one font engine resolves names in the process.

## Export

Export takes the evaluated bodies, not a file of triangles, because it has to
do real geometry:

1. **Union, never concatenate.** OpenSCAD's top level is an implicit union.
   `cube(100); cube(100, center=true);` is one solid; writing the two cubes
   separately would leave overlapping volumes and interior faces.
2. **One object per colour** (`splitColors`, on by default). Where
   differently-coloured solids overlap, the later one owns the shared volume
   and the earlier is cut around it, like a painter's order. Only the hidden
   interior changes. This is what a multi-material slicer wants, each colour
   becoming a filament. Turn it off for single-material printing to get one
   welded solid.
3. **One object per disconnected piece** (`splitComponents`), off by default,
   as in OpenSCAD.

`export_as("name")` in the script names a part, so it becomes its own named
object in 3MF, OBJ and AMF regardless of colour (see
[Extensions](Language-Extensions)).

Export **warns rather than refuses**. A body Manifold could not accept as a
solid, typically an open `polyhedron()`, is written as its own object with its
triangles as they are, and comes back as a warning such as
`part 1 is not a closed solid; its surface is written as-is, and most slicers
will reject it.` Mesh problems and removed slivers are reported the same way.
Export fails only when there is no geometry, the format is unknown, the file
cannot be opened, or a 2D format is given a 3D model.

Formats and what they carry:

| Format | Colour | Notes |
|---|---|---|
| 3MF (`.3mf`) | yes | Multi-object; the usual choice for printing. |
| AMF (`.amf`) | yes | Colour is per volume, so a multi-coloured object becomes several volumes. |
| OBJ (`.obj`) | yes | Writes a companion `.mtl` beside it. |
| PLY (`.ply`) | yes | One mesh with per-vertex colour. |
| VRML (`.wrl`), X3D (`.x3d`) | yes | |
| STL (`.stl`) | no | Binary by default; ASCII on request. |
| OFF (`.off`) | no | |
| POV-Ray (`.pov`) | yes | A scene: one solid `mesh2` per object, framed by the camera you pass (`$vpt`, `$vpr`, distance, field of view), or by the bounding box without one. |
| SVG (`.svg`) | | 2D only. 1:1 in millimetres; the page is cut to fit the model. |
| PDF (`.pdf`) | | 2D only. 1:1, centred on a fixed paper size, with a ruler labelled in model coordinates (useful for checking a printer's scaling). |
| DXF (`.dxf`) | | 2D only. OpenSCAD's layout (closed `LWPOLYLINE`s on layer 0), at full coordinate precision. |
| CSG (`.csg`) | yes | 2D or 3D. The model as plain OpenSCAD calls, with exact shapes: see below. |

The 2D formats raise `Current top level object is not a 2D object.` for a 3D
model, as OpenSCAD does. A model that mixes 2D and 3D at top level exports
only the dimension of the first object, with a warning.

**`.csg` writes the calls, not the mesh.** The script is gone and every number is
final, in the layout of OpenSCAD's own `.csg` export, so a cylinder is still a
radius and a height. OpenSCAD opens the file, and FreeCAD can build exact solids
from it and save STEP (its importer fails on some models, which is why BelfrySCAD
[prepares the file first](https://github.com/BelfrySCAD/BelfrySCAD/wiki/Exporting#step-through-freecad)).
`text()`, imported files and this library's own extensions, such as 3D
`offset()`, are written as finished polygons and polyhedra, and a warning names
them. It is written from the CSG tree: Python's `geometry` handle carries it, and
a C++ host passes it as `ExportOptions::csgTree`.

Ask the library for its list of extensions (`exportExtensions()`,
`export_extensions()`) rather than keeping your own: a hand-written copy goes
out of date as formats are added.

Two details for viewers that export what they show:

- **Slab height.** A viewer may draw 2D shapes as thin slabs, but export from
  bodies made with the default 1-unit slab (C++: `toRenderableBodies(raw)`
  with no height argument; Python's `geometry` handle always is).
- **Theme colours.** `triColors` may contain the two theme sentinels (default
  body colour, cut-face colour); export replaces them with real colours. In
  files, uncoloured geometry is light grey (`kDefaultExportColor`, 0.8 grey).

In Python, export from `Evaluator.geometry` rather than from the NumPy arrays
of the returned bodies: the handle keeps the bodies as Manifold objects in C++,
so nothing is rebuilt from triangles and Manifold's own provenance survives.
