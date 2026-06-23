# Moody — My Learning Notes

While I was going through the course I kept a file called `whatilearned.md` where I
jotted down whatever stood out to me after each topic — the stuff that surprised me,
the things that were different from languages I already knew, the little gotchas I
didn't want to forget. This page is me writing those notes out properly.

---

## Why I picked Go

When I started I wanted to know what I was getting into. The way I think about Go now:
it's **compiled**, it's **typed**, and it's object oriented but in its own way. It
feels fast because it doesn't carry a heavy runtime the way something like ASP.NET
does. It's a good fit for general stuff and especially microservices, and it's
flexible. That was enough to get me going.

---

## Printing (course 1)

This was just me testing the basic printing and operation methods to get a feel for
the language. Nothing deep — I mostly wanted to see output on the screen. → `printing.go`

## Variables, strings & numbers (course 2)

I declared variables and used them, and here's the thing that actually surprised me:
I tried declaring a value and **not using it**, and instead of a warning Go gave me an
**error** and refused to compile. So you genuinely can't leave dead code lying around.
Other than that it felt pretty close to C#. → `variables.go`

## Printing & formatting strings (course 3)

I expected this to work like Python, something like `f"{name} {age}"`. Nope. Go went
the C route with `%` format specifiers instead. Go is supposed to be a modern,
trendy language, so it's fair to ask why it doesn't have string interpolation.

So I went looking. There were actual proposals for it, and they got **declined**. The
reasoning was basically that `fmt.Sprintf` already does the job well, and adding
interpolation would just add complexity to the language. There's also a Rob Pike line
that stuck with me: *"Once you understand the building blocks, you shouldn't need help
from the reference manual to write interesting code."* After reading that I felt like
I got my answer. → `printing.go`

## Arrays & slices (course 4)

This was about the different ways to declare and initialize an array, and the two ways
I learned to slice — slicing with the array method, and slicing with the range method.
→ `arrays.go`

## The standard library (course 5)

Go ships with a lot out of the box, and here I touched `strings` and `sort`.

With `strings` I used the usual stuff — `Contains`, `ReplaceAll`, `ToUpper`, `Index`,
`Split`. The thing I noticed is that **none of them change the original value**.
Strings are immutable in Go, so everything returns a new value. I checked it myself by
printing the original string after running all of those, and it was completely
unchanged.

For `sort` I sorted ints and strings with `sort.Ints` and `sort.Strings`, then used
`SearchInts` and `SearchStrings` to find indexes. One thing to be careful about: the
search functions **only work if the slice is already sorted first**. If it isn't, you
don't get an error — you just silently get back a wrong index. → `standardLibrary.go`

## Arrays & slices, deeper (course 6)

Arrays are fixed size, and the size is actually **part of the type** — so `[3]string`
and `[5]string` are completely different types, not the same thing with different
lengths. Slices are the flexible version; they use arrays under the hood but I don't
deal with the size directly. `append` doesn't modify the slice in place, it returns a
new one. And when I slice a range the end index is always exclusive, so `[1:3]` gives
me index 1 and 2 only, not 3. → `arrays.go`, `rage-built-in-types.go`

After this course I felt like I had the vision for how the language works, so I stopped
writing down everything and only noted things that surprised me from there.

## Multiple return values & error handling

One more thing that stood out: returning multiple values fixes error handling in a way
I hadn't seen before. I have to know during compiling whether there's a problem in the
code — it's not like C, C#, C++, TS, Java, or JS. If there's an error, Go **forces** me
to handle it instead of letting me compile and ignore it. → `multiple_return_values.go`

---

These notes line up with the lesson pages, so if I want the actual code behind any
observation here I can jump straight to it:

| What I noted | Where the code lives |
|--------------|----------------------|
| Printing & format verbs | [01 — Go fundamentals](01-go-fundamentals.md) |
| Immutable strings, `sort` gotcha | [05 — Standard library & constants](05-standard-library-and-constants.md) |
| Arrays vs slices, range | [02 — Collections](02-collections.md) |
| Multiple return values | [03 — Functions](03-functions.md) |
