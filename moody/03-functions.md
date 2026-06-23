# Moody — Functions

This page covers functions, passing functions as arguments, returning multiple
values, variadic functions, and recursion.

---

## functions.go — defining & passing functions

```go
func sayGreeting(n string) {
	fmt.Printf("saying hi %v\n", n)
}

func sayBye(n string) {
	fmt.Printf("saying bye %v\n", n)
}

func cycleNames(n []string, f func(string)) {
	for _, v := range n {
		f(v)
	}
}

func cycleArea(r float64) float64 {
	return math.Pi * r * r
}
```

Two ideas here:

### 1. Functions are values you can pass around

`cycleNames` takes a slice of names **and a function** `f func(string)`. It then
calls that function on every name:

```go
cycleNames([]string{"omar", "ahmed", "hassan"}, sayGreeting) // hi to everyone
cycleNames([]string{"omar", "ahmed", "hassan"}, sayBye)      // bye to everyone
```

The same loop runs different behavior depending on which function you hand it. This
is "higher-order functions" — a function that takes another function as a parameter.

### 2. Functions that return a value

`cycleArea` has a **return type** (`float64`) and computes a circle's area
(`π · r²`), using `math.Pi` from the `math` package:

```go
a1 := cycleArea(10.5)
a2 := cycleArea(15)
fmt.Printf("area of circle1 %.2f\n", a1)  // formatted to 2 decimals
```

---

## multiple_return_values.go — returning more than one thing

Go functions can return **several values at once** — used everywhere for the
`(result, error)` pattern.

```go
func getInitials(n string) (string, string) {   // returns TWO strings
	s := strings.ToUpper(n)
	names := strings.Split(s, " ")
	var initials []string
	for _, name := range names {
		initials = append(initials, name[:1])  // first letter of each word
	}
	if len(initials) > 1 {
		return initials[0], initials[1]
	}
	return initials[0], "_"   // only one name? second initial is "_"
}
```

**Walkthrough:**

- `strings.ToUpper(n)` — uppercase the whole name.
- `strings.Split(s, " ")` — break it into words on spaces.
- `name[:1]` — the first character of each word (a slice of the string).
- The function returns the **first two** initials. If there's only one word, it
  returns a `"_"` placeholder for the missing second initial.

Calling it unpacks both returns at once:

```go
fn1, sn1 := getInitials("omar ahmed")  // "O", "A"
fn3, sn3 := getInitials("mohamed")     // "M", "_"
```

> This is where I ran into Go's big surprise: errors are returned as values I'm
> forced to handle, rather than thrown as exceptions. (More in my
> [learning notes](07-learning-notes.md).)

---

## variadic-func.go — functions with any number of arguments

```go
func sum(nums ...int) {     // ...int = "zero or more ints"
	fmt.Print(nums, " ")    // nums is a []int slice inside the function
	total := 0
	for _, num := range nums {
		total += num
	}
	fmt.Println(total)
}
```

The `...int` makes `sum` **variadic** — you can pass any number of ints:

```go
sum(1, 2)        // works
sum(1, 2, 3)     // also works

nums := []int{1, 2, 3, 4}
sum(nums...)     // spread an existing slice with the ... suffix
```

**Two uses of `...`:**

- In the **parameter** (`nums ...int`) — "accept any number of ints", collected into
  a slice.
- At the **call site** (`nums...`) — "spread this slice out" as individual arguments.

---

## recursion.go — functions that call themselves

```go
func fact(n int) int {
	if n == 0 {
		return 1          // base case — stops the recursion
	}
	return n * fact(n-1)  // recursive case
}
```

`fact(7)` = `7 × 6 × 5 × … × 1` = `5040`. Every recursion needs a **base case**
(here `n == 0 → 1`) or it would call itself forever.

### A recursive closure (Fibonacci)

```go
var fib func(n int) int        // declare the variable first...
fib = func(n int) int {        // ...then assign the function to it
	if n < 2 {
		return n
	}
	return fib(n-1) + fib(n-2)
}
fmt.Println(fib(7))            // 13
```

**Why declare `fib` separately first?** Because the function body refers to `fib`
itself. You have to declare the variable on its own line so the name exists *before*
the function literal that uses it. This is an **anonymous function** (a function with
no name) stored in a variable — a "closure".

| Concept | In this file |
|---------|--------------|
| Base case | `if n == 0` / `if n < 2` |
| Recursive case | `n * fact(n-1)` / `fib(n-1)+fib(n-2)` |
| Named function | `fact` |
| Anonymous function in a variable | `fib` |

![recursion.go output](../assets/screenshots/moody/recursion-output.png)
*Screenshot placeholder — `go run recursion.go` output (fact and fib).*
