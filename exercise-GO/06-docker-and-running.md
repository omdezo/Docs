# exercise-GO — Running & Docker

## Running locally (no Docker)

You need Go installed (1.18+).

```bash
# from the exercise-GO project root
go run main.go
```

This compiles and launches the CLI. You'll see the main difficulty menu; pick a
tier, pick an exercise, follow the prompts.

To build a standalone binary instead:

```bash
go build -o exercise-go .   # produces an ./exercise-go executable
./exercise-go
```

(The repo already contains a pre-built `exercise-go` binary.)

---

## Running with Docker

The project is packaged so it can run in a container without Go installed on the
host. Two files drive this: `Dockerfile` and `docker-compose.yml`.

### The Dockerfile (multi-stage build)

```dockerfile
# Build stage
FROM golang:1.18 AS builder

WORKDIR /app

COPY go.mod ./
COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o exercise-go .

# Runtime stage
FROM debian:bookworm-slim

WORKDIR /app

COPY --from=builder /app/exercise-go .

CMD ["./exercise-go"]
```

**Why two stages?**

- **Build stage** (`golang:1.18`) — has the full Go toolchain. It copies the source
  in and compiles the binary.
  - `CGO_ENABLED=0` — produces a **statically linked** binary with no C dependencies,
    so it can run on a minimal base image.
  - `GOOS=linux` — targets Linux explicitly.
- **Runtime stage** (`debian:bookworm-slim`) — a tiny image that does **not** contain
  the Go compiler. It only copies the finished binary out of the build stage
  (`COPY --from=builder`).

The result is a much smaller final image: you ship the ~370 KB binary, not the
whole Go SDK.

- `CMD ["./exercise-go"]` — what runs when the container starts.

### The docker-compose file

```yaml
services:
  app:
    build: .
    image: exercise-go
    container_name: exercise-go
    stdin_open: true
    tty: true
```

The two important lines for a **CLI** program:

- `stdin_open: true` (equivalent to `docker run -i`) — keeps standard input open so
  the program can read what you type.
- `tty: true` (equivalent to `-t`) — allocates a terminal so the menus render and
  the cursor behaves.

Without these two, an interactive menu program would immediately hit end-of-input
and exit.

### Commands

```bash
# build the image and start the interactive container
docker compose run --rm app

# or build + up (attach to see the menu)
docker compose up --build
```

> `docker compose run --rm app` is the most reliable way to use an interactive CLI
> in compose — it attaches your terminal and removes the container on exit.

### The .dockerignore

A small `.dockerignore` keeps unneeded files out of the build context (the pre-built
binary, etc.), which makes builds faster and the image cleaner.

---

### Screenshot — running in Docker

![exercise-GO running inside a container](../assets/screenshots/exercise-go/docker-run.png)
*Screenshot placeholder — replace with the program running via Docker.*
