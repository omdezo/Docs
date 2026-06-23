# exercise-GO — Overview

> A small collection of CLI exercises written in Go, built as a hands-on learning
> playground during the Rihal intern period.

## What it is

`exercise-GO` is a single command-line program that boots into a **main menu** and
lets you pick a difficulty tier. Each tier is its own Go package with its own
sub-menu of small exercises. You choose an exercise, the program asks for input,
runs the exercise, prints the result, and returns you to the menu.

The whole thing is intentionally tiny and educational — the goal was to get
comfortable with the core Go building blocks:

- packages and how a multi-package Go program is wired together
- functions, multiple return values, and Go's error-handling style
- reading and validating input from `stdin`
- slices, arrays, maps, and structs
- basic algorithms (max/min, sorting, searching, reversing, palindrome checks…)

## The three tiers

| Tier | Package | Focus |
|------|---------|-------|
| **Easy** | `easy/` | One-function exercises: odd/even, temperature conversion, grading, calculator… |
| **Medium** | `medium/` | Loops & recursion: ATM, factorial, patterns (pyramid/diamond), guessing game |
| **Hard** | `hard/` | Data structures: arrays/slices, strings/runes, maps, structs — with unit tests |

## Project layout

```
exercise-GO/
├── main.go                 ← entry point + top-level difficulty menu
├── go.mod                  ← module definition (module exercise-go, go 1.18)
├── ReadME                  ← original project readme
├── Golang Exercises.pdf    ← the exercise brief these were built from
├── Dockerfile              ← multi-stage build to containerize the CLI
├── docker-compose.yml      ← runs the container interactively
├── .dockerignore
├── easy/                   ← Easy tier package
│   ├── easy.go             ← menu + input helpers for the easy tier
│   ├── OddEven.go
│   ├── LargestOfthree.go
│   ├── TempCnv.go
│   ├── Discounter.go
│   ├── Gradingsys.go
│   ├── SwapTwonum.go
│   ├── Daysconv.go
│   ├── Elecbill.go
│   └── Calculator.go
├── medium/                 ← Medium tier package
│   ├── medium.go           ← menu + input helpers for the medium tier
│   ├── ATM.go
│   ├── Factorial.go
│   ├── SumOddEven.go
│   ├── Random.go           ← number guessing game
│   ├── pattren.go
│   ├── Pyramidpattren.go
│   └── Daimondpattren.go
└── hard/                   ← Hard tier package
    ├── hard.go             ← menu + sub-menus (arrays/strings/maps/structs)
    ├── arraysandslice.go   ← interactive array/slice exercises
    ├── arrays_calc.go      ← pure (testable) array logic
    ├── arrays_calc_test.go ← unit tests for the array logic
    ├── strings.go          ← interactive string exercises
    ├── strings_calc.go     ← pure (testable) string logic
    ├── strings_calc_test.go← unit tests for the string logic
    ├── maps.go             ← interactive map exercises
    ├── maps_calc.go        ← pure map logic
    ├── structs.go          ← interactive struct exercises
    ├── structs_calc.go     ← pure struct logic
    └── inputs.go           ← shared input wrappers for the hard tier
```

## Read next

- [01 — Architecture & program flow](01-architecture-and-flow.md)
- [02 — Easy exercises](02-easy-exercises.md)
- [03 — Medium exercises](03-medium-exercises.md)
- [04 — Hard exercises](04-hard-exercises.md)
- [05 — Testing](05-testing.md)
- [06 — Docker & running](06-docker-and-running.md)

---

### Screenshot — first launch

![exercise-GO main menu on launch](../assets/screenshots/exercise-go/main-menu.png)
*Screenshot placeholder — replace with a real screenshot of the main difficulty menu.*
