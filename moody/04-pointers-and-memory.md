# Moody — Pointers & Memory

This page covers two closely-related lessons: **pointers** (`pointers.go`) and the
difference between **value types and reference types** (`passbyvalue.go`). Together
they answer one practical question: *"When I pass something into a function and
change it, does the original change too?"*

---

## pointers.go — addresses, `&`, and `*`

```go
func updateName(x *string) {   // x is a POINTER to a string
	*x = "wedge"               // *x means "the value AT that address"
}

func main() {
	name := "Omar"

	fmt.Println("memory address of name variable:", &name) // &name = the address

	m := &name                 // m holds the address of name
	fmt.Println("memory address of m variable:", *m)        // *m = follow it back to "Omar"
	fmt.Println(name)          // Omar
	updateName(m)              // pass the address in
	fmt.Println(name)          // wedge  ← the original changed!
}
```

**The two operators:**

- `&` (address-of) — gives you the **memory address** of a variable. `&name` is
  "where `name` lives in memory."
- `*` (dereference) — when used on a pointer, gives you **the value stored at that
  address**. `*m` follows the pointer back to the actual string.
- `*string` in a parameter type means "a pointer to a string."

**Why this matters:** `updateName` receives the **address** of `name`, not a copy of
its text. So `*x = "wedge"` writes through the pointer to the original variable —
and after the call, `name` really is `"wedge"`. Without the pointer, the function
would only change a local copy and `name` would stay `"Omar"`.

> The commented-out `//updateName(name)` line in the file is a hint: passing `name`
> directly (a plain string) wouldn't compile here, because the function wants a
> `*string`. You must pass `&name` or the pointer `m`.

---

## passbyvalue.go — value types vs reference types

This file makes the rule concrete by showing **both** behaviors side by side.

```go
func updateName(x string) string {       // takes a COPY of the string
	x = "dude"
	fmt.Println("Before function call:", x)
	return x
}

func updateMenu(m map[string]float64) {  // takes a map (reference type)
	m["burger"] = 6.99                   // mutates the caller's map directly
}

func main() {
	// (A) value type — a string
	name := "Omar"
	name = updateName(name)              // must reassign to see the change
	fmt.Println("After function call:", name) // dude

	// (B) reference type — a map
	menu := map[string]float64{
		"burger": 5.99,
		"pizza":  8.99,
	}
	updateMenu(menu)                     // no reassign needed
	fmt.Println("After function call:", menu) // burger is now 6.99
}
```

### The two groups

The file's own comments name them:

**(A) Value types** — `int`, `float`, `bool`, `string`, `struct`, `array`.
When you pass these into a function, the function gets a **copy**. Changing the copy
does **not** affect the original — that's why `updateName` has to **return** the new
value and the caller has to reassign it (`name = updateName(name)`).

**(B) Reference types** — `slice`, `map`, `channel`, `pointer`, `function`.
These point at underlying data. Passing one in lets the function change the shared
data directly — `updateMenu` mutates `menu` with no return value and no reassignment.

| Type group | Examples | Passing into a function gives you… | Changes affect original? |
|------------|----------|-------------------------------------|--------------------------|
| **Value** | int, float, bool, string, struct, array | a copy | No (must return + reassign) |
| **Reference** | slice, map, channel, pointer, function | a reference to shared data | Yes |

**The connection to pointers:** if you *want* a value type (like a string or struct)
to be modified in place, you pass a **pointer** to it — which is exactly what
`pointers.go` showed, and exactly what the bill project's methods do with
`(b *Bill)` receivers (see [page 06](06-structs-and-bill-project.md)).

![passbyvalue.go output](../assets/screenshots/moody/passbyvalue-output.png)
*Screenshot placeholder — `go run passbyvalue.go` output (string vs map behavior).*
