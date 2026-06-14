# Homework 5 — Expression Tree in C++

**Course:** CSE 374: Intermediate Programming Concepts and Tools  
**Institution:** University of Washington  
**Term:** Fall 2020

---

## Overview

This assignment implements a symbolic math expression tree in C++ using object-oriented design: abstract base classes, polymorphism, operator overloading, and `shared_ptr` for memory management. Expressions can be constructed, printed, deep-copied, evaluated, and plotted.

### Class Hierarchy

All expression types inherit from the abstract `Expr` base class (inside the `expr` namespace), which declares four pure virtual methods:

| Method | Description |
|---|---|
| `clone()` | Deep copy of the expression tree |
| `setVariables(map)` | Substitute named variables with numeric values; returns a new tree |
| `evaluate()` | Evaluate a fully-substituted expression to a `double` |
| `toString()` | Produce a parenthesized string representation |

**Concrete subclasses:** `Num` (literal), `Var` (named variable), `Sum`, `Prod`, `Pow`

Operator overloads for `+`, `*`, and `^` allow natural expression construction:
```cpp
ExprPtr e = var("m") * (var("x") ^ num(2)) + var("b");
```

### Plotting

A second `main` (`plot.cc`) uses the expression tree to evaluate `y = 0.5x + 3` (line) and `y = 0.5x² + 3` (curve) over 101 evenly-spaced x-values from −5 to 5, writes the results as CSV files, then `plot_png.py` renders them as PNGs using matplotlib.

---

## Repository Structure

```
hw5/
├── README.md    ← you are here
└── src/         ← private submodule (source, headers, Makefile, output plots)
```

> **A note on academic integrity:** Source code is kept private to protect the integrity of UW's CSE 374 course. If you are a recruiter or collaborator and would like to review the code, please reach out directly.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| C++14 | Implementation language |
| `g++` | Compilation with `-Wall` |
| `make` | Build system |
| `shared_ptr` | Automatic memory management |
| Python 3 / matplotlib | Plot rendering |
