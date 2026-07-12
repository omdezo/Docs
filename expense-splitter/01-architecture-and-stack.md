# Expense Splitter, Architecture and the Stack

This page is about how everything is wired together: the Docker Compose stack, how
the server is layered inside, and the new packages I used for the first time.

## The Compose stack

`docker-compose.yml` defines five services. The choices worth pointing out:

```yaml
# Keycloak's own database. I kept it separate from the app DB on purpose.
# A login system should never share storage with the app it protects.
keycloak-db:
  image: postgres:16-alpine
  ...

keycloak:
  build:
    context: ./keycloak          # custom image = stock Keycloak + my theme
  command: start-dev --import-realm
  volumes:
    - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    - ./keycloak/themes:/opt/keycloak/themes   # edit the theme live in dev

minio:
  image: minio/minio:latest
  command: server /data --console-address ":9001"
```

- **Two Postgres containers.** One for my app, one for Keycloak. They never mix.
- **`start-dev --import-realm`** makes Keycloak load my realm file (the client, the
  seed users, the theme settings) on its first boot. So anyone who clones the repo
  gets a working login system without clicking through any setup.
- **Health checks on dependencies.** The server waits for the database to actually
  answer `pg_isready` before starting, not just for the container to exist.
- **The theme folder is mounted** as a dev convenience. In dev mode Keycloak
  doesn't cache themes, so I can edit the CSS and just refresh the page.

The server container gets everything through environment variables: the DB
settings, the Keycloak settings, and the storage settings. They all land in one
config struct (more below).

## The server: main, then cobra, then layers

### main.go is three lines

```go
package main

import "expense-splitter/cmd"

func main() {
	cmd.Execute()
}
```

The real work starts in `cmd/`. This was my first time using **cobra**, the CLI
library behind kubectl, gh, and docker. It gives one binary multiple subcommands:

```go
var rootCmd = &cobra.Command{
	Use:   "expense-splitter",
	Short: "Expense Splitter backend",
}

func init() {
	rootCmd.AddCommand(serveCmd, seedCmd)
}
```

So the same binary can do two jobs:

- `./server serve` runs the HTTP API
- `./server seed` creates the default global admin (you run it once after deploy)

### The bootstrap, `cmd/app.go`

Both commands share one function that builds the base of the app:

```go
func NewApp() (*App, error) {
	cfg := config.Load()               // 1. read env vars into a struct

	zl, err := zap.NewProduction()     // 2. set up the logger (zap)
	logger := zl.Sugar()

	db, err := database.New(cfg.Postgres.DSN())   // 3. connect to Postgres + ping

	if err := migration.Run(db.Pool); err != nil { // 4. run migrations
		db.Close()
		return nil, err
	}

	return &App{Cfg: cfg, Logger: logger, DB: db}, nil
}
```

Four steps in a fixed order: config, logger, database, migrations. If any step
fails, the whole process stops. The server can never run against a database that
isn't fully migrated.

**zap** was new to me. Instead of `fmt.Println`, every log line is key-value pairs,
like `logger.Infow("group closed", "group_id", groupID, "total", total)`. That
makes logs searchable and easy for tools to read.

### Wiring the pieces, `cmd/serve.go`

This is plain dependency injection, built from the bottom up:

```go
kc := keycloak.New(app.Cfg.Keycloak)        // client for calling Keycloak
store := storage.New(app.Cfg.Storage)        // MinIO client
svc := services.New(app.DB.Pool, app.Logger, kc, store)  // business logic
h := handler.New(svc, app.Logger)            // HTTP handlers
auth := middleware.NewAuth(app.Cfg.Keycloak) // token-checking middleware

e := router.New(h, auth)                     // Echo with every route
return e.Start(":" + app.Cfg.Port)
```

Each layer only knows about the one below it. No globals, no magic. You can read
this one function and see the entire shape of the app.

## The layer rules

Every request follows the same path:

```
HTTP request
   │
   ▼
middleware/  checks the Bearer token, puts the caller's identity into the context
   │
   ▼
handler/     reads params and the body, validates the shape, nothing more.
   │         Handlers never touch the database.
   ▼
services/    figures out who is calling, checks permissions, does the real work
   │         inside a transaction. Returns (result, types.APIError).
   ▼
database/repo/   the typed queries that sqlc generated (never edited by hand)
```

Two habits keep this clean:

**1. Errors that know their own HTTP status.** `types/errors.go` has one small
error type that carries a status code:

```go
func NewForbiddenError(message string) APIError {
	return NewAPIError(http.StatusForbidden, "forbidden", message)
}
```

Services return these, and handlers just do
`return c.JSON(apiErr.Status, apiErr)`. The service decides what went wrong, the
handler never has to translate errors into status codes.

**2. Handlers stay thin on purpose.** A typical handler is: get the identity from
the context, parse the path param, validate, call the service, return JSON. All
the interesting code lives in `services/`.

## Echo, the web framework

New tech number two. **Echo** replaces the raw standard library HTTP stuff with:

- **Path params** like `/groups/:id/expenses/:expenseId`, read with `c.Param("id")`
- **Middleware on routes**: `e.GET("/me", h.Me, auth.Require())` protects a route
- **Binding**: `c.Bind(&req)` fills a struct from the JSON body
- **Built-ins**: `echomw.Logger()` logs every request, and `echomw.Recover()`
  turns a panic into a 500 instead of killing the whole server

Every route lives in one file, `router/router.go`, so you can see the whole API at
a glance. The public routes come first (register, login, the public status page,
health), and everything else is wrapped with `auth.Require()`.

## Config: env vars into one struct

`config.Load()` reads about 20 env vars into a `types.Config`. Things I did on
purpose:

- **Fail fast.** If a DB setting is missing, the app stops at boot with a clear
  message instead of failing mysteriously later.
- **Good defaults.** Port 8080, sslmode disable, a default admin email.
- **Derive what I can.** If `KEYCLOAK_BASE_URL` isn't set, I build it from the JWKS
  URL, so one variable can drive several.
- **Print the loaded config** (without secrets) at startup. If something is set
  wrong you can see it in the first ten lines of output.

## The Makefile: pinned tools through Docker

A trick worth remembering. My local Go was too old for this project, so the
Makefile runs both sqlc and the Go tests inside Docker containers:

```make
SQLC_RUN := docker run --rm -u "$$(id -u):$$(id -g)" -v "$(CURDIR)/server/database":/src -w /src sqlc/sqlc:1.27.0
GO_RUN   := docker run --rm ... -v "$(CURDIR)/server":/app -w /app golang:1.25

sqlc:  ## Generate type-safe Go from SQL
	$(SQLC_RUN) generate

test:  ## Run all Go tests
	$(GO_RUN) go test ./...
```

The tool versions are pinned in the Makefile, everyone gets identical tools, and
nothing needs to be installed on the machine. Other handy targets:
`make up/down/logs`, `make kc-token` (grabs a login token with curl so I can test
by hand), `make db-reset`, and `make test-pkg PKG=./services RUN='TestTamper'` to
run one area verbosely.

## The server Dockerfile

The same multi-stage pattern I learned in exercise-GO, just newer versions:

```dockerfile
FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY . .
RUN go mod tidy && CGO_ENABLED=0 go build -o server .

FROM alpine:3.20
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server", "serve"]
```

Build with the full Go toolchain, then ship only the small static binary on Alpine.
Notice the CMD runs the **serve** subcommand. The seed command is run by hand with
`docker compose exec server ./server seed`.

## The dependency list (go.mod)

| Package | What it's for |
|---|---|
| `labstack/echo/v4` | the web framework |
| `jackc/pgx/v5` | Postgres driver and pool |
| `pressly/goose/v3` | SQL migrations |
| `spf13/cobra` | CLI subcommands |
| `go.uber.org/zap` | structured logging |
| `golang-jwt/jwt/v5` | reading and checking JWT tokens |
| `MicahParks/keyfunc/v3` | fetches and caches Keycloak's signing keys |
| `minio/minio-go/v7` | talking to MinIO |
| `go-pdf/fpdf` | building the PDF report |
| `google/uuid` | validating UUID path params |

(sqlc itself is not in this list. It's a code generator that runs at dev time; the
code it generates only needs pgx.)

![Make targets](../assets/screenshots/expense-splitter/make-help.png)
*`make help` listing all the targets.*
