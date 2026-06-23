# Moody — Go Fundamentals

This page covers the first lessons: the very first program, printing & formatting,
variables & types, booleans/conditionals, and loops.

> Run any file with `go run <file>.go`.

---

## FirstCode.go — the first program

```go
package main
import "fmt"

func main() {
	fmt.Println("go" + "lang")
	fmt.Println("1+1 =", 1+1)
	fmt.Println("7.0/3.0 =", 7.0/3.0)

	fmt.Println(true && false)
	fmt.Println(true || false)
	fmt.Println(!true)
}
```

The classic first steps:

- `"go" + "lang"` — string **concatenation** with `+` → `golang`.
- `1+1` inside `Println` — arithmetic; mixing a string label and a number is fine
  because `Println` accepts any types and space-separates them.
- `7.0/3.0` — **float** division (the `.0` makes them floats), so you get
  `2.333…` rather than integer `2`.
- `&&` (AND), `||` (OR), `!` (NOT) — the three boolean operators.

> Every Go program starts in `package main` and runs `func main()`. `fmt` is the
> formatting/printing package from the standard library.

---

## printing.go — Printf and format verbs

This file is a reference sheet for Go's `Printf` **format verbs** (the `%x`
placeholders). Setup:

```go
age := 35
name := "omar"
percentage := 94.5
```

### The three print functions

```go
fmt.Println("hello, ")      // adds spaces between args + a newline
fmt.Print("world! \n")      // no automatic newline — you add \n yourself
fmt.Printf("name: %v\n", name) // formatted, uses % verbs
```

### The format verbs used

| Verb | Meaning | Example output |
|------|---------|----------------|
| `%v` | **Default** format — Go decides | `omar` / `35` / `94.5` |
| `%T` | The **type** of the value | `string` / `int` / `float64` |
| `%s` | String, no quotes | `omar` |
| `%q` | **Quoted** string (or rune for ints) | `"omar"` |
| `%d` | Integer (decimal) | `35` |
| `%b` | Integer in **binary** | `100011` |
| `%x` | Integer in **hex** (lowercase) | `23` |
| `%o` | Integer in **octal** | `43` |
| `%f` | Float (decimal) | `94.500000` |
| `%.2f` | Float, **2 decimal places** | `94.50` |
| `%e` | Float in **scientific notation** | `9.45e+01` |
| `%t` | Boolean | `true` |
| `%p` | **Pointer** / memory address | `0xc0000…` |

### Width & alignment

```go
fmt.Printf("age padded: %05d\n", age)         // 00035  (pad with zeros to width 5)
fmt.Printf("name left aligned: %-10s|\n", name)  // omar      | (left, width 10)
fmt.Printf("name right aligned: %10s|\n", name)  //       omar| (right, width 10)
```

- `%05d` — pad the number with leading zeros to 5 digits.
- `%-10s` — left-align in a 10-wide field (the `-` means left).
- `%10s` — right-align in a 10-wide field.

> Memory aid from the notes: `%p` needs the **address** of a variable, so you pass
> `&name`, not `name`.

![printing.go output](../assets/screenshots/moody/go-run-example.png)
*`go run printing.go` output showing the format verbs.*

---

## variables.go — declaring variables & number types

### Three ways to declare

```go
var nameone string = "omar"  // explicit type + value
var nametwo = "ahmed"        // type inferred from value
var namethree string         // declared, gets the zero value ("")
nameFour := "TRAINING"       // short declaration (only inside functions)
```

- `var x type = value` — fully explicit.
- `var x = value` — Go infers the type.
- `var x type` — no value yet, so it holds the **zero value** (empty string here).
- `x := value` — the short form; declares **and** assigns, type inferred. Only legal
  inside functions.

### Integer sizes & signedness

```go
var ageone uint = 20      // unsigned (no negatives)
var numone int8 = 25      // 8-bit signed: range -128..127
var numtwo int8 = -128    // the minimum an int8 can hold
var numthree uint8 = 25   // 8-bit unsigned: range 0..255
```

Go lets you pick how many **bits** a number uses. `int8` holds −128…127; `uint`
(unsigned) can't be negative. Picking a size matters for memory and for valid ranges.

### Floats

```go
var scoreone float32 = 25.5
var scoretwo float64 = 2523235667378732.535
Scorethree := 1.5   // inferred as float64
```

`float64` has more precision than `float32`; `:=` defaults floats to `float64`.

---

## Booleans.go — comparisons & control flow

```go
age := 25
fmt.Println(age <= 30)  // true
fmt.Println(age >= 30)  // false
fmt.Println(age == 25)  // true   (== is equality)
fmt.Println(age != 30)  // true   (!= is "not equal")

if age < 30 {
	fmt.Println("you are young")
} else {
	fmt.Println("you are old")
}
```

The comparison operators return booleans. `==` tests equality (note: two equals
signs — one would be assignment).

### continue and break inside a range loop

```go
names := []string{"omar", "ahmed", "hassan", "mohamed", "sara"}
for index, value := range names {
	if index == 1 {
		fmt.Println("continue at pos", index)
		continue   // skip the rest of THIS iteration, go to the next
	}
	if index > 2 {
		fmt.Println("break at pos", index)
		break      // stop the loop entirely
	}
	fmt.Printf("the value at pos %v is %v\n", index, value)
}
```

- `continue` — jumps straight to the next iteration, skipping whatever's below it.
- `break` — exits the loop completely.

---

## loops.go & for.go — every flavor of `for`

Go has **only one loop keyword** — `for` — but it wears several hats.

### 1. While-style (condition only)

```go
x := 0
for x < 5 {           // acts like a while loop
	fmt.Println("value of x:", x)
	x++
}
```

`for.go` is a minimal standalone version of exactly this pattern.

### 2. Classic three-part for

```go
for i := 0; i < 5; i++ {   // init; condition; post
	fmt.Println("value of i:", i)
}
```

### 3. Index loop over a slice

```go
for i := 0; i < len(names); i++ {
	fmt.Println(names[i])
}
```

### 4. for-range (index + value)

```go
for index, value := range names {
	fmt.Printf("index: %d, name: %s\n", index, value)
}
```

### 5. Ignoring the index with `_`

```go
for _, value := range names {
	fmt.Printf("the value: %v\n", value)
	value = "changed"   // only changes the loop COPY, not the slice
}
fmt.Println("names after the loop:", names) // unchanged!
```

**Key lesson from this file:** `value` in a range loop is a **copy** of the element.
Assigning to it does **not** change the original slice — printing `names` afterward
proves the slice is untouched. The `_` (blank identifier) is how you say "I don't
need this value" when you only want one of the two.

![loops.go output](../assets/screenshots/moody/loops-output.png)
*Screenshot placeholder — `go run loops.go` output.*
