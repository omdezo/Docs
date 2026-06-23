# exercise-GO — Architecture & Program Flow

This page explains **how the whole program is wired together** before we dive into
the individual exercises. Understanding the pattern once means every tier reads the
same way afterwards.

## The big picture

```
                 ┌─────────────────┐
                 │     main.go     │   package main
                 │  (main menu)    │
                 └────────┬────────┘
            choose 1 / 2 / 3 difficulty
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   easy.Easy()    medium.Medium()   hard.Hard()
   package easy   package medium    package hard
        │               │               │
   sub-menu        sub-menu         sub-menus
   of exercises    of exercises     (arrays/strings/maps/structs)
```

Every tier follows the **same three-part recipe**:

1. **An input function** — prompts the user, reads a line, converts/validates it,
   and returns either a value or an `error`.
2. **A logic function** — takes clean typed values and does the actual work.
3. **A menu loop** — a `for {}` that prints options, calls the input + logic
   functions, and decides whether to loop again or return.

This separation (input ≠ logic) is what makes the **Hard** tier testable — the
logic functions there have no `fmt.Print` calls, so tests can call them directly.

## The shared input helper

Every package defines the same tiny helper. Here it is from `main.go`:

```go
func getInput(prompt string, r *bufio.Reader) (string, error) {
	fmt.Print(prompt)
	input, err := r.ReadString('\n')
	return strings.TrimSpace(input), err
}
```

**Line by line:**

- `fmt.Print(prompt)` — shows the prompt **without** a trailing newline, so the
  cursor sits right after the text (e.g. `Enter a number: ▮`).
- `r.ReadString('\n')` — reads everything the user types up to and including the
  Enter key (the `\n` newline character).
- `strings.TrimSpace(input)` — strips the trailing newline and any stray spaces,
  so `"5\n"` becomes `"5"`.
- It returns the cleaned string **and** the error, following Go's
  `(value, error)` convention.

> **Why a `*bufio.Reader` is passed around instead of created everywhere:**
> A single reader is created once in `main()` (`bufio.NewReader(os.Stdin)`) and
> passed down into every menu. Using one shared reader avoids subtle bugs where
> two different readers buffer `stdin` separately and "eat" each other's input.

## `main.go` — the entry point

```go
func main() {
	reader := bufio.NewReader(os.Stdin)

	for {
		fmt.Println("\n CHOOSE YOUR DIFFICULTY ")
		fmt.Println("1. Easy Exercises")
		fmt.Println("2. Medium Exercises")
		fmt.Println("3. Hard Exercises")
		fmt.Println("4. Shut Down Program")

		difficulty, err := getInput("Select an option (1-4): ", reader)
		if err != nil {
			fmt.Println("Error reading input.")
			continue
		}

		if difficulty == "4" {
			fmt.Println("Shutting down CLI app. Goodbye!")
			break
		}

		switch difficulty {
		case "1":
			easy.Easy(reader)
		case "2":
			runMediumMenu(reader)
		case "3":
			runHardMenu(reader)
		default:
			fmt.Printf("\n'%s' is not a valid tier. Try again.\n", difficulty)
		}
	}
}
```

**How it works:**

1. **Create the reader once** — `bufio.NewReader(os.Stdin)` wraps standard input.
2. **Infinite loop** — `for {}` keeps the menu alive until the user explicitly exits.
3. **Print the menu**, then ask for a choice with `getInput`.
4. **Error guard** — if reading failed, print a message and `continue` (re-loop).
5. **Exit path** — option `"4"` calls `break`, which leaves the `for` loop and ends
   the program.
6. **Dispatch** — a `switch` routes to the right tier:
   - `easy.Easy(reader)` is called directly.
   - Medium and Hard go through small wrapper functions (`runMediumMenu` /
     `runHardMenu`) that print a header and add a "Press Enter to return" pause.
7. **default** — any other text reprints an "invalid tier" message and loops again.

The two wrappers:

```go
func runMediumMenu(reader *bufio.Reader) {
	fmt.Println("\n -  Medium Exercises Menu -")
	medium.Medium(reader)
	getInput("\nPress Enter to return to the main menu...", reader)
}

func runHardMenu(reader *bufio.Reader) {
	fmt.Println("\n--- Hard Exercises Menu ---")
	hard.HardPlaceholder()
	getInput("\nPress Enter to return to the main menu...", reader)
}
```

> Note: `hard.HardPlaceholder()` creates its **own** reader internally
> (`bufio.NewReader(os.Stdin)`) and then calls `hard.Hard(reader)`. The other two
> tiers reuse the reader passed in. This is a small inconsistency in the codebase,
> but it works because only one tier runs at a time.

## Imports in `main.go`

```go
import (
	"bufio"
	"exercise-go/easy"
	"exercise-go/medium"
	"exercise-go/hard"
	"fmt"
	"os"
	"strings"
)
```

- `exercise-go/easy`, `.../medium`, `.../hard` — the three local packages. The
  `exercise-go/` prefix comes from the module name declared in `go.mod`.
- `bufio`, `os` — buffered reading from standard input.
- `fmt` — printing and formatting.
- `strings` — `TrimSpace` in the input helper.

## The `go.mod` file

```go
module exercise-go

go 1.18
```

This single file is what makes the three sub-folders importable as
`exercise-go/easy` etc. The module name (`exercise-go`) is the import prefix; the
Go version pins the language features available.

---

### Screenshot — full menu navigation

![Navigating from main menu into a tier](../assets/screenshots/exercise-go/menu-navigation.png)
*Screenshot placeholder — replace with a screenshot showing the main menu and a tier sub-menu.*
