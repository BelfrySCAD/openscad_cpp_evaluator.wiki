# Command Line

`openscad-cpp-evaluator` runs one `.scad` file through the evaluator and writes the result to a file. It is a small front end for checking scripts and exports. It also has an interactive debugger and a profiler. It is not a replacement for the `openscad` command: for the full OpenSCAD-style command line (`-D`, `-p`/`-P`, `--animate`, PNG output, `--docsgen`, `--test`), use [BelfrySCAD](https://github.com/BelfrySCAD/BelfrySCAD)'s `belfryscad` command, which drives this library.

## Getting it

The CLI is built with the library. It is not part of the Python package.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target openscad-cpp-evaluator
build/tools/cli/openscad-cpp-evaluator model.scad -o model.stl
```

## Usage

```
openscad-cpp-evaluator <input.scad> -o <output> [--format FORMAT] [--ascii-stl]
                       [--profile FILE [--profile-format text|csv]
                                       [--profile-sort self|cumulative|calls|name]
                                       [--profile-min-self SECONDS] [--profile-min-calls N]]
                       [--debug] [--strict-commas]
```

The input file and `-o` are both required. Running with neither prints the usage line and exits with status 1.

| Option | Meaning |
|---|---|
| `-o FILE` | Write the result here. |
| `--format FORMAT` | Output format, overriding the file extension. Any format the library exports: `3mf` `amf` `csg` `dxf` `obj` `off` `pdf` `ply` `pov` `stl` `svg` `wrl` `x3d`. |
| `--ascii-stl` | Write STL as text instead of binary. |
| `--profile FILE` | Time every user module and function call site and write a report to `FILE`. See [Profiling](#profiling). |
| `--profile-format text\|csv` | Report format. Default `text`. |
| `--profile-sort KEY` | Order rows by `self` time (default), `cumulative` time, `calls`, or `name`. |
| `--profile-min-self SECONDS` | Leave out call sites whose self time is below this. |
| `--profile-min-calls N` | Leave out call sites called fewer than `N` times. |
| `--debug` | Start the interactive debugger instead of running straight through. See [Debugger](#debugger). |
| `--strict-commas` | Treat a trailing comma in an argument list or a `let`/`for` assignment list as a syntax error, as OpenSCAD 2021.01 did. |

### Output formats

Without `--format`, the format comes from the extension of the `-o` file.

SVG, PDF and DXF are 2D formats and refuse a 3D model (`Current top level object is not a 2D object`). The other formats are 3D formats and refuse a purely 2D model (`Current top level object is not a 3D object`). The CLI writes every format with its default options. PDF page setup, SVG stroke and fill, the 3MF/AMF/OBJ object split and colour handling are available through the library's `ExportOptions`; see [Embedding Topics](Embedding-Topics).

## Output and exit status

- `echo()` output, warnings and `PROFILE:` lines from `profile_time()` go to standard output as they happen, followed by `Exported to FILE` on success.
- Problems found while writing the file (open edges, self-intersections and the like) are printed to standard error as `WARNING: export: ...`. They do not stop the export.
- A parse error or evaluation error is printed to standard error as OpenSCAD prints it, with `TRACE:` lines for the call stack, and the exit status is 1. Nothing is written.

```
$ openscad-cpp-evaluator e.scad -o e.stl
ECHO: "hi"
ERROR: Assertion 'false' failed: "boom" in file e.scad, line 2
TRACE: called by 'assert' in file e.scad, line 2
$ echo $?
1
```

## Profiling

`--profile FILE` turns on per-call-site timing for the run and writes a report:

```
Profile report for p.scad

Total time:      0.000474s
  resolve:       0.000290s
  generate:      0.000184s
  unattributed:  0.000065s

kind     name                     caller                   location                      calls      self(s)  cumulative(s)
module   part                     <toplevel>               p.scad:2:1                        1     0.000225       0.000225
```

*resolve* is the time spent running the script and building the CSG tree, and *generate* is the time spent building the geometry. Each row is one call site (file, line and column). *self* excludes time spent in calls made from it and *cumulative* includes it. With `--profile-format csv`, the summary comes first as `#` comment lines, then a CSV header and one row per call site:

```
kind,name,caller,call_origin,call_line,call_column,call_count,self_time,cumulative_time
```

To time one part of a script instead, wrap it in [`profile_time()`](Language-Extensions).

## Debugger

`--debug` opens a gdb-style prompt before anything runs. Set breakpoints, then `run`:

```
$ openscad-cpp-evaluator part.scad -o part.stl --debug
Reading symbols from part.scad...
(scad-dbg) break 2
Breakpoint set at part.scad:2
(scad-dbg) run
Breakpoint hit at part.scad:2
     1	module part(n) for (i = [0:n]) translate([i * 2, 0, 0]) cube(1);
->   2	part(3);
(scad-dbg) step
```

The first statement of the main file always pauses once, before any breakpoint. Pressing Ctrl+C while the script runs pauses it the same way. Pressing Enter on a blank line repeats the last step, next, child, continue, finish, restart or list command.

**Before `run`:**

| Command | Does |
|---|---|
| `run`, `r`, `restart` | Start evaluating the script |
| `break [file:]line`, `b` | Set a breakpoint |
| `delete [file:]line`, `d` | Delete a breakpoint (no argument: delete all) |
| `info breakpoints` / `info modules` / `info functions` | List breakpoints, or the user-defined modules or functions |
| `list [line\|name]`, `l` | Show source around a line, or a function or module (`foo`, or `function:foo`/`module:foo` when both exist) |
| `quit`, `q`, `exit` | Exit without running |
| `help`, `h` | Show the command list |

**While paused:**

| Command | Does |
|---|---|
| `continue`, `c` | Resume until the next breakpoint |
| `step`, `s` | Step into the next statement or call |
| `next`, `n` | Step over the next statement, without going into calls |
| `finish`, `fin` | Run until the current call returns |
| `child`, `sc` | Run until `children()` hands control to one of this call's own `{ ... }` children, or the call returns |
| `stop` | Abort this run and go back to the prompt before `run` |
| `restart`, `r` | Abort this run and start again |
| `print <name>`, `p` | Print a variable |
| `backtrace`, `bt`, `where` | Show the call stack, innermost first |
| `up` / `down` / `frame [n]`, `f` | Select the caller frame, the callee frame, or frame `n` |
| `info variables` | List the selected frame's variables |
| `info breakpoints` / `info modules` / `info functions` | As before `run` |
| `list`, `break`, `delete` | As before `run` |
| `set <name>=<value>` | Change a variable's value when the script resumes (number, `true`/`false`, or a `"string"`) |
| `quit`, `q`, `exit` | Abort evaluation |

The same debugging hooks are available to programs that embed the library; see [Embedding Topics](Embedding-Topics).
