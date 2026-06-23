# Moody — Collections (Arrays, Slices, Maps, Range)

This page covers Go's built-in collection types: arrays, slices, maps, and the
`range` keyword that walks over all of them.

---

## arrays.go — arrays vs slices

### Arrays (fixed size)

```go
var ages [5]int          // an array of 5 ints, all zero
ages[0] = 1
// ...
ages[4] = 5

var ages2 = [5]int{1, 2, 3, 4, 5}   // declare + fill in one line ("literal")

colors := [3]string{"red", "green", "blue"}
fmt.Println("length of colors array:", len(colors))  // 3
```

**Key idea:** An array has a **fixed size**, and the size is **part of the type**.
`[5]int` and `[3]int` are *different types*. You either fill it slot-by-slot (the
`ages` "separate" way) or with a literal (the `ages2` way).

### Slices (flexible size)

```go
var scores = []int{90, 80, 70}   // []int — no number = slice
scores[2] = 25                   // modify by index
scores = append(scores, 60)      // grow it: now [90, 80, 25, 60]
fmt.Println(scores, len(scores))
```

A slice is the flexible version. Notice `[]int` has **no number** inside the
brackets. `append` adds an element and returns the (possibly new) slice — you must
assign the result back (`scores = append(...)`).

### Slice ranges (slicing)

```go
rangeone   := colors[1:3] // index 1 and 2  (end index 3 is EXCLUDED)
rangetwo   := colors[2:]  // index 2 to the end
rangethree := colors[:3]  // start to index 2
```

**The half-open rule:** `[low:high]` includes `low` but **excludes** `high`. So
`[1:3]` gives you indexes 1 and 2 only. Omitting a side means "from the start" or
"to the end".

---

## maps.go — key/value collections

```go
m := make(map[string]float64)   // create an empty map: string keys → float64 values
m["apple"] = 4.65               // add / set
m["banana"] = 3.22
fmt.Println(m["apple"])         // 4.65 — read by key
```

### The comma-ok idiom (does a key exist?)

```go
if val, exists := m["banana"]; exists {
	fmt.Println(val) // 3.22
}
```

Reading a map returns **two** values: the value, and a boolean saying whether the
key was actually present. This matters because a missing key returns the **zero
value** (here `0.0`) — without the boolean you couldn't tell "the value is 0" from
"the key is missing."

### Deleting & iterating

```go
delete(m, "apple")          // remove a key
fmt.Println(m)              // map[banana:3.22]

for k, v := range m {       // iterate keys + values (order is RANDOM)
	fmt.Println(k, " ", v)
}
```

### A map with int keys

```go
phoneBook := map[int]string{
	91244525: "Omar",
	91244526: "Ali",
	91244527: "Sara",
}
fmt.Println(phoneBook[91244525]) // Omar
phoneBook[91244528] = "browser"  // add a new entry
```

Map keys don't have to be strings — here they're `int`s. This is a **map literal**:
filling it at declaration time.

> ⚠️ **Map order is not guaranteed.** Ranging over a map gives keys in a random
> order each run — never rely on map iteration order.

![maps.go output](../assets/screenshots/moody/maps-output.png)
*Screenshot placeholder — `go run maps.go` output.*

---

## rage-built-in-types.go — range over everything

`range` works the same way across all the built-in collection types. This file
demonstrates each:

### Over a slice (sum)

```go
nums := []int{2, 3, 4}
sum := 0
for _, num := range nums {   // ignore index, take value
	sum += num
}
fmt.Println("sum:", sum)     // 9
```

### Over a slice (find an index)

```go
for i, num := range nums {
	if num == 3 {
		fmt.Println("index:", i)  // 1
	}
}
```

### Over a map

```go
kvs := map[string]string{"a": "apple", "b": "banana"}
for k, v := range kvs {
	fmt.Printf("%s -> %s\n", k, v)
}
for k := range kvs {        // key only
	fmt.Println("key:", k)
}
```

### Over a string (runes)

```go
for i, c := range "go" {
	fmt.Println(i, c)       // 0 103   then   1 111
}
```

**Important detail:** ranging a string gives `(byte-index, rune)`. The `c` values
printed are the **Unicode code points as numbers** (`g` = 103, `o` = 111). To print
them as characters you'd use `%c`.

**The pattern to remember:**

| Collection | `range` gives you |
|------------|-------------------|
| slice / array | index, value |
| map | key, value |
| string | byte index, rune (code point) |

And `_` lets you discard whichever one you don't need.
