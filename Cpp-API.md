# C++ API

Everything is in namespace `oscadeval`, except the parser's API, which is in
`oscad`. Headers are under `include/openscad_cpp_evaluator/` (the evaluator) and
`openscad_cpp_parser/` (the parser). This page covers what an embedding host
uses. The headers expose much more as `public` (the VM, the compiler, builtin
helpers), because the evaluator's own translation units need it; anything not
listed here is internal and may change without notice.

See [Library Overview](Library-Overview) for the pipeline, the thread rules and
the AST lifetime rule, and [Embedding Topics](Embedding-Topics) for longer
explanations of each feature.

- [Evaluating a file](#evaluating-a-file)
- [Parsing](#parsing-openscad_cpp_parserapihpp)
- [`use` resolution](#use-resolution-eval_usehpp)
- [Evaluator](#evaluator-evaluatorhpp)
- [EvalContext](#evalcontext-eval_contexthpp)
- [Results: ColoredBody](#results-coloredbody-colored_bodyhpp)
- [Provenance: idToNode and call chains](#provenance-idtonode-and-call-chains)
- [Errors](#errors-eval_errorhpp)
- [Values](#values-valuehpp)
- [Debug hooks](#debug-hooks-debug_hookshpp)
- [ManifoldCache](#manifoldcache-manifold_cachehpp)
- [Profiling](#profiling-profilehpp)
- [Coverage](#coverage-coveragehpp)
- [Fonts](#fonts-font_providerhpp)
- [Export](#export-exporthpp)

## Evaluating a file

The full pipeline, as the bundled CLI runs it:

```cpp
#include "openscad_cpp_evaluator/evaluator.hpp"
#include "openscad_cpp_evaluator/eval_use.hpp"
#include "openscad_cpp_evaluator/colored_body.hpp"
#include "openscad_cpp_evaluator/export.hpp"
#include "openscad_cpp_parser/api.hpp"

#include <iostream>

using namespace oscadeval;

int renderFile(const std::string& path, const std::string& outPath) {
    try {
        // Parse, splicing in includes (shared, cached parses).
        oscad::ParsedProgram program = oscad::getProgramFromFile(path);
        // Resolve `use <...>`. Must outlive the evaluation, like `program`.
        ResolvedUseScopes used = resolveUseScopes(program.nodes, path,
            [](const std::string& msg) { std::cerr << msg << "\n"; });

        Evaluator ev([](const std::string& msg) { std::cout << msg << "\n"; });
        ev.setUsedFileGlobals(used.usedFileGlobals);
        EvalContext ctx = EvalContext::makeRoot(used.rootScope.get());

        std::vector<ColoredBody> bodies = toRenderableBodies(ev.evaluate(used.processedNodes, ctx));

        for (const std::string& w : exportModel(outPath, bodies))
            std::cerr << "WARNING: export: " << w << "\n";
        return 0;
    } catch (const oscad::ParseError& e) {   // syntax error: caret diagnostic
        std::cerr << e.what() << "\n";
    } catch (const EvalError& e) {           // "ERROR: ...\nTRACE: ..."
        std::cerr << e.what() << "\n";
    } catch (const std::exception& e) {      // missing file, export failure, ...
        std::cerr << "ERROR: " << e.what() << "\n";
    }
    return 1;
}
```

For source held in a string, which needs no `use` resolution, the examples use
the shorter form:

```cpp
auto ast = oscad::getASTFromString("cube(10);");   // throws oscad::ParseError
auto scope = oscad::buildScopes(ast);
Evaluator ev;
EvalContext ctx = EvalContext::makeRoot(scope.get());
std::vector<ColoredBody> bodies = ev.evaluate(ast, ctx);
```

`getASTFromString` does not resolve `include <...>`; a script that includes or
uses other files should be evaluated from a file, so that relative paths have a
directory to resolve against.

## Parsing (`openscad_cpp_parser/api.hpp`)

| Function | Notes |
|---|---|
| `ParsedProgram getProgramFromFile(const std::string& file, bool includeComments = false)` | Parses `file` and splices in its includes. Each file's parse is cached process-wide, keyed by (path, mtime, size), and shared. Thread-safe. `nodes` is a `std::vector<const ASTNode*>`; `keepAlive` owns the trees it points into. **The form to use for repeated renders.** |
| `std::vector<std::unique_ptr<ASTNode>> getASTFromFile(const std::string& file, bool includeComments = false, bool processIncludes = true)` | Same, uncached; the caller owns everything. |
| `std::vector<std::unique_ptr<ASTNode>> getASTFromString(const std::string& code, bool includeComments = false, const std::string& origin = "<string>")` | Parses a string. No include processing. |
| `std::unique_ptr<Scope> buildScopes(const std::vector<std::unique_ptr<ASTNode>>& ast)` | Builds the lexical-scope tree for a string parse (`resolveUseScopes` does this for a file). |
| `void clearAstCache()` / `size_t astCacheSize()` | Drop or count cached file parses. Programs already handed out stay valid. |
| `std::vector<std::string> librarySearchDirs(const std::string& currFile)` | OpenSCAD's search order: the file's directory, each `OPENSCADPATH` entry, the user libraries folder, libraries shipped beside the binary. |
| `std::optional<std::string> findLibraryFile(const std::string& currFile, const std::string& libFile)` | The first of those that holds `libFile`. |
| `class StrictCommaScope` | While one is alive on a thread, a trailing comma in a call's argument list or a `let`/`for` assignment list is a syntax error, as in OpenSCAD 2021.01. `[2, 4,]` and `module m(a, b,)` stay legal. Thread-local; the file cache keys on it. |

A syntax error throws `oscad::ParseError` (a `std::runtime_error`) whose
`what()` is `Syntax error in {origin} at line L, column C:` followed by the
line and a caret. A missing file throws `std::runtime_error`.

## `use` resolution (`eval_use.hpp`)

```cpp
ResolvedUseScopes resolveUseScopes(const std::vector<const oscad::ASTNode*>& ownNodes,
                                   const std::string& currentFile,
                                   const std::function<void(const std::string&)>& logFn);
// and an overload taking const std::vector<std::unique_ptr<oscad::ASTNode>>&
```

Replaces each top-level `use <file>` with the used file's module and function
declarations, as OpenSCAD does: no top-level geometry or variables come across,
and declarations the used file got from its own `use` are not re-exported. A
`use` whose file cannot be found is skipped silently (as in OpenSCAD); other
failures, such as a syntax error in the used file, are reported through `logFn`.

`ResolvedUseScopes` owns the used files' ASTs and scopes. The fields you use:

| Field | Use |
|---|---|
| `processedNodes` | The statement list to pass to `Evaluator::evaluate()`. |
| `rootScope` | Pass `rootScope.get()` to `EvalContext::makeRoot()`. |
| `usedFileGlobals` | Pass to `Evaluator::setUsedFileGlobals()`, so each used file's own top-level variables are evaluated once per run (and are counted by coverage). |

Keep it, and the parsed program it borrows from, alive for as long as the
`Evaluator` and its results are in use.

## Evaluator (`evaluator.hpp`)

```cpp
explicit Evaluator(EchoFn echoFn = {},
                   std::shared_ptr<FontProvider> fontProvider = nullptr,
                   std::shared_ptr<ManifoldCache> manifoldCache = nullptr,
                   DebugHooks debugHooks = {},
                   bool profiling = false,
                   bool coverage = false);
```

| Parameter | Meaning |
|---|---|
| `echoFn` | `std::function<void(const std::string&)>`, called with every `ECHO:`, `WARNING:` and `PROFILE:` line, already formatted. Called synchronously on the evaluating thread. Empty means discard. |
| `fontProvider` | Font backend for `text()`, `textmetrics()` and `fontmetrics()`. Null builds the bundled `FreetypeFontProvider` the first time a script needs a font. |
| `manifoldCache` | Shared content-hash cache of generated subtrees. Null means no caching. |
| `debugHooks` | Debugger callbacks; default-constructed means no debugging and no overhead. |
| `profiling` | Fill `profileResult` with per-call-site timing. |
| `coverage` | Fill `coverageResult` with what ran. |

### Running

```cpp
std::vector<ColoredBody> evaluate(const std::vector<const oscad::ASTNode*>& nodes, EvalContext& ctx,
                                  const std::unordered_map<std::string, Value>& viewportParams = {},
                                  bool generate = true);
// and an overload taking const std::vector<std::unique_ptr<oscad::ASTNode>>&
```

Resolve pass, generate pass, then the top-level `!` filter: if any body has
role `ShowOnly`, only `ShowOnly` and `Highlight` bodies are returned.

- `viewportParams` seeds `$`-variables into `ctx` before the script runs,
  without marking them as assigned by the script (see
  [EvalContext](#evalcontext-eval_contexthpp)). Every entry goes into the
  `$`-variable table, so give names their leading `$`: `$t`, `$vpt`, `$vpr`,
  `$vpd`, `$vpf`, `$preview`, or names of your own.
- `generate = false` stops after the resolve pass: the script runs completely,
  with all its output and errors, `csgTree` is filled, and an empty body list
  comes back.
- 2D results come back as `section`s; apply `toRenderableBodies()` before
  handing them to a 3D renderer or to `exportModel()`.

Throws `EvalError` for a script error, a cancelled run (`"Render cancelled"`)
or a debugger stop (`kDebuggingStoppedMessage`).

The two passes are also available on their own:

```cpp
std::vector<std::unique_ptr<CSGNode>> resolveTree(const std::vector<const oscad::ASTNode*>& nodes, EvalContext& ctx);
std::vector<ColoredBody> generateTree(const std::vector<std::unique_ptr<CSGNode>>& tree);
```

`generateTree()` does not apply the `!` filter, and neither call fills
`profileResult`, `coverageResult` or `csgTree`; only `evaluate()` does.
`CSGNode` (`csg_node.hpp`) has `kind` (`"cube"`, `"difference"`, ...),
`params` (a `std::unordered_map<std::string, Value>`), `isBuiltin`,
`children`, and `node` (the AST node, non-owning).

### Settings and controls

| Member | Meaning |
|---|---|
| `void setUsedFileGlobals(std::vector<UsedFileGlobals>)` | Pass `ResolvedUseScopes::usedFileGlobals`. Without it, used files' globals fall back to slower per-read evaluation. |
| `void setCancelFlag(std::shared_ptr<std::atomic<bool>> flag)` | Set the flag from any thread and the run throws `EvalError("Render cancelled")` at its next check. Sticky: the evaluator never clears it. See [Embedding Topics](Embedding-Topics#cancellation). |
| `bool keepMinuendColor = false` | `difference()` paints the faces a subtrahend exposes in the minuend's colour, instead of the subtrahend's (or the default cut-face green). A viewer option; cached results are keyed apart per mode. |
| `void setFastContinueBreakpoints(std::optional<std::unordered_map<std::string, std::set<int>>> breakpoints, bool hookSkippable = false, std::optional<int> stepDepth = std::nullopt)` | Debugger performance: see [Debug hooks](#debug-hooks-debug_hookshpp). |
| `void setFastContinueInterruptFlag(std::shared_ptr<std::atomic<bool>> flag)` | Debugger: forces the next skippable stop to call the hook after all. |
| `FontProvider& fontProvider()` | The provider in use (building the default if needed). |

### Results

Read these after `evaluate()` returns:

| Member | Contents |
|---|---|
| `std::unordered_map<uint32_t, const oscad::ASTNode*> idToNode` | `originalID` → producing AST node. |
| `std::unordered_map<uint32_t, uint32_t> idToCallChain` | `originalID` → index into `callChains_` of the innermost call frame. |
| `std::vector<CallChainEntry> callChains_` | Interned call frames (see below). |
| `std::vector<std::unique_ptr<CSGNode>> csgTree` | The resolved and generated tree. |
| `std::optional<ProfileResult> profileResult` | Set when constructed with `profiling = true`. |
| `std::optional<CoverageResult> coverageResult` | Set when constructed with `coverage = true`. |
| `std::size_t generatedNodeCount` | How many nodes were actually built rather than served from the `ManifoldCache`; a diagnostic. |

## EvalContext (`eval_context.hpp`)

```cpp
static EvalContext makeRoot(const oscad::Scope* rootScope, const oscad::ScopeTable* scopeTable = nullptr);
```

The root context, seeded with OpenSCAD's defaults (`$fn = 0`, `$fa = 12`,
`$fs = 2`, `$t = 0`, `$preview = false`). The caller owns it, so after
`evaluate()` it still holds the script's top-level `$`-variables:

```cpp
EvalContext ctx = EvalContext::makeRoot(used.rootScope.get());
std::unordered_map<std::string, Value> vp{
    {"$preview", Value{true}},
    {"$t", Value{0.25}},
    {"$vpr", Value{makeList({Value{55.0}, Value{0.0}, Value{25.0}})}},
};
auto bodies = ev.evaluate(used.processedNodes, ctx, vp);

for (const auto& [name, value] : ctx.dyn.items())            // every visible $-variable
    std::cout << name << " = " << fmtValue(value) << "\n";
for (const auto& [name, isExplicit] : ctx.dynExplicit.items())
    if (isExplicit) std::cout << name << " was assigned by the script\n";
```

A seeded variable appears in `dyn` but not as explicit in `dynExplicit`, which
is how a host tells "the script set `$fn`" from "I seeded `$fn`".

## Results: ColoredBody (`colored_body.hpp`)

| Field | Meaning |
|---|---|
| `std::optional<manifold::Manifold> body` | 3D geometry. |
| `std::optional<manifold::CrossSection> section` | 2D geometry. Exactly one of `body`/`section` is set, except on a `flatPreview` slab, which keeps its section for the 2D exporters. |
| `std::optional<std::array<float, 4>> color` | RGBA 0 to 1; `nullopt` means no `color()` was applied, so draw in your theme's default colour. |
| `bool flatPreview` | A 2D shape that `toRenderableBodies()` extruded into a slab. |
| `std::optional<uint32_t> sectionId` | The `originalID` a 2D shape is picked by (a `CrossSection` carries no IDs of its own); `toRenderableBodies()` gives the slab this ID. |
| `BodyRole role` | `Normal`, `Highlight` (`#`), `HighlightGhost` (the see-through copy of a `#` operand that an operation consumed: drawing only, never exported), `Background` (`%`), `ShowOnly` (`!`). |
| `std::optional<std::string> exportName` | The name `export_as()` gave it. |
| `std::optional<std::vector<std::array<float, 4>>> triColors` | One RGBA per triangle, set only when a boolean merged differently-coloured operands. `kThemeBodyColor` (`{-1,-1,-1,1}`) and `kThemeCutColor` (`{-2,-2,-2,1}`) entries mean "the theme's default colour" and "the theme's cut-face colour"; export substitutes real colours for them. |
| `std::optional<manifold::MeshGL> rawMesh` / `bool isDisplayOnly()` | Set when a mesh (in practice an open `polyhedron()` or `import()`) could not become a valid Manifold. `body` is then empty and `rawMesh` holds the triangles, so the viewer can still draw them. Such a body takes part in no CSG operation. |

Use `GetMeshGL()` on `body` for drawing. Its `runOriginalID` and `runIndex`
arrays give the provenance runs: run *i* covers `triVerts` entries
`runIndex[i]` to `runIndex[i+1]` (three per triangle) and came from
`runOriginalID[i]`.

```cpp
std::vector<ColoredBody> toRenderableBodies(const std::vector<ColoredBody>& bodies,
                                            double flatHeight = kTopLevel2dHeight);   // 1.0
```

Extrudes each top-level 2D body into a slab `flatHeight` thick (OpenSCAD's
preview height is 1.0), applying any out-of-plane transform it carries. 3D
bodies pass through. Use the default for export; a viewer can pass something
thinner.

## Provenance: idToNode and call chains

```cpp
struct Evaluator::CallChainEntry {
    const oscad::Position* site = nullptr;  // the call site
    uint32_t parent = kNoCallChain;         // the next frame outwards
    bool isModule = false;                  // false for a function call
};
static constexpr uint32_t Evaluator::kNoCallChain = UINT32_MAX;
```

Picking a triangle and walking out to the calls behind it:

```cpp
void describe(const Evaluator& ev, const ColoredBody& cb) {
    manifold::MeshGL mesh = cb.body->GetMeshGL();
    for (size_t run = 0; run + 1 < mesh.runIndex.size(); ++run) {
        uint32_t id = mesh.runOriginalID[run];
        auto node = ev.idToNode.find(id);
        if (node == ev.idToNode.end()) continue;
        const oscad::Position& p = node->second->position();
        std::cout << "triangles " << mesh.runIndex[run] / 3 << ".." << mesh.runIndex[run + 1] / 3
                  << " from " << p.origin << ":" << p.line << "\n";

        auto chain = ev.idToCallChain.find(id);
        uint32_t idx = chain == ev.idToCallChain.end() ? Evaluator::kNoCallChain : chain->second;
        while (idx != Evaluator::kNoCallChain) {           // innermost frame first
            const Evaluator::CallChainEntry& f = ev.callChains_[idx];
            if (f.site) std::cout << "  called from line " << f.site->line
                                  << (f.isModule ? " (module)" : " (function)") << "\n";
            idx = f.parent;
        }
    }
}
```

`oscad::Position` has `origin` (the file), `line` and `column` (1-based) and
`start_offset`/`end_offset` (0-based byte offsets of the node's whole span).

## Errors (`eval_error.hpp`)

- `class EvalError : public std::runtime_error`: a script-level failure.
  `what()` is the full text OpenSCAD would print:
  `ERROR: {message} in file {origin}, line {N}` followed by `TRACE:` lines for
  the call stack. Very deep stacks are shortened, with one
  `... N more frames ...` line.
- `kDebuggingStoppedMessage` (`"Debugging stopped."`) is the `what()` of the
  `EvalError` thrown when a debug hook asks to stop.
- `struct CallStackFrame`: `kind` (`Module` or `Function`), `name`,
  `callPosition`, `declPosition` (module frames only), `declNode`. Passed to
  debug hooks.

Warnings are not exceptions; they arrive through the echo callback as
`WARNING: {message} in file {origin}, line {N}`. A warning raised inside a
library also names the user's own line that led there (`, from {file}, line {N}`)
and adds `TRACE:` lines.

## Values (`value.hpp`)

```cpp
using Value = std::variant<std::monostate,  // undef
                           bool,
                           double,          // OpenSCAD's one number type
                           SharedString,
                           ListPtr,         // std::shared_ptr<const ValueList>
                           OscRange,
                           ObjectPtr,       // std::shared_ptr<const ValueObject>
                           ClosurePtr>;     // function (and, since 1.62.0, module) values
```

Values are immutable and cheap to copy. What a host typically needs:

- `fmtValue(const Value&)`: the value as OpenSCAD's `echo()` prints it.
- `makeList(std::vector<Value>)`: build a list (for example a viewport
  parameter such as `$vpr`).
- A list's elements are `(*listPtr)->items` (iterable); an object's are
  `(*objectPtr)->items`, a `std::vector<std::pair<std::string, Value>>` in
  insertion order.
- `bool` is never a number: `Value{1.0}` and `Value{true}` compare unequal, as
  in OpenSCAD.

## Debug hooks (`debug_hooks.hpp`)

```cpp
struct DebugHooks {
    DebugHookFn  debugHook;   // a stop: inspect, change variables, continue or stop
    ErrorBreakFn errorBreak;  // just before an EvalError is thrown
    ReturnHookFn returnHook;  // a user function returned
};

using DebugHookFn = std::function<DebugAction(int line, int depth, bool forced, bool exprLevel,
                                               const std::string& origin,
                                               const std::vector<CallStackFrame>& callStack,
                                               const DebugFramesFn& getFrame)>;
using ErrorBreakFn = std::function<void(int line, const std::string& header, const std::string& origin,
                                         const std::vector<CallStackFrame>& callStack,
                                         const DebugFramesFn& getFrame)>;
using ReturnHookFn = std::function<void(const std::string& name, const Value& result, int depth)>;
using DebugFramesFn = std::function<std::vector<DebugFrame>()>;

struct DebugAction {
    bool stop = false;                               // abort: evaluate() throws EvalError
    std::unordered_map<std::string, Value> mods;     // rebind let-variables, then continue
};
struct DebugFrame {
    std::unordered_map<std::string, Value> locals;      // localScope + outerScope merged
    std::unordered_map<std::string, Value> localScope;  // this frame's locals and $-variables
    std::unordered_map<std::string, Value> outerScope;  // unshadowed top-level variables
    std::vector<std::string> dynNames;                  // names editable through mods
};
```

`debugHook` is called at every statement, and at finer points inside
statements (ternary and `if` arms, loop iterations, `let` bindings,
list-comprehension clauses, user function call sites and bodies).
`exprLevel = true` marks those finer points; a stepping debugger normally
ignores them for stepping and breakpoints. `forced = true` marks an
unconditional stop: a `breakpoint()` call in the script. `depth` is the user
call-stack depth. `getFrame()` builds variable snapshots lazily, innermost
frame first; call it only when you need them, and only during the callback.

```cpp
DebugHooks hooks;
hooks.debugHook = [](int line, int depth, bool forced, bool exprLevel, const std::string& origin,
                     const std::vector<CallStackFrame>& callStack, const DebugFramesFn& getFrames) {
    DebugAction action;
    if (!exprLevel) {
        std::vector<DebugFrame> frames = getFrames();
        if (!frames.empty())
            for (const auto& [k, v] : frames.front().locals) std::cout << k << "=" << fmtValue(v) << "\n";
    }
    if (line == 3) action.mods["width"] = Value{2.0};   // "set variable", then continue
    return action;
};
hooks.returnHook = [](const std::string& name, const Value& result, int depth) {
    std::cout << name << " returned " << fmtValue(result) << " at depth " << depth << "\n";
};
Evaluator ev(EchoFn{}, nullptr, nullptr, hooks);
```

The hook runs on the evaluating thread and the evaluation waits for it to
return, so an interactive debugger blocks inside the hook (on a condition
variable, for example) until the user chooses to step or continue.
`examples/minimal_debugger.cpp` shows tracing, a breakpoint and a variable
override; `debug_repl.hpp` is the CLI's full gdb-style debugger built on the
same hook.

Also useful from inside a hook:

- `ev.generatePartialTree()`: builds geometry for whatever has been resolved so
  far, for a live view while paused. Call it only synchronously from a hook.
- `ev.lastChildrenPositions()`: for a module call with a `{ ... }` block, the
  (origin, line) of each child statement `children()` could forward to (for a
  "step into child" command).

**Skipping stops.** Calling the hook at every statement is the main cost of
debugging. `setFastContinueBreakpoints(breakpoints, hookSkippable, stepDepth)`
tells the evaluator which stops it may skip without calling the hook:

- With `hookSkippable = true` (only safe during a plain Continue), a stop on a
  line with no breakpoint does not call the hook.
- With `stepDepth` set (for Step Over/Step Out), a stop deeper than `stepDepth`
  on a line with no breakpoint does not call the hook.
- `breakpoints = std::nullopt` goes back to calling the hook everywhere; do
  this the moment a step starts or a pause is requested.

Because the hook is not called while skipping, a UI that wants to pause or
change breakpoints mid-run sets the atomic flag given to
`setFastContinueInterruptFlag()`. The next skippable stop then calls the hook
after all, and clears the flag.

## ManifoldCache (`manifold_cache.hpp`)

```cpp
class ManifoldCache {
public:
    explicit ManifoldCache(unsigned keepRenders = 0);
    void clear();
    size_t size() const;
    // get/put/touch/beginRender: called by the evaluator
};
```

Create one, wrap it in a `std::shared_ptr`, and pass the same one to every
`Evaluator` you create. It is thread-safe. With `keepRenders` N > 0, each
top-level generate drops entries no render has used in the last N renders,
which keeps an animation (new keys every frame) from growing without bound;
0 keeps everything.

```cpp
auto cache = std::make_shared<ManifoldCache>(/*keepRenders=*/4);
for (int frame = 0; frame < 2; ++frame) {
    Evaluator ev(EchoFn{}, nullptr, cache);
    ev.setUsedFileGlobals(used.usedFileGlobals);
    EvalContext ctx = EvalContext::makeRoot(used.rootScope.get());
    ev.evaluate(used.processedNodes, ctx);
    std::cout << ev.generatedNodeCount << " nodes built\n";   // 0 the second time for an unchanged script
}
```

See `examples/manifold_cache_reuse.cpp` and
[Embedding Topics](Embedding-Topics#manifoldcache).

## Profiling (`profile.hpp`)

Construct with `profiling = true`; `profileResult` is then set after
`evaluate()`.

```cpp
struct ProfileResult {
    std::vector<CallSiteProfile> callSites;  // one per call site
    std::vector<ProfilePathNode> paths;      // calling-context tree; paths[0] is <toplevel>
    double resolveTime, generateTime, totalTime, unattributedTime;   // seconds
};
struct CallSiteProfile {
    std::string kind;        // "module" | "child" (reached through children()) | "function"
    std::string name, callerName;   // callerName: enclosing module/function or "<toplevel>"
    std::string callOrigin; int callLine, callColumn;
    std::string declOrigin; int declLine;
    int callCount;
    double selfTime, cumulativeTime;          // seconds
};
```

`ProfilePathNode` has the same fields plus `parent` (index, -1 for the root)
and `children` (indices). `resolveTime` always equals the sum of `selfTime`
over `callSites` plus `unattributedTime`. See
[Embedding Topics](Embedding-Topics#profiling).

## Coverage (`coverage.hpp`)

Construct with `coverage = true`; `coverageResult` is then set after
`evaluate()`.

```cpp
enum class CoverageKind { Statement, Branch, Body };
const char* coverageKindName(CoverageKind);   // "statement" | "branch" | "body"

struct CoverageSpan {
    std::string origin; int line, column, start_offset, end_offset;
    CoverageKind kind;
    bool arm;            // a Statement that is the first of an if/else arm
    std::uint32_t hits;
};
struct CoverageFileSummary {
    std::string origin;
    std::uint32_t statements, statements_hit, branches, branches_hit,
                  bodies, bodies_hit, spans, spans_hit;
    double percent() const;            // over every span; 100 when there are none
    double statement_percent() const;
    double branch_percent() const;
    double body_percent() const;
};
struct CoverageResult {
    std::vector<CoverageSpan> spans;         // every coverable node of every file the run touched
    std::vector<CoverageFileSummary> files;  // one per origin, sorted
    CoverageFileSummary total;               // all files together
};
void summarizeCoverage(CoverageResult& result);   // recompute files/total from spans
```

`summarizeCoverage()` is public so that span lists merged across several runs
(a test suite) can be summarised again. See
[Embedding Topics](Embedding-Topics#coverage).

## Fonts (`font_provider.hpp`)

`FontProvider` is the abstract interface `text()`, `textmetrics()` and
`fontmetrics()` use:

```cpp
class FontProvider {
public:
    virtual FontHandle resolveFont(const std::string& spec) = 0;   // never fails: falls back
    virtual FontMetrics metrics(FontHandle) = 0;
    virtual std::vector<ShapedGlyph> shapeText(FontHandle, const std::string& utf8, const ShapeOptions&) = 0;
    virtual std::optional<std::array<double, 4>> glyphInkBounds(FontHandle, GlyphId) = 0;
    virtual GlyphContours glyphOutline(FontHandle, GlyphId, int segsPerCurve) = 0;
};
```

The built-in implementation, `FreetypeFontProvider`
(`freetype_font_provider.hpp`), uses HarfBuzz and FreeType and resolves
fontconfig-style specs (`"Liberation Sans:style=Bold"`) against the system font
directories without needing fontconfig. Its `listFonts()` returns every face
it can resolve (`FontFace`: `family`, `style`, `path`). See
[Embedding Topics](Embedding-Topics#fonts).

## Export (`export.hpp`)

```cpp
std::vector<std::string> exportModel(const std::string& path, const std::vector<ColoredBody>& bodies,
                                     const ExportOptions& opts = {});
const std::vector<std::string>& exportExtensions();   // ".3mf", ".amf", ".csg", ".dxf", ".pdf", ...
```

Pass the result of `toRenderableBodies()` (default slab height). The format
comes from the path's extension unless `opts.format` names one. Returns warnings
(open shells, mesh problems, slivers removed) instead of logging them; throws
`std::runtime_error` only for no geometry, an unknown format, or a file that
cannot be opened. The 2D formats (SVG, PDF, DXF) throw
`Current top level object is not a 2D object.` for a 3D model.

| `ExportOptions` field | Default | Meaning |
|---|---|---|
| `std::string format` | `""` | `""` takes the format from the extension. |
| `bool asciiStl` | `false` | ASCII instead of binary STL. |
| `bool stripSlivers` | `true` | Remove zero-area faces from the single-mesh formats and repair the T-joints that leaves. |
| `bool splitComponents` | `false` | One object per disconnected piece in the multi-object formats (3MF, AMF, OBJ, PLY, VRML, X3D). Off matches OpenSCAD. |
| `bool splitColors` | `true` | One object per colour (for multi-material printing). Off welds everything into one solid. |
| `ExportSvgOptions svg` | | `fill` (false), `fillColor` ("white"), `stroke` (true), `strokeColor` ("black"), `strokeWidth` (0.35). |
| `ExportPdfOptions pdf` | | `paper` (A4; also A6, A5, A3, Letter, Legal, Tabloid), `orientation` (Portrait; Landscape, Auto), `showScale` (true), `showScaleMsg` (true), `showGrid` (false), `gridSize` (10), `showFilename` (false), `designFilename`, `fill` (false), `fillColor` ("black"), `stroke` (true), `strokeColor` ("black"), `strokeWidth` (0.35), `addMetaData` (true), `metaTitle`, `metaAuthor`, `metaSubject`, `metaKeywords`. `paperFromName()` and `orientationFromName()` convert names. |
| `ExportPovOptions pov` | | `std::optional<ExportPovCamera> camera`: `vpt[3]`, `vpr[3]`, `distance`, `fov` (22.5). None frames the model's bounding box. |
| `const std::vector<std::unique_ptr<CSGNode>>* csgTree` | `nullptr` | `.csg` only, and required there: the tree the bodies came from, `&evaluator.csgTree` after `evaluate()`. Borrowed for the call. |

```cpp
ExportOptions opts;
opts.splitComponents = true;
for (const std::string& w : exportModel("model.3mf", toRenderableBodies(bodies), opts))
    std::cerr << "WARNING: export: " << w << "\n";
```

A host that keeps the tree from render to export, for `.csg`, can call
`trimCsgTree(tree)` to drop everything the writer does not read.

The individual writers (`writeStl`, `writeThreeMf`, `writeSvg`, ...) and
`splitBodiesForExport()` are also public, but `exportModel()` is the entry
point that applies the union, the colour split and the repair policy
consistently. See [Embedding Topics](Embedding-Topics#export).
