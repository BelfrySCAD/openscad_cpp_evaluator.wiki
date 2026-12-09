# Language Syntax

## Comments

```openscad
// line comment

/* block
   comment */
```

Comments mean nothing to the evaluator. Block comments of the form `/* [Name] */` on their own line are read by Customizer-style front ends (OpenSCAD's, BelfrySCAD's) as parameter group headers, which is a host convention rather than part of the language.

## Values and types

| Type | Literals | Notes |
|---|---|---|
| Number | `1`, `-3.5`, `1e6` | All numbers are double-precision floats. `inf`, `-inf` and `nan` can arise from arithmetic. |
| Boolean | `true`, `false` | |
| String | `"hello"` | Escapes: `\"` `\\` `\n` `\t` `\r` `\xNN` `\uXXXX` `\UXXXXXX`; any other escape warns "Undefined escape sequence" |
| Vector / list | `[1, 2, 3]`, `[[0,0],[1,0]]` | Heterogeneous lists are allowed: `[1, "a", true]` |
| Range | `[0:10]`, `[0:0.5:10]` | `[start:end]` or `[start:step:end]`; every part must be a number, or the range is `undef` and warns. See [Backwards ranges](#backwards-ranges) |
| Undefined | `undef` | The result of any unset variable or failed operation |
| Function | `function (x) x*x`, `function cos` | First-class; assignable and callable. `function NAME` is an [extension](Language-Extensions#functions-and-modules-as-values) |
| Module | `module (s) { cube(s); }`, `module box` | **Extension**: a module as a value, called as a statement. See [Language Extensions](Language-Extensions#functions-and-modules-as-values) |
| Object | `object(a=1, b=2)` | Key/value container; see [Functions](Language-Functions#objects) |

### Truthiness

`false`, `undef`, `0`, `""` and `[]` are false. Everything else is true.

## Variables

```openscad
width  = 20;
height = width / 2;
```

Variables are **not** assignable in the imperative sense. Within a scope, every assignment is hoisted and the **last** assignment wins, no matter where a value is read:

```openscad
x = 1;
echo(x);   // ECHO: 2   — the later assignment wins
x = 2;
```

This is the single most surprising rule in the language. If you want sequential behavior, use `let()` or a module/function parameter instead.

Assignments inside `{ }`, module bodies, `for` bodies and `let()` are scoped to that block and do not leak outward.

### Constants by convention

Names in ALL_CAPS are conventionally treated as constants, but the language does not enforce anything.

## Operators

In order of increasing precedence:

| Operator | Meaning |
|---|---|
| `? :` | Ternary conditional |
| `\|\|` | Logical or (short-circuits) |
| `&&` | Logical and (short-circuits) |
| `==` `!=` | Equality |
| `<` `<=` `>` `>=` | Comparison |
| `\|` | Bitwise or |
| `&` | Bitwise and |
| `<<` `>>` | Shift left / right |
| `+` `-` | Add / subtract (also vector-wise, and `+` concatenates nothing — use `concat`) |
| `*` `/` `%` | Multiply / divide / modulo (see below — `%` is not the modulo most languages give you) |
| `!` `~` | Logical not, bitwise not |
| `-` `+` | Unary sign |
| `^` | Exponentiation (right-associative) |
| `[i]` `.name` | Index / member access |

### Vector and matrix arithmetic

`*` is overloaded:

```openscad
[1,2,3] * 2            // [2,4,6]        — scalar product
[1,2,3] * [4,5,6]      // 32             — dot product
[[1,0],[0,1]] * [2,3]  // [2,3]          — matrix × vector
[[1,0],[0,1]] * [[1,2],[3,4]]            // matrix × matrix
```

`+` and `-` are element-wise on equal-length vectors.

`/` divides either way round: `[10,20] / 2` is `[5,10]`, and `2 / [1,4]` is `[2,0.5]`.

### Numeric edge cases

`%` is C's `fmod`, **not** the floored modulo Python and many other languages use — the result carries the sign of the **left** operand:

```openscad
echo(-7 % 3);      // -1, not 2
echo(7 % -3);      //  1
echo(7.5 % 2);     //  1.5
```

If you want a result that is always positive, use BOSL2's `posmod()`, which exists precisely because of this.

Division and exponentiation follow IEEE rather than raising:

```openscad
echo(5 / 0);       // inf
echo(0 / 0);       // nan
echo(5 % 0);       // nan
echo(0 ^ -1);      // inf
```

An operation with operands it has no meaning for produces `undef` **and a warning naming both types**, so a misspelled variable reaching arithmetic says so rather than quietly poisoning the result:

```
WARNING: undefined operation (undefined + number)
```

Note that a bad value *inside* a vector is not a top-level failure and stays quiet: `[1,"a"] * 2` is `[2, undef]`, no warning.

### Bitwise operators

`|`, `&`, `~`, `<<` and `>>` work on ordinary numbers, as in OpenSCAD (added there in 2025): each operand is truncated toward zero to a 64-bit integer, the operation is done in two's complement, and the result is a number again. `>>` of a negative number keeps the sign. A shift amount outside `0 … 63`, or an operand that is not a number, gives `undef` with a warning.

```openscad
echo(5 | 2, 6 & 3, 1 << 4, ~0, -16 >> 2);   // 7, 2, 16, -1, -4
echo(3 & 1 == 1);                          // true: & binds tighter than ==
echo(1 + 1 << 2);                          // 8: + binds tighter than <<
```

Unlike C, `&` and `|` bind more tightly than the comparisons, so `x & 1 == 0` means `(x & 1) == 0`.

### Indexing

```openscad
v = [10, 20, 30];
v[0]        // 10
v[9]        // undef  — out of range is never an error
s = "abc";
s[1]        // "b"
```

`.x`, `.y` and `.z` read elements 0, 1 and 2 of a list, as in OpenSCAD: `v.y` is `v[1]`. Past the end they are `undef`, like an index.

## Control flow

### `if` / `else`

As a statement:

```openscad
if (x > 10) {
    cube(x);
} else if (x > 5) {
    sphere(x);
} else {
    cylinder(h=x, r=1);
}
```

As an expression, use the ternary operator:

```openscad
size = x > 10 ? 20 : 5;
```

### `for`

```openscad
for (i = [0:5])       translate([i*10, 0, 0]) cube(5);
for (i = [0:0.5:5])   translate([i*10, 0, 0]) cube(5);
for (v = [3, 7, 11])  translate([v, 0, 0])    cube(2);
```

Multiple loop variables nest, rightmost fastest, and a later range **may depend on an earlier variable**:

```openscad
for (i = [0:2], j = [0:i])
    translate([i*10, j*10, 0]) cube(5);
```

An implicit `union()` wraps everything a `for` produces. A `for ()` with no
loop variables runs its body zero times, as in OpenSCAD.

### Backwards ranges

A range whose start is already past its end produces nothing, and the loop
body never runs:

```openscad
for (x = [3:1]) echo(x);    // nothing -- and a warning
```

Almost always that is `[3:-1:1]` typed wrong, so it earns a warning:

```
WARNING: begin is greater than the end, but step is positive
```

**Writing the step out silences it.** An explicit step is taken as a
statement of intent, so these are all quiet:

```openscad
for (x = [3:-1:1]) echo(x);    // 3, 2, 1
for (x = [1:3])    echo(x);    // 1, 2, 3
for (x = [1:1:3])  echo(x);    // 1, 2, 3
for (x = [3:1:1])  echo(x);    // nothing, but you said `1`, so no warning
```

**A zero step never reaches its end.** Iterating `[0:0:5]` — in `for`, a list
comprehension, `intersection_for` or `children()` — yields nothing and warns, as
OpenSCAD does:

```
WARNING: Bad range parameter in for statement: too many elements (4294967295)
```

A zero step counts as ascending, so a range whose end is not above its start,
`[0:0:0]` or `[5:0:0]`, just yields nothing, with no warning (since 1.64.0).

The backwards-range warning belongs to the range itself, not to the loop, so a range that is
built and never iterated still reports:

```openscad
r = [5:0];                     // warns here
```

It covers every construct that can build a range — `for`, list
comprehensions, `intersection_for`, `chr()` and `children()`.

> **Difference from OpenSCAD.** OpenSCAD warns for the explicit forms too,
> reporting `[3:1:1]` and `[0:-1:3]` as well. The evaluator stays quiet on those:
> if you wrote the step, you meant it. The two-argument case reports
> identically in both.

### `intersection_for`

Same iteration syntax, but intersects the results instead of unioning them:

```openscad
intersection_for (a = [0:60:120])
    rotate([0, 0, a]) cube([100, 20, 20], center=true);
```

### `let`

Binds values for the duration of an expression or block. Unlike a plain assignment, `let` bindings are sequential — a later binding can see an earlier one:

```openscad
let (a = 5, b = a * 2)
    cube([a, b, 1]);

x = let (t = 3) t * t;     // 9
```

A name repeated within one `let` keeps its **first** value. The later
right-hand side is still evaluated, then discarded with a warning:

```openscad
echo(let (a = 1, a = a + 3) a);   // 1
// WARNING: Ignoring duplicate variable assignment "a" = 4
```

### `each`

Flattens one level when building lists or emitting children:

```openscad
a = [1, 2, [3, 4]];
b = [for (v = a) each v];     // note: `each` on a non-list yields the value itself
```

## Modules

A module produces geometry. It never returns a value.

```openscad
module washer(od=20, id=10, h=2) {
    difference() {
        cylinder(h=h, d=od);
        translate([0,0,-1]) cylinder(h=h+2, d=id);
    }
}

washer();
washer(od=30, id=12);
washer(30, 12, 3);          // positional
```

Parameters may have defaults; arguments may be positional, named, or both (positional first).

Modules may be recursive, up to **16,384** nested module calls; past that the render stops with `Recursion detected calling module '…'`. OpenSCAD's own limit is about 14,000.

### Children

A module can accept a block of child geometry:

```openscad
module shifted(d=10) {
    children();              // all children
    translate([d,0,0]) children();
}

shifted(20) { cube(5); sphere(3); }
```

| Form | Meaning |
|---|---|
| `children()` | All children, as an implicit union |
| `children(i)` | The `i`-th child (0-based) |
| `children([a:b])` | A range of children |
| `children([i, j, k])` | A selected list of children; an entry that is not a number, or is out of range, is skipped with a warning |
| `children(separate=true)` | All children, spliced in as **separate statements** — see below |
| `$children` | How many child *statements* the call was given |

`children(undef)` is not `children()`: like any index that is not a number, list or range, it warns and selects nothing.

`$children` counts **statements in the `{ }` block**, not the geometries they produce. `if (false) sphere();` still counts as one child, and a `children()` call that forwards nothing still counts as one.

#### `separate=true` — children as separate statements

> **Extension**: feature name `separate-children`. Detect it with [`supported_feature("separate-children")`](Language-Extensions#feature-detection), which is `0` where it is missing. OpenSCAD does not *reject* the argument: it warns `variable "separate" not specified as parameter`, ignores it and renders something else, so a guard is the only way a script can refuse to run there.

`children()` hands its children over as **one** operand, so this does not do what it looks like:

```openscad
module frame() { difference() children(); }
frame() { cube(50, center=true); sphere(30); }   // -> the UNION, not the difference
```

`difference()` received a single grouped operand and had nothing to subtract from it. `separate=true` hands them over individually instead:

```openscad
module frame() { difference() children(separate=true); }
frame() {
    cube(50, center=true);   // child 0 -- the positive operand
    sphere(30);              // subtracted
    cylinder(h=99, r=8);     // subtracted
}
```

It works with an index, and positionally:

```openscad
children([0:2], separate=true)
children([0:2], true)
```

#### They become real statements

`separate=true` does not tag the geometry — it **splices the forward into the surrounding block**, as one `children(k)` statement per child. So the children are countable and indexable like any others:

```openscad
module inner() { echo($children); }
module outer() { inner() { children([0:2], separate=true); }; }
outer() { cube(1); cube(2); cube(3); }     // inner sees 3, not 1
```

That is what makes a **recursive n-ary module** possible — one that peels a child off and forwards the rest to itself:

```openscad
module peel() {
    echo($children);
    if ($children > 1) peel() { children([1:$children-1], separate=true); }
}
peel() { cube(1); cube(2); cube(3); }      // 3, then 2, then 1
```

Without it the recursive call would see `$children == 1` every time — a `children()` call is one statement however many shapes it carries — and the recursion could never make progress.

> **This is where `$children` diverges from OpenSCAD**, and it is the only place it does. See [Differences](Language-Reference#differences-from-openscad).

Worth knowing:

- **`intersection()` is the case with no workaround.** For `difference()` you could already write `difference() { children(0); children([1:$children-1]); }`, because `A - (B ∪ C)` equals `A - B - C`. That trick does not work for `intersection()`, where `A ∩ (B ∪ C)` is not `A ∩ B ∩ C`.
- **One child statement is still one operand.** A child that is a `for` loop, or a library call emitting several bodies, stays a single operand — the ordinary [statements-not-bodies](Language-Boolean-Operations#statements-not-bodies) rule. `separate=true` splices *statements*, never the bodies inside one.
- **It applies to the operator immediately enclosing it.** In `difference() translate([0,0,0]) children(separate=true);` the children belong to `translate()`, which unions them, so `difference()` still sees one operand.
- **It stops at the module boundary.** A module is its own shape; that it forwards its children separately is its business, not its caller's:

  ```openscad
  module pass() { children(separate=true); }
  difference() pass() { a; b; }     // a ∪ b -- pass() is one operand
  ```

  Put the operator and the `children(separate=true)` call in the *same* module, as `frame()` does above, and it works however deeply that module is nested.
- **No effect on `union()`, `hull()` or `minkowski()`** — they either give the same answer or already treat the children separately.
- **0 or 1 child is a silent no-op.** Nothing to separate, no warning. A forward that selects *nothing* contributes **zero** statements, so a block can hold fewer statements than it has lines.

## Functions

A function returns a value and contains exactly one expression.

```openscad
function area(w, h) = w * h;

function fib(n) = n < 2 ? n : fib(n-1) + fib(n-2);
```

Recursion is supported. There is no loop construct inside a function — use recursion or a list comprehension.

### Function literals

```openscad
sq   = function (x) x * x;
echo(sq(4));                       // 16

function apply(f, v) = [for (x = v) f(x)];
echo(apply(sq, [1,2,3]));          // [1, 4, 9]
```

`is_function(x)` is true for a function value. A named function referenced by bare name is not a value at all: `fib` alone is an unknown variable (a warning and `undef`), so `is_function(fib)` is `false`, matching OpenSCAD. To get a named function as a value, write `function fib` or `function_ref("fib")`, both [extensions](Language-Extensions#functions-and-modules-as-values).

## List comprehensions

```openscad
squares = [for (i = [0:5]) i*i];                       // [0,1,4,9,16,25]
evens   = [for (i = [0:20]) if (i % 2 == 0) i];        // filter
pairs   = [for (i = [0:2], j = [0:2]) [i, j]];         // nested
running = [for (i = 0, s = 0; i < 5; i = i+1, s = s+i) s];   // C-style
flat    = [for (v = [[1,2],[3,4]]) each v];            // [1,2,3,4]
scaled  = [for (i = [0:3]) let (k = i*2) k + 1];       // let inside
```

The C-style form is `for (init; condition; increment)` and may declare and update several variables.

`if`/`else` inside a comprehension:

```openscad
signs = [for (i = [-2:2]) if (i < 0) "neg" else "nonneg"];
```

## `include` and `use`

```openscad
include <BOSL2/std.scad>
use <helpers.scad>
```

| | `include <f>` | `use <f>` |
|---|---|---|
| Module/function definitions | imported | imported |
| Top-level variable assignments | imported | **not** imported |
| Top-level geometry in the file | **rendered** | not rendered |

Angle brackets search, in order: the directory of the including file, each directory in `OPENSCADPATH` (`:`-separated, `;` on Windows), the user's libraries folder, and the libraries installed beside the program, as OpenSCAD does. `OPENSCADPATH` adds to the last two rather than replacing them.

A `use`d file's top-level assignments are evaluated **once** per run. OpenSCAD re-evaluates them on every call into the file, which is slow and gives the same answer; an `echo()` in such an assignment therefore prints once here and once per call there.

Because `include` brings in top-level assignments, a library's defaults can be overridden simply by assigning after the include.

## Assertions and echo

```openscad
assert(w > 0, "width must be positive");
echo("w =", w, "h =", h);
```

Both exist in statement form (`echo(...);`) and expression form (`echo(...) expr`, `assert(...) expr`), the latter passing the following expression through unchanged — useful for instrumenting a function body:

```openscad
function safe_div(a, b) = assert(b != 0, "divide by zero") a / b;
```

`assert(condition, message)` follows OpenSCAD, with one deliberate difference:

- **A passing assertion does not evaluate its message.** Like `||`, it stops once the condition is true, so building the message with `str(...)` costs nothing until it is needed. OpenSCAD evaluates the message every time, so a message containing `echo()`, an unknown variable or something that warns prints there even when the assertion passes, and stays silent here. BOSL2 validates its arguments this way, so this is worth a few percent on BOSL2 models. Warnings about extra or misnamed arguments to `assert()` itself still appear on every call.
- **`assert()` with no condition fails** (`Assertion failed`).
- **The condition is quoted as OpenSCAD spells it**, with every operator in parentheses: `assert(a + 1 > b)` reports `'((a + 1) > b)'`.
- **The message prints as `echo()` prints it:** a string in quotes, a number or list as itself, `undef` as `undef`:

```
ERROR: Assertion '(w > 0)' failed: "width must be positive"
ERROR: Assertion 'false' failed: 42
```

`echo()` output goes to the host's echo callback; the command-line tool prints it.

## Errors

A runtime error names the file, line and column, and stops the evaluation. A host that installs an error hook (the CLI's `--debug` REPL does) can stop at the failing line instead, with the frame that caused it still there to inspect.

Out-of-range indexing, unknown variables and unknown functions are **not** errors — they produce `undef`. An unknown variable or function warns (`Ignoring unknown variable "x"`, `Ignoring unknown function 'f'`, quoted as OpenSCAD quotes them); a bad index is silent.
