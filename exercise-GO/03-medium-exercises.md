# exercise-GO — Medium Exercises

The Medium tier lives in `medium/`. As with Easy, `medium.go` holds the **menu** and
**input helpers**, and each exercise has its own file. The step up here is **loops**
(nested loops for the patterns), **recursion** (factorial), and a **stateful**
program (the ATM keeps a running balance).

## The Medium menu

```go
func Medium(reader *bufio.Reader) {
	for {
		fmt.Println("\n--- Medium Exercises Menu ---")
		fmt.Println("1. Basic ATM System")
		fmt.Println("2. Factorial of a Number")
		fmt.Println("3. Sum of Even and Odd Numbers")
		fmt.Println("4. Guess Game with helper")
		fmt.Println("5. Print Pattern")
		fmt.Println("6. Print a Pyramid Pattern")
		fmt.Println("7. Print a Diamond Pattern")
		fmt.Println("8. Exit Program")

		choice, err := getInput("Choose a program: ", reader)
		// ... dispatch via switch, same input → logic pattern as Easy ...
	}
}
```

Same recipe as the Easy tier: read input, guard the error, call the logic, then ask
whether to loop again.

---

## 1. Basic ATM — `ATM.go`

This is the first exercise that holds **state between actions** using a
package-level variable:

```go
var balance float64 = 1000.0

func ATM(num1, num2 float64, choice string) {
	switch choice {
	case "1", "Deposit":
		balance = balance + num1
		fmt.Printf("Deposit successful! Your current balance is $%.2f\n", balance)
	case "2", "Withdraw":
		if balance < num2 {
			fmt.Println("Sorry, insufficient balance!")
			return
		} else {
			balance = balance - num2
			fmt.Printf("Great! You withdrew $%.2f, now your balance is $%.2f\n", num2, balance)
		}
	case "3", "Check balance":
		fmt.Printf("Your current balance is $%.2f\n", balance)
	default:
		fmt.Printf("\n'%s' is not a valid option. Please try again.\n", choice)
	}
}
```

**Explanation:**

- `var balance float64 = 1000.0` is declared **outside** any function, so it lives
  for the whole program run — deposits and withdrawals accumulate.
- A `switch` with **multiple values per case** (`case "1", "Deposit":`) lets the
  same branch match either the menu number or a word.
- **Withdraw guards against overdraft** — if the balance is smaller than the
  requested amount, it refuses and returns early.

The input side (`InputAtm`) is more involved than other helpers: it prints its own
mini-menu, then only prompts for an amount when the action is deposit or withdraw:

```go
if choice == "1" {
	amtStr, _ := getInput("Enter deposit amount: $", reader)
	num1, err = strconv.ParseFloat(amtStr, 64)
	// ...
} else if choice == "2" {
	amtStr, _ := getInput("Enter withdrawal amount: $", reader)
	num2, err = strconv.ParseFloat(amtStr, 64)
	// ...
} else if choice != "3" {
	return 0, 0, "", fmt.Errorf("invalid action choice")
}
```

So `num1` carries the deposit amount, `num2` the withdrawal amount, and the bare
`"3"` (check balance) needs no amount at all.

![ATM run](../assets/screenshots/exercise-go/medium-atm.png)
*Screenshot placeholder — the ATM running (deposit/withdraw).*

---

## 2. Factorial — `Factorial.go`

```go
func fact(n int) int {
	if n == 0 {
		return 1
	}
	return n * fact(n-1)
}
```

**Explanation:** This is **recursion** — a function that calls itself.

- **Base case:** `fact(0) = 1`. This stops the recursion.
- **Recursive case:** `fact(n) = n × fact(n-1)`.

So `fact(4)` unrolls to `4 × 3 × 2 × 1 × 1 = 24`. The menu prints the result with
`fmt.Printf("The Factorial of %d is: %d\n", num, result)`.

---

## 3. Sum of Even & Odd — `SumOddEven.go`

```go
func SumOddEven(n int) {
	if n < 1 {
		fmt.Println("Please enter a positive integer greater than 0")
		return
	}
	evenSum := 0
	oddSum := 0
	for i := 1; i <= n; i++ {
		if i%2 == 0 {
			evenSum += i
		} else {
			oddSum += i
		}
	}
	fmt.Printf("Sum of even numbers from 1 to %d is: %d\n", n, evenSum)
	fmt.Printf("Sum of odd numbers from 1 to %d is: %d\n", n, oddSum)
}
```

**Explanation:** Walk every number from 1 to `n` with a classic
`for i := 1; i <= n; i++` loop. For each `i`, the modulo test (`i%2 == 0`) decides
whether it adds into the even bucket or the odd bucket. `evenSum += i` is shorthand
for `evenSum = evenSum + i`.

---

## 4. Guessing Game — `Random.go`

```go
func Randomguess(reader *bufio.Reader) {
	secretNum := rand.Intn(100) + 1 // +1 makes it 1 to 100 instead of 0 to 99
	fmt.Println("I've chosen a number between 1 and 100. Try to guess it!")

	for {
		guess, err := InputGameGuess(reader)
		if err != nil {
			fmt.Println("Invalid input, try entering a number.")
			continue
		}
		if guess > secretNum {
			fmt.Println("Try lower DUDE")
		} else if guess < secretNum {
			fmt.Println("Try Higher COME ON")
		} else {
			fmt.Println(" You Win! ")
			break
		}
	}
}
```

**Explanation:**

- `rand.Intn(100)` returns a number in `[0, 99]`; the `+ 1` shifts it to `[1, 100]`.
- An **infinite `for` loop** keeps asking for guesses.
- Each guess is compared and the game gives a higher/lower hint.
- When the guess matches, `break` ends the loop (and the game).

Unlike the other exercises, this one takes the `reader` directly and runs its own
inner loop, rather than being a one-shot input → logic call.

![Guessing game run](../assets/screenshots/exercise-go/medium-guess.png)
*Screenshot placeholder — the guessing game running with the higher/lower hints.*

---

## 5–7. Pattern printers (the nested-loop trio)

These three exercises are all about **nested loops** — an outer loop for rows, inner
loops for what to print on each row.

### 5. Left-aligned triangle — `pattren.go`

```go
func PrintPattern(n int) {
	for i := 1; i <= n; i++ {
		for j := 1; j <= i; j++ {
			fmt.Print("*")
		}
		fmt.Println()
	}
}
```

Row `i` prints `i` stars, then a newline. With `n = 4`:

```
*
**
***
****
```

### 6. Pyramid — `Pyramidpattren.go`

```go
func PrintPrymidPattern(n int) {
	for i := 1; i <= n; i++ {
		for j := 1; j <= n-i; j++ {
			fmt.Print(" ")
		}
		for k := 1; k <= (2*i - 1); k++ {
			fmt.Print("*")
		}
		fmt.Println()
	}
}
```

Each row has two inner loops:

- **Spaces loop** — prints `n - i` leading spaces, which is what centers the pyramid.
- **Stars loop** — prints `2*i - 1` stars (1, 3, 5, 7…), giving the odd-numbered
  widths that make a triangle.

With `n = 4`:

```
   *
  ***
 *****
*******
```

### 7. Diamond — `Daimondpattren.go`

```go
func PrintDiamond(n int) {
	// top half (including the middle)
	for i := 1; i <= n; i++ {
		for j := 1; j <= n-i; j++ {
			fmt.Print(" ")
		}
		for k := 1; k <= (2*i - 1); k++ {
			fmt.Print("*")
		}
		fmt.Println()
	}
	// bottom half (mirror of the top, minus the middle row)
	for i := n - 1; i >= 1; i-- {
		for j := 1; j <= n-i; j++ {
			fmt.Print(" ")
		}
		for k := 1; k <= (2*i - 1); k++ {
			fmt.Print("*")
		}
		fmt.Println()
	}
}
```

**Explanation:** A diamond is just a pyramid (top half) followed by an **upside-down
pyramid** (bottom half). The second loop counts **down** (`i := n-1; i >= 1; i--`),
which is why it starts wide and narrows. Starting at `n-1` (not `n`) avoids printing
the widest middle row twice. With `n = 4`:

```
   *
  ***
 *****
*******
 *****
  ***
   *
```

![Diamond pattern run](../assets/screenshots/exercise-go/medium-diamond.png)
*Screenshot placeholder — the diamond pattern printed in the terminal.*

---

### Screenshot — Medium menu

![Medium tier menu](../assets/screenshots/exercise-go/medium-menu.png)
*Screenshot placeholder — replace with the Medium exercises menu.*
