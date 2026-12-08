# Boolean Operations

Booleans work on 3D solids **or** 2D shapes — the operation dispatches on the type of its children. In a boolean that mixes the two, the **first** child decides: children of the other dimension are dropped with OpenSCAD's warnings (`Mixing 2D and 3D objects is not supported`, `Ignoring 2D child object for 3D operation`).

The CSG kernel is [Manifold](https://github.com/elalish/manifold).

---

## `union`

| `union()` | `difference()` | `intersection()` |
|:---:|:---:|:---:|
| <img src="images/lang/union.png" width="190"> | <img src="images/lang/difference.png" width="190"> | <img src="images/lang/intersection.png" width="190"> |

*The same two children throughout — `cube(16, center=true)` and `sphere(d=21)`.*

```openscad
union() { ... }
```

Merges all children into one solid.

```openscad
union() {
    cube(10, center=true);
    sphere(7, $fn=32);
}
```

**`union()` is implicit.** Every scope already unions its geometry, so the explicit call is only needed when you want to group several statements as a single operand of an enclosing operation:

```openscad
difference() {
    union() { cube(10); translate([10,0,0]) cube(10); }   // both are the positive
    cylinder(h=30, r=2, center=true);
}
```

---

## `difference`

```openscad
difference() { ... }
```

Subtracts every child after the first from the first.

```openscad
difference() {
    cube(20, center=true);
    cylinder(h=30, r=6, center=true);       // a hole through Z
    translate([0,0,8]) cube([30,30,5], center=true);
}
```

Make subtracting solids overhang the surfaces they cut through. A cutter whose face lies exactly on the surface it cuts can leave a zero-thickness sliver that shows as visual noise and can confuse slicers:

```openscad
difference() {
    cube(10);
    translate([5, 5, -1]) cylinder(h=12, r=2);   // -1 and +2 give clearance at both ends
}
```

### Statements, not bodies

The **first top-level statement** is the positive; everything after it subtracts. If that first statement produces several bodies, they are all unioned together first and *all* of them form the positive:

```openscad
difference() {
    my_module();      // even if my_module() emits 3 separate bodies, all 3 are the positive
    cylinder(r=1, h=99, center=true);
}
```

This matters with libraries like BOSL2, where an `attachable()` call routinely emits a parent body plus attached children from one statement.

It is also why `difference() children();` gives you the **union** rather than a difference: `children()` is a single statement however many shapes it forwards, so all of them become the positive operand and nothing is left to subtract. To hand them over individually, ask for it:

```openscad
module frame() { difference() children(separate=true); }

frame() {
    cube(50, center=true);   // child 0 -- the positive
    sphere(30);              // subtracted
    cylinder(h=99, r=8);     // subtracted
}
```

See [Syntax → separate=true](Language-Syntax#separatetrue--children-as-separate-statements) for the full rule, including what it does under `intersection()` — the case with no workaround, since `A ∩ (B ∪ C)` is not `A ∩ B ∩ C`.

---

## `intersection`

```openscad
intersection() { ... }
```

Keeps only the volume common to every child.

```openscad
intersection() {
    cube(20, center=true);
    sphere(13, $fn=48);
}
```

See also [`intersection_for()`](Language-Other-Modules#intersection_for), which intersects the results of a loop.

---

## Empty operands

Set semantics are followed exactly:

| Case | Result |
|---|---|
| `union()` with an empty contributor | The empty one is skipped |
| `intersection()` with any empty child | Empty (`∅ ∩ B = ∅`) |
| `difference()` whose **first** operand is empty | Empty (`∅ − B = ∅`) |

Which statements count as operands follows OpenSCAD: a statement is one if it builds a node, whatever that node turns out to contain.

| Statement that draws nothing | In `intersection() { cube(10); X; }` |
|---|---|
| a call to a module (built-in or your own), a `for` loop, `let() {}` | an empty operand: the result is empty |
| an `if` that takes its branch, even one that draws nothing, such as `if (true) {}` | an empty operand: the result is empty |
| `if (false) x;` with no `else`, a bare `{ }` block, a `*`-disabled statement | not an operand: the cube is kept |

So `if (show) part();` drops out cleanly when `show` is false, but a module whose body draws nothing still empties the intersection. That is how BOSL2's `partition() if ($idx==0) ...` shows one piece alone. A `%` (background) child is not an operand at all: it is skipped, so in `difference() { %a; b; c; }` the minuend is `b`, and `intersection() { a; %b; }` is just `a`. Every statement is still *evaluated* — side effects like `echo()` still run — even when its geometry is ultimately discarded.

This is what stops internal clipping geometry (for example the cutting cube inside BOSL2's `half_of()`) from escaping as a stray box when the object it was meant to clip has been filtered away.

---

## Invalid operands

If one operand's vertex data is broken (a `nan` coordinate), it is dropped from the operation rather than poisoning the whole result. Without this, a single bad sub-body could silently zero out an entire large union. A warning gives the reason a body was rejected.

An **open** mesh is handled differently: there is no solid for a boolean to operate on, so it is skipped by the operation and passed through to the result unchanged as a display-only surface, and its siblings still combine normally. See [3D Primitives](Language-3D-Primitives#when-the-mesh-isnt-a-closed-solid).

---

## Performance

Boolean operations dominate render time for large models. Two things help:

- **The content-hash cache.** A host that keeps a `ManifoldCache` between runs does not recompute an unchanged subtree. Structuring a model so that edits touch only one branch keeps re-runs fast.
- **Profiling.** The evaluator can time every user module and function call site (the CLI's `--profile`), and [`profile_time()`](Language-Extensions#profile_time) times a block from inside the script.

As a *statement*, `render()` exists for OpenSCAD compatibility and is a pass-through here. As an *expression* it measures geometry instead of drawing it — see [Other Modules](Language-Other-Modules#render).
