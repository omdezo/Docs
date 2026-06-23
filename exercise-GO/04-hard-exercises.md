# exercise-GO — Hard Exercises

The Hard tier (`hard/`) is the largest and best-structured part of the project. It
covers the four core Go data tools — **arrays/slices, strings/runes, maps, and
structs** — and it introduces a deliberate split that makes the code **testable**.

## The "interactive vs. pure" split

Each topic exists in **two files**:

| File | Role | Has `fmt.Print`? | Testable? |
|------|------|------------------|-----------|
| `arraysandslice.go`, `strings.go`, `maps.go`, `structs.go` | **Interactive** — prompt the user, read input, print results | Yes | No |
| `arrays_calc.go`, `strings_calc.go`, `maps_calc.go`, `structs_calc.go` | **Pure logic** — take values, return values, no I/O | No | Yes |

The pure `Calc...` functions take clean inputs and return clean outputs, so the unit
tests (`*_calc_test.go`) can call them directly without faking a keyboard. This is
the single most important idea in the whole project — see [05 — Testing](05-testing.md).

There's also `inputs.go`, which holds shared input wrappers (reading N integers,
reading a search target, etc.) used by the interactive functions.

## The Hard menu structure

`hard.go` is just menus — a top menu and four sub-menus:

```go
func Hard(reader *bufio.Reader) {
	for {
		fmt.Println("\n--- Hard Exercises Menu ---")
		fmt.Println("1. Arrays & Slices")
		fmt.Println("2. Strings")
		fmt.Println("3. Maps")
		fmt.Println("4. Structs")
		fmt.Println("5. Exit Hard Menu")
		choice, _ := getInput("Choose a category: ", reader)
		switch choice {
		case "1": arraysMenu(reader)
		case "2": stringsMenu(reader)
		case "3": mapsMenu(reader)
		case "4": structsMenu(reader)
		case "5": return
		}
	}
}
```

Each sub-menu (e.g. `arraysMenu`) is its own `for {}` loop that calls the matching
interactive function and then pauses with `"Press Enter to continue..."`.

> `HardPlaceholder()` is the public entry the main menu calls; it just creates a
> reader and calls `Hard(reader)`.

---

## A reusable input reader — `readNInts`

Most array exercises need "read N numbers". That's centralized:

```go
func readNInts(prompt string, r *bufio.Reader) ([]int, error) {
	nStr, _ := getInput("Enter how many numbers (N): ", r)
	n, err := strconv.Atoi(nStr)
	if err != nil || n < 0 {
		return nil, fmt.Errorf("invalid number")
	}
	nums := make([]int, 0, n)
	for i := 0; i < n; i++ {
		s, _ := getInput(fmt.Sprintf("Enter number %d: ", i+1), r)
		v, err := strconv.Atoi(s)
		if err != nil {
			return nil, fmt.Errorf("invalid integer")
		}
		nums = append(nums, v)
	}
	return nums, nil
}
```

- `make([]int, 0, n)` — creates a slice with **length 0 but capacity `n`**. Reserving
  capacity up front means `append` doesn't have to keep reallocating the backing
  array. (The identical `CalcReadNInts` in `arrays_calc.go` is the exported twin.)
- Loops `n` times, parsing each line; any bad integer aborts the whole read.

---

## 1. Arrays & Slices — `arraysandslice.go`

### Initialization & Output

```go
arr := [5]int{1, 2, 3, 4, 5}   // array: fixed size, size is part of the type
sl := []int{10, 20, 30, 40, 50} // slice: flexible, grows with append
for i := 0; i < len(arr); i++ { fmt.Printf("arr[%d] = %d\n", i, arr[i]) }
for i := range sl              { fmt.Printf("sl[%d] = %d\n", i, sl[i]) }
```

Shows the difference between an **array** (`[5]int` — the `5` is part of the type)
and a **slice** (`[]int` — no fixed size). Note the two loop styles: classic
index loop vs. `for i := range`.

### Max & Min

```go
max, min := nums[0], nums[0]
for _, v := range nums[1:] {
	if v > max { max = v }
	if v < min { min = v }
}
```

Seed both `max` and `min` with the first element, then scan the **rest** (`nums[1:]`)
updating whichever bound the current value beats.

### Count Even & Odd

```go
even, odd := 0, 0
for _, v := range nums {
	if v%2 == 0 { even++ } else { odd++ }
}
```

### Reverse a Slice (in place)

```go
for i, j := 0, len(nums)-1; i < j; i, j = i+1, j-1 {
	nums[i], nums[j] = nums[j], nums[i]
}
```

**Two-pointer swap:** `i` starts at the front, `j` at the back. They walk toward
each other, swapping as they go, and stop when they meet (`i < j`). The line
`nums[i], nums[j] = nums[j], nums[i]` is Go's **tuple assignment** — it swaps both
values in a single statement with no temp variable.

### Search for a Number

```go
found := false
for i, v := range nums {
	if v == target {
		fmt.Printf("Found %d at index %d\n", target, i)
		found = true
	}
}
if !found { fmt.Println("Number not found in slice") }
```

Linear scan; reports **every** index where the target appears (not just the first).

### Sorting a Slice (bubble/selection style)

```go
for i := 0; i < len(nums); i++ {
	for j := i + 1; j < len(nums); j++ {
		if nums[i] > nums[j] {
			nums[i], nums[j] = nums[j], nums[i]
		}
	}
}
fmt.Println("Ascending:", nums)
// then reverse it for descending order
for i := 0; i < len(nums)/2; i++ {
	j := len(nums) - 1 - i
	nums[i], nums[j] = nums[j], nums[i]
}
fmt.Println("Descending:", nums)
```

A hand-written sort (no `sort` package import). After sorting ascending, it reverses
the slice to print descending too. The comment in the code notes this is a
"simple sort" written deliberately by hand.

### Remove Duplicates

```go
seen := make(map[int]bool)
unique := make([]int, 0, len(nums))
for _, v := range nums {
	if !seen[v] {
		seen[v] = true
		unique = append(unique, v)
	}
}
```

Uses a `map[int]bool` as a **set**. The first time a value is seen it's added to
`unique` and marked `seen`; repeats are skipped. (Reading a missing map key returns
the zero value `false`, which is why `!seen[v]` works without a prior check.)

### Second Largest

```go
first, second := nums[0], nums[0]
if first < nums[1] { first, second = nums[1], nums[0] } else { first, second = nums[0], nums[1] }
for _, v := range nums[2:] {
	if v > first {
		second = first
		first = v
	} else if v > second && v < first {
		second = v
	}
}
```

Tracks the **top two** values in a single pass. If a new value beats `first`, the
old `first` slides down into `second`. If it only beats `second` (but is still less
than `first`), it becomes the new `second`. A final guard handles "all values equal".

![Arrays sub-menu run](../assets/screenshots/exercise-go/hard-arrays.png)
*Screenshot placeholder — the Arrays & Slices sub-menu running.*

---

## 2. Strings — `strings.go` (interactive) + `strings_calc.go` (pure)

These work on **runes**, not bytes, which is the correct way to handle text in Go.

### Count Vowels

```go
func CalcCountVowels(s string) int {
	count := 0
	for _, ch := range s {
		switch unicode.ToLower(ch) {
		case 'a', 'e', 'i', 'o', 'u':
			count++
		}
	}
	return count
}
```

`for _, ch := range s` iterates **runes** (Unicode code points), not bytes.
`unicode.ToLower` makes the check case-insensitive, and a multi-value `switch` case
matches any vowel.

### Reverse a String

```go
func CalcReverseString(s string) string {
	runes := []rune(s)
	for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
		runes[i], runes[j] = runes[j], runes[i]
	}
	return string(runes)
}
```

**Why `[]rune(s)` and not the raw string?** Strings in Go are immutable byte
sequences, and indexing a string gives bytes — which breaks multi-byte characters.
Converting to `[]rune` first means the two-pointer swap works correctly even on
non-ASCII text. Then `string(runes)` converts back.

### Palindrome Checker

```go
func CalcIsPalindrome(s string) bool {
	filtered := make([]rune, 0, len(s))
	for _, ch := range s {
		if unicode.IsLetter(ch) || unicode.IsDigit(ch) {
			filtered = append(filtered, unicode.ToLower(ch))
		}
	}
	for i, j := 0, len(filtered)-1; i < j; i, j = i+1, j-1 {
		if filtered[i] != filtered[j] { return false }
	}
	return true
}
```

Two stages: first **normalize** (keep only letters/digits, lowercase everything),
then **compare from both ends inward**. The normalization is what lets
`"A man, a plan, a canal: Panama"` count as a palindrome.

### Character Frequency

```go
func CalcCharFreq(s string) map[rune]int {
	freq := make(map[rune]int)
	for _, ch := range s {
		freq[ch]++
	}
	return freq
}
```

`freq[ch]++` increments the count for that rune. A missing key starts at the zero
value `0`, so the first `++` makes it `1` — no initialization needed.

![Strings sub-menu run](../assets/screenshots/exercise-go/hard-strings.png)
*Screenshot placeholder — the Strings sub-menu running (e.g. a palindrome check).*

---

## 3. Maps — `maps.go` (interactive) + `maps_calc.go` (pure)

Four mini-systems, all built on Go maps.

### Student Grades Lookup
Builds a `map[string]string` (name → grade) by reading N students, then looks one up.

### Word Frequency Counter

```go
s = strings.ToLower(s)
fields := strings.FieldsFunc(s, func(r rune) bool {
	return !unicode.IsLetter(r) && !unicode.IsNumber(r)
})
freq := make(map[string]int)
for _, w := range fields { freq[w]++ }
```

`strings.FieldsFunc` splits the sentence using a **custom splitter** — it breaks on
anything that isn't a letter or number, so punctuation is stripped automatically.
Then each word is counted in a `map[string]int`.

### Phone Book & Inventory
Both are full CRUD loops over a map. The phone book uses `map[string]string`
(name → number); the inventory uses `map[string]int` (product → quantity). They show:

- **Add / update** — `phonebook[name] = num` (same syntax does both).
- **Search** — the **comma-ok** idiom: `if num, ok := phonebook[name]; ok { ... }`.
  `ok` is `true` only if the key exists, which distinguishes "missing" from "empty".
- **Delete** — `delete(phonebook, name)`.
- **Display** — `for k, v := range phonebook`.

The pure twins in `maps_calc.go` extract the reusable bits:

```go
func CalcSearchInventory(inv map[string]int, product string) (int, bool) {
	q, ok := inv[product]
	return q, ok
}
```

> Maps are **reference types** in Go — passing a map into a function and mutating it
> (like `CalcAddOrUpdateInventory`) changes the caller's map too, no pointer needed.

![Maps sub-menu run](../assets/screenshots/exercise-go/hard-maps.png)
*Screenshot placeholder — the Maps sub-menu running (e.g. the phone book).*

---

## 4. Structs — `structs.go` (interactive) + `structs_calc.go` (pure)

Defines three struct types and exercises them.

```go
type Student struct {
	ID   string
	Name string
	Age  int
}

type GradeStudent struct {
	Name  string
	Grade float64
}

type Employee struct {
	Name          string
	MonthlySalary float64
}
```

### Student Information & Multiple Students
Reads fields into a `Student{...}` literal and prints with `%+v` (the `+` shows the
**field names**, e.g. `{ID:1 Name:Omar Age:20}`). "Multiple students" stores them in
a `[]Student` slice via `append`.

### Search Student by ID

```go
func CalcFindStudentByID(students []Student, id string) int {
	for i, s := range students {
		if s.ID == id { return i }
	}
	return -1
}
```

Returns the index, or `-1` as a "not found" sentinel.

### Highest Grade

```go
func CalcHighestGrade(grades []GradeStudent) int {
	if len(grades) == 0 { return -1 }
	bestIdx := 0
	for i := 1; i < len(grades); i++ {
		if grades[i].Grade > grades[bestIdx].Grade { bestIdx = i }
	}
	return bestIdx
}
```

Keeps the index of the best-so-far and updates it whenever a higher grade appears.

### Employee Salary

```go
func CalcYearlySalary(monthly float64) float64 {
	return monthly * 12
}
```

The interactive version reads an `Employee`, then prints
`emp.MonthlySalary * 12` as the yearly figure.

![Structs sub-menu run](../assets/screenshots/exercise-go/hard-structs.png)
*Screenshot placeholder — the Structs sub-menu running (e.g. student info).*

---

### Screenshot — Hard menu

![Hard tier menu](../assets/screenshots/exercise-go/hard-menu.png)
*Screenshot placeholder — replace with the Hard exercises menu.*
