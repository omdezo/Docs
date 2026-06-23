# exercise-GO — Easy Exercises

The Easy tier lives in the `easy/` package. The file `easy.go` holds the **menu**
and all the **input helpers**; each exercise's actual logic lives in its own small
file (`OddEven.go`, `TempCnv.go`, etc.).

## The Easy menu

```go
func Easy(reader *bufio.Reader) {
	for {
		fmt.Println("1. Even or Odd")
		fmt.Println("2. Largest of Three")
		fmt.Println("3. Celsius Converter to Fahrenheit")
		fmt.Println("4. Simple Discounter Calculater")
		fmt.Println("5. Grading System")
		fmt.Println("6. Swap Two Numbers")
		fmt.Println("7. Days to Weeks Converter")
		fmt.Println("8. Electricity Bill Calculator")
		fmt.Println("9. Simple Calculator")
		fmt.Println("10. Exit Program")

		choice, err := getInput("Choose a program : ", reader)
		if err != nil { /* ... */ continue }
		if choice == "10" { return }

		switch choice {
		case "1":
			number, err := InputOddEven(reader)
			if err != nil {
				fmt.Println("Oops haha That wasn't a valid whole number.")
			} else {
				CheckEvenOrOdd(number)
			}
		// ... cases 2–9 follow the same pattern ...
		}

		again, _ := getInput("\nWould you like to return to the main menu? (y/n): ", reader)
		if strings.ToLower(again) != "y" && strings.ToLower(again) != "yes" {
			fmt.Println("Goodbye!")
			return
		}
	}
}
```

**The repeating pattern for every case:**

1. Call an `Input...` function to read & validate input → returns `(value, error)`.
2. If `err != nil`, print a friendly "not a valid number" message.
3. Otherwise call the matching logic function with the clean value.
4. After the exercise, ask "return to menu? (y/n)". Anything that isn't `y`/`yes`
   exits the tier.

The input helpers nearly all share the same shape: read a line with `getInput`,
convert it with `strconv.Atoi` (string → int) or `strconv.ParseFloat`, and bubble
up any conversion error.

---

## 1. Even or Odd — `OddEven.go`

```go
func CheckEvenOrOdd(number int) {
	if number%2 == 0 {
		fmt.Printf("%d is an even number.\n", number)
	} else {
		fmt.Printf("%d is an odd number.\n", number)
	}
}
```

**Explanation:** The modulo operator `%` gives the remainder of a division. If
`number % 2 == 0` there's no remainder, so the number is even; otherwise it's odd.
`%d` in `Printf` is the placeholder for an integer.

**Input helper** (`InputOddEven`): reads a line, runs `strconv.Atoi` to turn the
text into an `int`, returns an error if it isn't a whole number.

![Even or Odd run](../assets/screenshots/exercise-go/easy-oddeven.png)
*Screenshot placeholder — the Even/Odd exercise running.*

---

## 2. Largest of Three — `LargestOfthree.go`

```go
func FindLargestThree(num1, num2, num3 int) {
	if num1 >= num2 && num1 >= num3 {
		fmt.Printf("The largest number is: %d\n", num1)
	} else if num2 >= num1 && num2 >= num3 {
		fmt.Printf("The largest number is: %d\n", num2)
	} else {
		fmt.Printf("The largest number is: %d\n", num3)
	}
}
```

**Explanation:** Compare each candidate against the other two using `&&` (logical
AND). The first number that is `>=` both others is the largest. Using `>=` (not
`>`) means ties still resolve correctly. The input helper `InputLargestThree` reads
three numbers in a row, returning early if any of them fails to parse.

---

## 3. Celsius → Fahrenheit — `TempCnv.go`

```go
func ConvTemp(C float64) {
	C = (C*9 / 5) + 32
	fmt.Printf("The temperature in Fahrenheit is %0.1f\n", C)
}
```

**Explanation:** Applies the standard formula `F = C × 9/5 + 32`. The value is a
`float64` so decimals survive the division. `%0.1f` formats the result to **one**
decimal place. The input helper reads an integer then casts it to `float64(num)`.

---

## 4. Simple Discounter — `Discounter.go`

```go
func Discounter(price float64) {
	off := 0.1
	if price < 100 {
		fmt.Printf("No discount applied the final price is %0.2f", price)
	} else {
		price = price + (price * off)
		fmt.Printf("10 precent discount applied the final price is %0.2f", price)
	}
}
```

**Explanation:** If the price is under 100, no discount. Otherwise it adjusts the
price by 10% (`price * off`). `%0.2f` formats money to two decimals.

> **Note for future-you:** the branch *adds* `price * off` (`price + ...`), so it
> actually marks the price **up** by 10% rather than discounting it. If the intent
> was a discount, this should be `price - (price * off)`. Documented here as-is.

---

## 5. Grading System — `Gradingsys.go`

```go
func GradingSys(score int) {
	if score > 100 || score < 0 {
		fmt.Println("THAT'S WRONG NUBER BOY")
	} else if score >= 90 {
		fmt.Println("Excelent You got an A")
	} else if score >= 80 {
		fmt.Println("verygood You got an B")
	} else if score >= 70 {
		fmt.Println("Good You got an C")
	} else if score >= 60 {
		fmt.Println("You need to wake up You got an D")
	} else if score < 60 {
		fmt.Println("Try harder You got an F")
	}
}
```

**Explanation:** A classic `if / else if` ladder. The **order matters** — the first
matching branch wins, so checking `>= 90` before `>= 80` is what makes the buckets
work. The very first guard rejects impossible scores (`> 100` or `< 0`).

| Score range | Grade |
|-------------|-------|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| 0–59 | F |

---

## 6. Swap Two Numbers — `SwapTwonum.go`

```go
func Swaptwo(number int) {
	if number < 10 || number > 100 {
		fmt.Printf("Must enter only 2 digits")
		return
	}
	tens := number / 10
	ones := number % 10
	rev := (ones * 10) + tens
	fmt.Printf("original: %d --> Swapped: %d\n ", number, rev)
}
```

**Explanation:** This swaps the two digits of a two-digit number using integer math
instead of strings:

- `number / 10` → the **tens** digit (integer division drops the remainder, so
  `42 / 10 = 4`).
- `number % 10` → the **ones** digit (`42 % 10 = 2`).
- Rebuild reversed: `ones * 10 + tens` → `2 * 10 + 4 = 24`.

The guard rejects anything that isn't a two-digit number.

---

## 7. Days → Weeks — `Daysconv.go`

```go
func DaysToweeksconv(days int) {
	weeks := days / 7
	remainDays := days % 7
	if remainDays == 0 {
		fmt.Printf("%d days is equal to %d week/s", days, weeks)
	} else {
		fmt.Printf("%d days is equal to %d week/s and %d day/s", days, weeks, remainDays)
	}
}
```

**Explanation:** Integer division by 7 gives whole weeks; modulo by 7 gives the
leftover days. If there are no leftover days it prints a cleaner sentence.

---

## 8. Electricity Bill — `Elecbill.go`

```go
func ElecBill(amount float64) {
	if amount < 0 {
		fmt.Println("Please Enter Valid number")
		return
	} else if amount < 101 {
		amount *= 0.5
		fmt.Printf("You should pay %0.2f $", amount)
	} else if amount < 301 {
		amount *= 0.75
		fmt.Printf("You should pay %0.2f $", amount)
	} else if amount > 300 {
		amount *= 1
		fmt.Printf("You should pay %0.2f $", amount)
	}
}
```

**Explanation:** A tiered pricing model based on the number of units used:

| Units | Rate per unit |
|-------|---------------|
| 0–100 | 0.50 |
| 101–300 | 0.75 |
| 301+ | 1.00 |

`amount *= 0.5` is shorthand for `amount = amount * 0.5`. The negative guard runs
first so invalid input is rejected before any pricing.

---

## 9. Simple Calculator — `Calculator.go`

```go
func Calcul(num1, num2 float64, opration string) {
	switch opration {
	case "+":
		fmt.Printf("%0.2f + %0.2f = %0.2f ", num1, num2, num1+num2)
	case "-":
		fmt.Printf("%0.2f - %0.2f = %0.2f ", num1, num2, num1-num2)
	case "*":
		fmt.Printf("%0.2f * %0.2f = %0.2f ", num1, num2, num1*num2)
	case "/":
		fmt.Printf("%0.2f / %0.2f = %0.2f ", num1, num2, num1/num2)
	}
}
```

**Explanation:** A `switch` on the operator string picks which arithmetic to run.
The interesting part is the **input parsing**, in `InputCalculator`:

```go
parts := strings.Fields(input)          // split "5 + 3" into ["5", "+", "3"]
if len(parts) != 3 {
	return 0, 0, "", fmt.Errorf("please use spaces (Format: number [space] operator [space] number)")
}
n1, err := strconv.ParseFloat(parts[0], 64)
op := parts[1]
n2, err := strconv.ParseFloat(parts[2], 64)
```

- `strings.Fields` splits on any run of whitespace into a slice of words.
- The exercise expects exactly **3** parts: number, operator, number. If not, it
  builds a custom error with `fmt.Errorf`.
- `strconv.ParseFloat(s, 64)` converts the text to a 64-bit float, with a tailored
  error message naming the bad token.

So you type something like `12 * 4` and get `12.00 * 4.00 = 48.00`.

![Calculator run](../assets/screenshots/exercise-go/easy-calculator.png)
*Screenshot placeholder — the calculator running (e.g. typing `12 * 4`).*

---

### Screenshot — Easy menu

![Easy tier menu](../assets/screenshots/exercise-go/easy-menu.png)
*Screenshot placeholder — replace with the Easy exercises menu.*
