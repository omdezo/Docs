# Moody — Structs & the "Bill" Mini-Project

The bill project is the most complete piece of Moody. It's a small program that
builds a restaurant-style bill, and it's **rebuilt several times** across sub-folders
of `interngoLang/`, each version layering on one new skill. This page walks the
stages in learning order and explains the shared `Bill` struct and its methods.

## The sub-folders (build order)

| Stage | Folder | New thing learned |
|-------|--------|-------------------|
| 1 | `structsandcustom/` | Defining a struct + methods, calling them directly |
| 2 | `user_input/` | Reading input from the keyboard |
| 3 | `switch statements/` | Branching on a menu choice with `switch` |
| 4 | `Parsing Floats/` | Converting text input to numbers, actually mutating the bill |
| 5 | `saving files/` | Writing the bill to a `.txt` file on disk |

> Each folder is its own `package main` with a `main.go` (the driver) and a
> `bill.go` (the data + methods). You run a stage with, e.g.,
> `go run "interngoLang/Parsing Floats/"*.go`.

---

## The shared `Bill` struct & methods (`bill.go`)

Almost every stage shares this same file. It's the heart of the project.

```go
type Bill struct {
	name  string
	items map[string]float64   // item name → price
	tip   float64
}

// constructor: make a new bill
func newBill(name string) Bill {
	b := Bill{
		name:  name,
		items: map[string]float64{"pie": 10.99, "cake": 8.99},
		tip:   0,
	}
	return b
}
```

**`type Bill struct { ... }`** defines a custom type bundling three fields together:
a name, a map of items→prices, and a tip. **`newBill`** is a constructor-style
function that returns a ready-to-use `Bill` pre-seeded with two items.

### Methods with a pointer receiver

```go
// format the bill into a printable string
func (b *Bill) format() string {
	formattedBill := "Bill breakdown:\n"
	var total float64 = 0

	for k, v := range b.items {
		formattedBill += fmt.Sprintf("%-25v ... $%.2f\n", k+":", v)
		total += v
	}
	formattedBill += fmt.Sprintf("%-25v ...$%v\n", "tip:", b.tip)
	formattedBill += fmt.Sprintf("%-25v ... $%.2f\n", "total:", total+b.tip)
	return formattedBill
}

// update the tip
func (b *Bill) updateTip(tip float64) {
	(*b).tip = tip
}

// add an item to the bill
func (b *Bill) addItem(name string, price float64) {
	b.items[name] = price
}
```

**The `(b *Bill)` part is a method receiver** — it attaches the function to the
`Bill` type, so you call it as `mybill.format()`. The `*Bill` (pointer receiver)
means the method works on the **actual** bill, not a copy — so `updateTip` and
`addItem` really change it. This is the exact lesson from
[pointers & pass-by-value](04-pointers-and-memory.md), applied for real.

**Inside `format`:**

- `%-25v` left-aligns each label in a 25-wide column (the dotted-menu look).
- `%.2f` shows prices to two decimals.
- It ranges the items map to sum a running `total`, adds the tip, and returns one
  formatted string.

> `(*b).tip = tip` and `b.tip = tip` mean the **same** thing — Go auto-dereferences
> pointers for field access, so the explicit `(*b)` in `updateTip` is just showing
> the long form.

---

## Stage 1 — `structsandcustom/` (calling methods directly)

```go
func main() {
	mybill := newBill("Omar")
	mybill.addItem("coffee", 3.25)
	mybill.updateTip(10)
	fmt.Println(mybill.format())
}
```

The simplest driver: no input, no menu. It just **creates** a bill, **adds** an item,
**sets** a tip, and **prints** the formatted result. This is the "does the struct +
methods even work?" stage.

![structsandcustom output](../assets/screenshots/moody/bill-stage1.png)
*Screenshot placeholder — the stage 1 bill running, printing the formatted breakdown.*

---

## Stage 2 — `user_input/` (reading the keyboard)

Adds the shared input helper and a create/prompt flow:

```go
func getInput(prompt string, r *bufio.Reader) (string, error) {
	fmt.Print(prompt)
	input, err := r.ReadString('\n')
	return strings.TrimSpace(input), err
}

func CreateBill() Bill {
	reader := bufio.NewReader(os.Stdin)
	name, _ := getInput("create a new bill name: ", reader)
	b := newBill(name)
	fmt.Println("create the bill - ", b.name)
	return b
}

func promptOptions(b Bill) {
	reader := bufio.NewReader(os.Stdin)
	opt, _ := getInput("choose option(a- add item, s- save bill, t - add tip)", reader)
	fmt.Println(opt)   // at this stage it only ECHOES the choice
}
```

This stage just proves it can **read** a bill name and an option from the user. The
option isn't acted on yet — `promptOptions` only prints it back. (The commented-out
lines in the file show the longer `reader.ReadString` form that `getInput` replaced.)

---

## Stage 3 — `switch statements/` (branching on the choice)

Now `promptOptions` **acts** on the option with a `switch`:

```go
func promptOptions(b Bill) {
	reader := bufio.NewReader(os.Stdin)
	opt, _ := getInput("choose option(a- add item, s- save bill, t - add tip)", reader)
	switch opt {
	case "a":
		name, _ := getInput("Item name: ", reader)
		price, _ := getInput("Item price: ", reader)
		fmt.Println(name, price)         // reads, but still just prints
	case "t":
		tip, _ := getInput("Ener tip amount ($): ", reader)
		fmt.Println(tip)
	case "s":
		fmt.Println("you chose s")
	default:
		fmt.Println("that was not a valid option...")
		promptOptions(b)                 // invalid → ask again (recursion)
	}
}
```

The new skill is the **`switch` on user input**, plus a neat trick: the `default`
case calls `promptOptions(b)` again, so an invalid choice **re-prompts** the user.
Prices are still read as raw text and only printed — converting them comes next.

---

## Stage 4 — `Parsing Floats/` (text → numbers, real mutation)

This is where the bill actually changes. The `"a"` and `"t"` cases now **parse** the
text into a `float64` and call the methods:

```go
case "a":
	name, _ := getInput("Item name: ", reader)
	price, _ := getInput("Item price: ", reader)

	p, err := strconv.ParseFloat(price, 64)   // text → float64
	if err != nil {
		fmt.Println("The price must be a number ")
		promptOptions(b)
	}
	b.addItem(name, p)                         // really add it
	fmt.Println("item added ", name, price)

case "t":
	tip, _ := getInput("Ener tip amount ($): ", reader)
	t, err := strconv.ParseFloat(tip, 64)
	if err != nil {
		fmt.Println("The tip must be a number ")
		promptOptions(b)
	}
	b.updateTip(t)                             // really update the tip
	fmt.Println("tip added - ", tip)
	promptOptions(b)
```

New skills:

- **`strconv.ParseFloat(price, 64)`** — convert the typed string into a 64-bit float,
  with an `error` if it isn't a number.
- **Error handling on bad input** — print a message and re-prompt.
- **Calling the mutating methods** (`b.addItem`, `b.updateTip`) so the data really
  changes.

---

## Stage 5 — `saving files/` (persisting to disk)

The final stage adds a `save()` method and starts the bill **empty** so the user
fills it themselves:

```go
// in bill.go — note items starts empty here
items: map[string]float64{},

// save bill to a file
func (b *Bill) save() {
	data := []byte(b.format())
	err := os.WriteFile("bills/"+b.name+".txt", data, 0644)
	if err != nil {
		panic(err)
	}
	fmt.Println("bill was saved to file")
}
```

And the `"s"` case now actually saves:

```go
case "s":
	b.save()
	fmt.Println("you chose to save the bill ", b.name)
```

New skills:

- **`os.WriteFile(path, data, 0644)`** — write bytes to a file. The path is built
  from the bill's name (`"bills/" + b.name + ".txt"`); `0644` is the Unix file
  permission (owner read/write, others read).
- **`[]byte(b.format())`** — `WriteFile` wants raw bytes, so the formatted string is
  converted to a `[]byte`.
- **`panic(err)`** — if writing fails, crash with the error (a blunt but valid way to
  surface an unrecoverable problem).

The repo already contains saved output from running this stage:

```
interngoLang/saving files/bills/omar.txt
interngoLang/saving files/bills/osad.txt
```

![saved bill file](../assets/screenshots/moody/bill-save-file.png)
*A saved bill `.txt` file from running the stage 5 program.*

---

## The whole arc in one sentence

> **struct + methods** → **read input** → **switch on choice** → **parse & mutate** →
> **save to disk** — each folder is the previous one plus exactly one new Go skill.
