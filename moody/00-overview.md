# Moody — Overview

> *"Just me learning Go from scratch. Each file covers something I went through
> during the course."* — the project's own README.

## What it is

**Moody** is a learning playground, not an app. It's a collection of standalone Go
files, where **each file is a self-contained lesson** on one language topic —
printing, variables, loops, functions, pointers, maps, and so on. Every file is its
own `package main` with its own `func main()`, so you run them **one at a time**:

```bash
go run <filename>.go
```

Alongside the per-topic files there's a small **"bill" mini-project** that gets
rebuilt several times across sub-folders, each version adding one new capability
(user input → parsing floats → structs & methods → saving to a file). That
progression is the closest thing to a "real program" in the repo and gets its own
page.

## Two kinds of content

| Kind | Where | Purpose |
|------|-------|---------|
| **Topic lessons** | `interngoLang/*.go` and `for.go` | One concept per file, run individually |
| **Bill mini-project** | `interngoLang/<subfolder>/` (main.go + bill.go) | A runnable program rebuilt in stages |
| **Notes** | `whatilearned.md` | My own observations after each topic |

## Project layout

```
Moody/
├── README.md                 ← project intro
├── whatilearned.md           ← personal course notes / observations
├── for.go                    ← a tiny standalone for-loop test
└── interngoLang/
    ├── FirstCode.go          ← the very first file
    ├── printing.go           ← Printf format verbs (%v %T %d %f …)
    ├── variables.go          ← var / :=, int sizes, floats
    ├── Booleans.go           ← comparisons, if/else, continue/break
    ├── loops.go              ← for loops + for-range
    ├── arrays.go             ← arrays vs slices, ranges
    ├── rage-built-in-types.go← range over slices, maps, strings
    ├── maps.go               ← make, comma-ok, delete, range
    ├── functions.go          ← functions, funcs as arguments
    ├── multiple_return_values.go ← returning more than one value
    ├── variadic-func.go      ← variadic (…int) functions
    ├── recursion.go          ← recursion + a recursive closure (fib)
    ├── pointers.go           ← pointers, & and *
    ├── passbyvalue.go        ← value vs reference types
    ├── standardLibrary.go    ← strings + sort packages
    ├── constant.go           ← const, typed/untyped constants
    ├── pacakge.go            ← package-level vars & funcs
    ├── Interfaces.go         ← (stub — empty, package main only)
    └── <bill sub-projects>/  ← see page 06
        ├── switch statements/
        ├── user_input/
        ├── Parsing Floats/
        ├── saving files/
        └── structsandcustom/
```

> **Note:** Because every file is `package main` with its own `main()`, you **cannot**
> compile the whole `interngoLang/` folder at once — Go would see many `main`
> functions in one package. They're meant to be run individually, which is exactly
> how a course playground works.

## Read next

- [01 — Go fundamentals](01-go-fundamentals.md) — first code, printing, variables, booleans, loops
- [02 — Collections](02-collections.md) — arrays, slices, maps, range
- [03 — Functions](03-functions.md) — functions, multiple returns, variadic, recursion
- [04 — Pointers & memory](04-pointers-and-memory.md) — pointers, value vs reference types
- [05 — Standard library & constants](05-standard-library-and-constants.md)
- [06 — Structs & the bill project](06-structs-and-bill-project.md)
- [07 — My learning notes](07-learning-notes.md)

---

### Screenshot — running a lesson file

![Running a Moody lesson with go run](../assets/screenshots/moody/go-run-example.png)
*Screenshot placeholder — replace with a screenshot of `go run printing.go` output.*
