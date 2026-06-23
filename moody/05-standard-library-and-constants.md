# Moody — Standard Library & Constants

This page covers the standard-library tour (`standardLibrary.go`), constants
(`constant.go`), and package-level declarations (`pacakge.go`). It also notes the
empty `Interfaces.go` stub.

---

## standardLibrary.go — `strings` and `sort`

Go ships with a large standard library. This lesson touches two packages.

### The `strings` package

```go
greeting := "hello there dude! "

fmt.Println(strings.Contains(greeting, "hello"))       // true
fmt.Println(strings.ReplaceAll(greeting, "hello", "hi")) // "hi there dude! "
fmt.Println(strings.ToUpper(greeting))                  // "HELLO THERE DUDE! "
fmt.Println(strings.Index(greeting, "ll"))              // 2  (position of "ll")
fmt.Println(strings.Split(greeting, " "))               // ["hello" "there" "dude!" ""]

fmt.Println("original string value =", greeting)        // UNCHANGED
```

| Function | What it does |
|----------|--------------|
| `Contains(s, sub)` | true if `sub` appears in `s` |
| `ReplaceAll(s, old, new)` | every `old` → `new` |
| `ToUpper(s)` | uppercase copy |
| `Index(s, sub)` | index of the first match (or −1) |
| `Split(s, sep)` | break into a slice on `sep` |

**The key lesson (this one stood out to me):** none of these change
the original `greeting`. **Strings in Go are immutable** — every function returns a
**new** value and leaves the input alone. Printing `greeting` at the end proves it's
unchanged.

### The `sort` package

```go
ages := []int{25, 70, 35, 40, 45}
sort.Ints(ages)                        // sorts the slice in place → [25 35 40 45 70]
index := sort.SearchInts(ages, 70)     // binary search → index 4

names := []string{"omar", "ahmed", "hassan", "mohamed"}
sort.Strings(names)                    // [ahmed hassan mohamed omar]
fmt.Println(sort.SearchStrings(names, "hassan")) // 1
```

- `sort.Ints` / `sort.Strings` — sort a slice **in place** (they DO modify it,
  unlike the strings functions).
- `sort.SearchInts` / `sort.SearchStrings` — **binary search** for a value's index.

> ⚠️ **A gotcha I hit:** the `Search...` functions only work on an
> **already-sorted** slice. On an unsorted slice they don't error — they silently
> return a **wrong** index. Always sort first.

![standardLibrary.go output](../assets/screenshots/moody/stdlib-output.png)
*Screenshot placeholder — `go run standardLibrary.go` output.*

---

## constant.go — constants

```go
const s string = "constant"

func main() {
	fmt.Println(s)

	const n = 500000000          // untyped constant
	const d = 3e20 / n           // computed at compile time
	fmt.Println(d)
	fmt.Println(int64(d))        // convert to int64 to print as integer
	fmt.Println(math.Sin(n))     // n adapts to float64 here
}
```

**What's going on:**

- `const` declares a value that **can't change** after it's set. `s` is a typed
  constant (`string`).
- `n` is an **untyped** constant. Untyped constants are flexible — Go fits them to
  whatever type the context needs.
- `d = 3e20 / n` — a large compile-time calculation (`3e20` is scientific notation
  for 3×10²⁰).
- `int64(d)` — an explicit **type conversion** so the float-ish constant prints as a
  64-bit integer.
- `math.Sin(n)` — here the untyped `n` is automatically treated as a `float64`,
  because that's what `math.Sin` requires. The same constant adapted to two
  different types depending on use — that's the point of untyped constants.

---

## pacakge.go — package-level declarations

```go
package main

import "fmt"

var points = []int{10, 20, 30}   // declared OUTSIDE any function

func sayHello(n string) {
	fmt.Printf("saying hi %s\n", n)
}

func main() {
	sayHello("Omar")
	fmt.Println(points)
}
```

This shows that variables (`points`) and functions (`sayHello`) can be declared at
the **package level** — outside `main()`. Package-level declarations are visible to
every function in the package and live for the whole program's run (the same idea the
exercise-GO ATM used for its `balance`).

> The filename is spelled `pacakge.go` in the repo (a typo for "package"); the
> content is fine. Documented as-is.

---

## Interfaces.go — empty stub

```go
package main
```

`Interfaces.go` currently contains only the package declaration — I left it as a
**placeholder** for a future lesson on interfaces that I haven't written yet. I already
brushed up against the idea in the bill project's method work (page 06), so this is the
file where I'll come back and do interfaces properly.
