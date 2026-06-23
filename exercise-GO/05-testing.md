# exercise-GO — Testing

The Hard tier ships with **unit tests**. This page explains how they work and why
the project was structured to make them possible.

## Why the "Calc" functions exist

A function that reads from the keyboard and prints to the screen is hard to test —
a test can't easily type input or read the screen. So the Hard tier splits every
exercise into:

- an **interactive** function (`reverseSlice`, `countVowels`…) that does I/O, and
- a **pure** `Calc...` function (`CalcReverse`, `CalcCountVowels`…) that just takes
  values and returns values.

The tests only touch the pure functions. This is the standard "separate logic from
I/O" testing pattern, and it's the reason the Hard tier is structured the way it is.

## The test files

Go's testing convention: any file ending in `_test.go` is a test file, and any
function named `TestXxx(t *testing.T)` is a test. There are two test files:

### `arrays_calc_test.go`

```go
package hard

import "testing"

func TestCalcMaxMin(t *testing.T) {
	nums := []int{3, 1, 4, 2}
	max, min := CalcMaxMin(nums)
	if max != 4 || min != 1 {
		t.Fatalf("expected max=4,min=1 got max=%d,min=%d", max, min)
	}
}

func TestCalcRemoveDuplicates(t *testing.T) {
	nums := []int{1, 2, 1, 3, 2}
	unique := CalcRemoveDuplicates(nums)
	m := map[int]bool{}
	for _, v := range unique {
		m[v] = true
	}
	for _, v := range []int{1, 2, 3} {
		if !m[v] {
			t.Fatalf("expected %d in unique result", v)
		}
	}
}
```

**`TestCalcMaxMin`** — feeds a known slice and asserts the max/min are what we
expect. `t.Fatalf` reports a failure **and** stops that test immediately.

**`TestCalcRemoveDuplicates`** — calls the dedup function, dumps the result into a
set, and checks every expected value (1, 2, 3) survived. It checks **membership**
rather than exact order, because dedup doesn't promise an order.

### `strings_calc_test.go`

```go
func TestCalcCountVowels(t *testing.T) {
	got := CalcCountVowels("Hello World")
	if got != 3 { // e, o, o
		t.Fatalf("expected 3 vowels, got %d", got)
	}
}

func TestCalcIsPalindrome(t *testing.T) {
	if !CalcIsPalindrome("A man, a plan, a canal: Panama") {
		t.Fatalf("expected palindrome")
	}
	if CalcIsPalindrome("Not Palindrome") {
		t.Fatalf("expected not palindrome")
	}
}
```

**`TestCalcCountVowels`** — `"Hello World"` has vowels e, o, o → 3.

**`TestCalcIsPalindrome`** — checks both a positive case (the classic Panama
sentence, which relies on the normalization step) and a negative case.

## How to run the tests

From the project root:

```bash
# run all tests in the hard package, verbose
go test ./hard/ -v

# run every test in the whole module
go test ./...
```

Expected output looks roughly like:

```
=== RUN   TestCalcMaxMin
--- PASS: TestCalcMaxMin (0.00s)
=== RUN   TestCalcRemoveDuplicates
--- PASS: TestCalcRemoveDuplicates (0.00s)
=== RUN   TestCalcCountVowels
--- PASS: TestCalcCountVowels (0.00s)
=== RUN   TestCalcIsPalindrome
--- PASS: TestCalcIsPalindrome (0.00s)
PASS
ok      exercise-go/hard    0.003s
```

## Ideas for more tests (future work)

The other pure functions aren't covered yet but are easy targets:

- `CalcReverse` — reverse of `[1,2,3]` should be `[3,2,1]`.
- `CalcSortAsc` — sorts into ascending order.
- `CalcCountEvenOdd` — returns the right even/odd counts.
- `CalcSecondLargest` — returns the second largest, and errors on `< 2` elements.
- `CalcSearchIndices` — returns all indices of a target.
- `CalcReverseString` / `CalcCharFreq` — string twins.
- `CalcFindStudentByID` / `CalcHighestGrade` / `CalcYearlySalary` — struct twins.
