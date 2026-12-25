# Library Overview

`openscad_cpp_evaluator` runs OpenSCAD scripts and gives back
[Manifold](https://github.com/elalish/manifold) geometry. It is a C++20 static
library with [nanobind](https://github.com/wjakob/nanobind) Python bindings,
published on PyPI as `openscad-cpp-evaluator`. It is the evaluator inside the
BelfrySCAD desktop app, but nothing in it depends on a GUI toolkit: everything a
host needs (console output, cancellation, debugging, caching) is passed in as a
callback or a flag.

What you get from one evaluation:

- **Geometry**: a list of bodies, each a Manifold solid (or a 2D
  `CrossSection`) with an optional RGBA colour, a modifier role (`#`, `%`, `!`)
  and, for multi-coloured boolean results, one colour per triangle.
- **Console output**: `ECHO:`, `WARNING:` and `PROFILE:` lines through one
  callback, and an exception carrying the formatted `ERROR:`/`TRACE:` text when
  the script fails.
- **Provenance**: for every Manifold `originalID` in the output, the AST node
  that produced it and the chain of calls that led there. This is what lets a
  viewer map a clicked triangle back to a source line.
- **Optional extras**: the resolved CSG tree, `$`-variable state, per-call-site
  timing, and statement/branch/body coverage.

It also writes the geometry out (3MF, STL, OBJ, AMF, OFF, PLY, VRML, X3D,
POV-Ray, SVG/PDF/DXF for 2D models, and `.csg`, the model as plain OpenSCAD calls).

The language it accepts is OpenSCAD's, plus a few extensions; see
[Language Reference](Language-Reference) and [Extensions](Language-Extensions).

API pages:

- [C++ API](Cpp-API)
- [Python API](Python-API)
- [Embedding Topics](Embedding-Topics): output, cancellation, debugging,
  caching, profiling, coverage, fonts and export in more depth.

## The pipeline

```
source file
   │  parse            openscad_cpp_parser: AST with file/line/column/byte-offset spans
   ▼
statement list         `include <...>` spliced in; `use <...>` resolved into declarations
   │  resolve pass     runs the script: variables, functions, modules, loops, echo, assert
   ▼
CSG tree               one node per geometry operation, holding plain resolved values
   │  generate pass    bottom up: Manifold primitives and booleans, extrusions, hulls...
   ▼
bodies                 Manifold solids / 2D cross-sections, colours, roles, originalIDs
```

**Parse.** The vendored `openscad_cpp_parser` turns source text into an AST.
It parses the whole OpenSCAD grammar but knows nothing about built-ins; every
built-in module and function is implemented by the evaluator. Parsing is strict:
a syntax error produces no AST at all, only an error with a caret diagnostic.
A host that wants to keep showing something while the user types has to keep
the last good result itself.

`include <file>` is resolved at parse time, by splicing the included file's
statements in where the directive stood. The parser keeps a process-wide cache
of parsed files, keyed by path, modification time and size, so a library that
many scripts include (BOSL2, for instance) is parsed once and shared.
`use <file>` is resolved next: each used file contributes its module and
function declarations, but not its top-level geometry or variables, as in
OpenSCAD.

**Resolve.** The resolve pass runs the script. Assignments, function calls,
`for`/`if`/`let`, `echo()` and `assert()` all happen here, and every geometry
statement adds a node to the CSG tree. A node holds only plain data (its kind,
such as `cube` or `difference`, and its resolved arguments), not pointers into
the script's variables. Script code runs on a bytecode VM.

**Generate.** The generate pass walks the tree bottom up and builds the actual
geometry with Manifold. Because each node is plain data, a node can be hashed:
with a `ManifoldCache`, a subtree whose content has not changed since an
earlier run is reused instead of rebuilt (see
[Embedding Topics](Embedding-Topics#manifoldcache)).

You can stop after the resolve pass (Python: `evaluate(..., generate=False)`)
to check that a script *runs*, with all its output and errors, without paying
for geometry.

**Bodies.** The result is the top-level list of bodies, which OpenSCAD treats
as an implicit union. The evaluator does not union them for you: a viewer
usually wants them separate, by colour and role. The exporter does the union
(and the per-colour split) when it writes a file.

A top-level 2D result (for example a bare `square(10);`) comes back as a 2D
`CrossSection`. `toRenderableBodies()` (C++) extrudes each one into a thin slab
marked `flatPreview` so that a 3D-only renderer can draw it. The Python binding
always does this, with a slab height you can choose (`flat_preview_height`).

### Preview and render

The evaluator has no preview/render switch of its own. `$preview` defaults to
`false`; a host that wants OpenSCAD's F5 behaviour seeds `$preview = true`
through the viewport parameters. Bodies made under the `#` and `%` modifiers are
always returned, tagged with a role (`highlight`, `highlight_ghost`,
`background`), and the host decides whether to draw them. A `!` anywhere makes
its subtree the whole model: its bodies are tagged `show_only` and everything
outside it is dropped.

### Viewport parameters and `$`-variables

Before the script runs, the host can seed any `$`-variable: `$t` for animation,
`$vpt`/`$vpr`/`$vpd`/`$vpf` for the camera, `$preview`, or names of its own.
After the run, the host can read every `$`-variable still visible at top level,
and which of them the script assigned itself, as opposed to only having been
seeded.

The evaluator always sets `$_BELFRYSCAD` (its own version as
`[major, minor, patch]`) and `$_SUPPORTED_FEATURE = true`; see
[Extensions](Language-Extensions) for `supported_feature()`.

## Mapping geometry back to source

Every Manifold mesh carries *runs* of triangles, each tagged with an
`originalID`. Whenever the evaluator builds a new primitive (a `cube()`, a
`polyhedron()`, an imported mesh, a 2D shape's slab), it records which AST node
built it. After a run:

- **`idToNode`** maps each `originalID` to the AST node that produced the
  geometry. Each AST node has a `Position`: origin file, 1-based line and
  column, and 0-based byte offsets `start_offset`/`end_offset` into the source,
  covering the node's whole span. The offsets let an editor select or rewrite
  exactly the call that made a shape.
- **`idToCallChain`** gives the chain of calls behind that node, innermost
  first. Each frame is a call site's `Position` plus whether it was a module or
  a function call. The chain is empty for geometry written at top level.

The two answer different questions. The producing node is often inside a
library: once BOSL2 is included, even a plain `cube(10)` is produced by BOSL2's
own `cube` module. To point the user at their own line, walk the call chain
outwards to the last frame that is in the file they are editing. The chain
deliberately includes library frames, so a library author can step into those.
A frame's `is_module` flag tells you whether it is a module call; a function
frame has no geometry of its own to drag.

A cached subtree (see ManifoldCache) gets fresh `originalID`s on reuse, each
attributed back to the node of the current tree that would have built it, so
picking keeps working on a cache hit.

In Python all of this is flattened for you into the `id_to_node` dictionary
that `Evaluator.evaluate()` returns (see [Python API](Python-API#mapping-picks-to-source)).

## Threads and reentrancy

- **One `Evaluator` runs one evaluation at a time.** It holds the state of the
  run in progress, so don't call into the same instance from two threads. Every
  caller in the project (the CLI, the Python binding, the tests and examples)
  builds a new `Evaluator` for each run, and that is the recommended pattern in
  C++. The Python `Evaluator` object builds a new C++ evaluator inside each
  `evaluate()` call, so reusing the Python object is fine.
- **Separate `Evaluator`s on separate threads are supported.** What they share
  is locked: the parser's file cache, and any `ManifoldCache` you give them.
  The parser's lexer is global state, so parses are serialised by a lock; a
  parse is milliseconds, and the cache means a shared library is parsed once.
  `rands()` uses one process-wide generator behind a mutex: an unseeded call
  continues whatever stream the last seeded call started, on any thread.
- **Cancellation is thread-safe by design.** The cancel flag is a
  `std::atomic<bool>` (Python: `CancelSignal.request()`), meant to be set from a
  UI thread while the evaluation runs on a worker.
- **Python and the GIL.** The binding releases the GIL for the whole parse and
  evaluation, so other Python threads keep running. On the plain path, echo
  output is collected in C++ and handed to your `echo_fn` in batches during
  the run, at most every 50 ms (1.63.0 and later; earlier versions waited
  until the run ended). With a debug hook, every callback (hook, echo,
  error-break, return hook) runs for each event as it happens. Either way,
  callbacks run on the thread that called `evaluate()`, with the GIL
  re-acquired for the call.
- **Strict-comma parsing** (`oscad::StrictCommaScope`) is thread-local: it
  affects only parses on the thread that created it.

### Lifetime rules (C++)

The evaluator holds non-owning pointers into the AST: `idToNode`, the call
chains, `CSGNode::node`, and the positions in `CallStackFrame` all point into
it. Keep the parsed program (the `oscad::ParsedProgram`, or the
`std::vector<std::unique_ptr<ASTNode>>` and its `Scope`), and the
`ResolvedUseScopes` built from it, alive for as long as you use the
`Evaluator` or anything it returned. The returned `ColoredBody` values
themselves own their geometry and hold no AST pointers.

The Python binding copies everything out before returning, so nothing in
Python keeps an AST alive or points into one.

## Building and linking (C++)

The project builds with CMake 3.24 or newer and a C++20 compiler (Clang, GCC
and MSVC are all covered by CI). It also needs Bison 3.8 or newer and Flex for
the parser:

- macOS: `brew install bison flex` (the system bison is too old; CMake finds
  Homebrew's automatically)
- Linux: `sudo apt-get install bison flex`
- Windows: MSYS2's `pacman -S bison flex`; CMake finds MSYS2 at `C:\msys64`

All other dependencies are downloaded by CMake `FetchContent` at pinned
versions: Manifold v3.5.2 (with its own static oneTBB, for parallel booleans),
Clipper2, Boost.Polygon, FreeType, HarfBuzz, stb and cpp-linenoise, plus
GoogleTest when tests are on.

```bash
git clone --recurse-submodules https://github.com/BelfrySCAD/openscad_cpp_evaluator
cd openscad_cpp_evaluator
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Without `-DCMAKE_BUILD_TYPE=Release` the build is unoptimised. With a
multi-config generator (Visual Studio, the Windows default), pass
`--config Release` to `cmake --build` and `-C Release` to `ctest` instead.

| Option | Default | Effect |
|---|---|---|
| `BUILD_TESTING` | `ON` | GoogleTest suite (`build/tests/oscad_eval_tests`) |
| `BUILD_EXAMPLES` | `ON` | `examples/`: `minimal_debugger`, `manifold_cache_reuse`, `eval_perf_benchmark` (also registered as tests) |
| `BUILD_PYTHON_BINDINGS` | `OFF` | The nanobind module; turns on position-independent code for everything |

For an offline build (Flathub, for example), set
`-DFETCHCONTENT_FULLY_DISCONNECTED=ON` and pass each dependency's source with
`-DFETCHCONTENT_SOURCE_DIR_<NAME>=...`; the project's `CLAUDE.md` lists them.

Targets:

- `openscad_cpp_evaluator`: the static library. It links `openscad_cpp_parser`,
  `manifold` and `Boost::polygon` publicly and FreeType, HarfBuzz, Clipper2 and
  linenoise privately. Its public headers are under
  `include/openscad_cpp_evaluator/`; the parser's are under
  `external/openscad_cpp_parser/include/openscad_cpp_parser/`.
- `openscad-cpp-evaluator`: a command-line tool (`build/tools/cli/`).

The project has no `install()` rules and no CMake package config, so
`find_package()` will not find it. The `src/` build also refers to
`CMAKE_SOURCE_DIR` and `CMAKE_BINARY_DIR` (for its own include directory and a
generated font header), and those are only right when the evaluator is the
top-level project. Including it in another project with `add_subdirectory()` or
`FetchContent` is therefore not supported as things stand. The dependable way to
consume it from C++ is to build it as its own project and link the static
library and its dependencies' static libraries, with the include paths above,
Manifold's `include/`, and Boost.Polygon's headers. On macOS, HarfBuzz also
needs `-framework CoreFoundation -framework CoreText -framework CoreGraphics`.

## Installing the Python package

```bash
pip install openscad-cpp-evaluator
```

It needs Python 3.12 or newer and depends on NumPy. The wheels are built
against the CPython stable ABI (`cp312-abi3`), so one wheel serves 3.12 and
every later version. Wheels are published for Linux (manylinux_2_28, x86_64
and aarch64), macOS (arm64 and x86_64, macOS 13.3 or newer) and Windows (x86_64
and ARM64).

To build it from a checkout instead (scikit-build-core drives CMake with
`BUILD_PYTHON_BINDINGS=ON` and tests and examples off):

```bash
pip install .
```

The package reports its version through package metadata
(`importlib.metadata.version("openscad-cpp-evaluator")`), and scripts can read
it as `$_BELFRYSCAD`.
