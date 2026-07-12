# My Go Learning Docs

This is where I'm writing down everything I built while learning Go during my Rihal
internship. Right now there are two projects in here, but I'm keeping this set up so I
can drop in more later without reshuffling anything, each project just gets its own
section below and its own folder.

---

# Projects

## 1. exercise-GO

A command-line app I built with three difficulty levels, easy, medium, and hard. You
run it, pick a level, pick an exercise, and it asks you for input and runs. The hard
section even has real unit tests, and the whole thing is dockerized.

1. [Overview](exercise-GO/00-overview.md): start here
2. [Architecture & flow](exercise-GO/01-architecture-and-flow.md): how it all fits together
3. [Easy exercises](exercise-GO/02-easy-exercises.md)
4. [Medium exercises](exercise-GO/03-medium-exercises.md)
5. [Hard exercises](exercise-GO/04-hard-exercises.md)
6. [Testing](exercise-GO/05-testing.md)
7. [Docker & running it](exercise-GO/06-docker-and-running.md)

## 2. Moody

My "learning Go from scratch" folder. Every file in here is one lesson, printing,
variables, loops, pointers, maps, all of it. There's also a little bill program I kept
rebuilding, adding one new thing each time until it could read input, do the math, and
save to a file.

1. [Overview](moody/00-overview.md): start here
2. [Go fundamentals](moody/01-go-fundamentals.md): first code, printing, variables, loops
3. [Collections](moody/02-collections.md): arrays, slices, maps, range
4. [Functions](moody/03-functions.md): multiple returns, variadic, recursion
5. [Pointers & memory](moody/04-pointers-and-memory.md)
6. [Standard library & constants](moody/05-standard-library-and-constants.md)
7. [Structs & the bill project](moody/06-structs-and-bill-project.md)
8. [My learning notes](moody/07-learning-notes.md)

## 3. Expense Splitter

The POC that put all of it together, a real backend for splitting shared trip
expenses. Members record what they paid, the system computes a fair, near-minimal
who-pays-whom plan in exact integer baisa, and every payment goes through a two-key
proof-and-confirmation workflow. This is where I picked up Keycloak, sqlc, goose,
Echo, MinIO, and real concurrency control.

1. [Overview: the POC](expense-splitter/00-overview.md), start here
2. [Architecture & the stack](expense-splitter/01-architecture-and-stack.md): Compose, cobra, Echo, zap, the layers
3. [Database: goose + sqlc](expense-splitter/02-database-sqlc-goose.md), migrations, type-safe SQL, the schema
4. [Keycloak](expense-splitter/03-keycloak-auth.md): delegated auth, JWT validation, the custom theme
5. [Domain: users, roles, groups, expenses](expense-splitter/04-domain-groups-expenses.md)
6. [The settlement algorithm](expense-splitter/05-settlement-algorithm.md): baisa math, fair shares, the greedy plan
7. [Payments: two-key state machine & proofs](expense-splitter/06-payments-two-key-proofs.md), MinIO, magic bytes, tamper tests
8. [Concurrency & locking](expense-splitter/07-concurrency-and-locking.md): FOR UPDATE/SHARE, optimistic locking
9. [Ops & extras](expense-splitter/08-audit-nudges-report-postman.md): audit, nudges, the PDF report, Postman

---

# Screenshots

I left screenshot slots all over these pages. When I have a screenshot I save it into
the right folder under `assets/screenshots/` using the file name the page already points
at, and it shows up on its own, no editing needed. The full list of what goes where
lives in [assets/screenshots/README.md](assets/screenshots/README.md).

---

# How the folders are laid out

```
DocumentationWork/
├── README.md            ← this file
├── assets/
│   └── screenshots/     ← my screenshots go here, one subfolder per project
├── exercise-GO/         ← docs for the CLI exercises app
├── moody/               ← docs for the Go fundamentals playground
└── expense-splitter/    ← docs for the expense-splitter backend POC
```

---

# Adding a new project later

When I start documenting something new, I keep it consistent with what's already here:

1. Make a new folder for it (e.g. `myproject/`) and a screenshots subfolder
   (`assets/screenshots/myproject/`).
2. Write the pages starting at `00-overview.md`, numbered in reading order.
3. Add a new `## <number>. <Project name>` section above with a numbered list linking
   each page.

That's it, the layout above already has room for it, so nothing else needs to change.

---

# Quick reminders to myself

- It's Go **1.18**.
- Run the exercises app from its root with `go run main.go`.
- The Moody files run one at a time: `go run <file>.go` (each one is its own little program).
