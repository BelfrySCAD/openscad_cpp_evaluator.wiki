# openscad_cpp_evaluator

A C++20 library that runs [OpenSCAD](https://openscad.org) scripts and builds their geometry with [Manifold](https://github.com/elalish/manifold). It implements the whole OpenSCAD language plus a set of extensions, and exports to 3MF, STL, OBJ, AMF, OFF, PLY, VRML, X3D, POV-Ray, SVG, PDF, DXF and OpenSCAD's own `.csg`. It is the evaluator behind [BelfrySCAD](https://github.com/BelfrySCAD/BelfrySCAD), but has no GUI of its own: a host program embeds it through its C++ or Python API.

```sh
pip install openscad-cpp-evaluator
```

## The language

- **[Language Reference](Language-Reference)**: the language as this evaluator implements it, and where it differs from OpenSCAD
- **[Cheat Sheet](Cheat-Sheet)**: everything on one page
- **[Extensions](Language-Extensions)**: what this evaluator adds, and how a script detects it with `supported_feature()`

## The library

- **[Library Overview](Library-Overview)**: the pipeline, threads, geometry-to-source mapping, building and installing
- **[C++ API](Cpp-API)** and **[Python API](Python-API)**
- **[Embedding Topics](Embedding-Topics)**: output and cancellation, debugging, caching, profiling, coverage, fonts, export

## The command line

- **[Command Line](Command-Line)**: `openscad-cpp-evaluator`, a small front end for running, profiling and debugging a script
