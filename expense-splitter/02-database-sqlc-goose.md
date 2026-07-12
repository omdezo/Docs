# Expense Splitter, Database: goose migrations + sqlc

Two new tools completely changed how I work with the database: **goose** (numbered
migrations) and **sqlc** (it reads my SQL and writes Go code for me). This page
covers both, plus the schema design itself.

## goose: numbered SQL migrations

### What it is and why I wanted it

Instead of running `CREATE TABLE` by hand, every schema change is a numbered SQL
file in `server/database/migration/schema/`:

```
0001_init.sql                        ← the whole starting schema
0002_user_keycloak_id.sql            ← link users to their Keycloak id
0003_group_dates_to_timestamptz.sql  ← changed dates to timestamps
0004_one_group_admin_per_group.sql   ← the "exactly one admin" rule
0005_proof_note.sql                  ← text-note proofs
0006_proof_storage_key.sql           ← where the image lives in MinIO
```

goose keeps track of which files already ran (in a `goose_db_version` table) and
only applies the new ones, in order. A nice side effect: the files are an honest
history. You can literally watch the schema grow with the features, and each file
matches a commit.

Every file has an up part and a down part:

```sql
-- +goose Up
ALTER TABLE users ADD COLUMN keycloak_id uuid UNIQUE;

-- +goose Down
ALTER TABLE users DROP COLUMN keycloak_id;
```

### The migrations live inside the binary and run at startup

The clever bit: the SQL files are compiled into the server binary using Go's
`//go:embed`, and goose runs them every time the server boots:

```go
//go:embed schema/*.sql
var embedMigrations embed.FS

func Run(pool *types.DBPool) error {
	goose.SetBaseFS(embedMigrations)
	goose.SetDialect("postgres")

	db := stdlib.OpenDBFromPool(pool)   // adapt the pgx pool for goose
	defer db.Close()

	return goose.Up(db, "schema")
}
```

- `//go:embed` bakes the `.sql` files into the executable. The deployed container
  doesn't need migration files on disk, and the binary can never be out of sync
  with its own schema.
- `stdlib.OpenDBFromPool` adapts my pgx pool to the standard interface goose
  expects, so I don't need a second database connection.
- Since `NewApp()` runs migrations before anything else, a fresh clone goes from
  `docker compose up` to a fully ready database with zero manual steps.

## The schema: let the database defend itself

The full schema is in `0001_init.sql`. My guiding idea was simple: put the
important rules **in the database itself**, so even buggy code can't break the
data. The highlights:

### An enum for every status

```sql
CREATE TYPE verification_status AS ENUM ('registered', 'pending_verification', 'verified', 'rejected');
CREATE TYPE group_status        AS ENUM ('open', 'closed', 'settled');
CREATE TYPE membership_role     AS ENUM ('group_admin', 'member');
CREATE TYPE payment_status      AS ENUM ('pending', 'proof_submitted', 'creditor_confirmed', 'disputed', 'settled');
...
```

With enums, a typo'd status is a database error, not silent bad data. (These map
straight to Go types through sqlc, more on that below.)

### Uniqueness as business rules

```sql
-- there can only ever be ONE global admin
CREATE UNIQUE INDEX one_global_admin ON users (is_global_admin) WHERE is_global_admin;

-- exactly one group-admin per group, at all times (migration 0004)
CREATE UNIQUE INDEX one_group_admin_per_group ON memberships (group_id) WHERE role = 'group_admin';

-- settlement can only ever run ONCE per group
group_id uuid NOT NULL UNIQUE REFERENCES groups (id)   -- on settlement_runs

-- only one *current* proof per payment (older ones stay as history)
CREATE UNIQUE INDEX one_current_proof_per_payment ON proofs (payment_id) WHERE is_current;
```

These are **partial unique indexes**, which were new to me. The `WHERE` part means
the uniqueness only applies to rows matching the condition. So you can have a
million normal users, but only one row where `is_global_admin` is true. Four core
business rules live in the database, where no race condition can beat them.

### Foreign keys that carry meaning

```sql
CREATE TABLE expenses (
    ...
    paid_by uuid NOT NULL,
    FOREIGN KEY (group_id, paid_by) REFERENCES memberships (group_id, id)
);
```

`paid_by` doesn't point at a user. It points at a **membership** (the user+group
pair), and the two-column foreign key forces that membership to be in the same
group as the expense. So it's physically impossible to record an expense for
someone who isn't in the group. Payments do the same for both sides, plus
`CHECK (from_user_id <> to_user_id)` so nobody can owe themselves.

### Money and deletes

```sql
amount_baisa bigint NOT NULL CHECK (amount_baisa > 0),   -- whole-number money
deleted_at   timestamptz,                                 -- soft delete
```

Amounts are `bigint` baisa with a "must be positive" check. Deleting an expense
doesn't actually delete the row. It just sets `deleted_at`, so the history stays
for the audit trail, and every query filters `deleted_at IS NULL`.

### citext for emails

```sql
CREATE EXTENSION IF NOT EXISTS citext;
email citext NOT NULL UNIQUE
```

`citext` is case-insensitive text. `Omar@x.com` and `omar@x.com` are the same
email at the database level, so you can't make a duplicate account by changing the
letter case.

## sqlc: I write SQL, it writes the Go

If I had to pick the single biggest workflow upgrade in this project, it's sqlc.

### The problem it solves

Normally in Go you have two options for the database. Either you write raw SQL and
call `rows.Scan(&a, &b, &c)` everywhere (wordy, easy to mix up the order, no type
safety), or you use an ORM (lots of magic, and you lose control of the SQL). sqlc
is a third option:

1. I write plain SQL in files under `server/database/queries/`, and I give each
   query a name and a shape.
2. I run `make sqlc` (it runs `sqlc/sqlc:1.27.0` through Docker).
3. sqlc reads my schema (the goose migration files!) and my queries, checks that
   the SQL actually matches the real tables, and generates Go functions with typed
   inputs and outputs into `server/database/repo/`.

If a query mentions a column that doesn't exist, generation fails. SQL mistakes
get caught while I'm coding, not at 2am in production.

### What a query looks like

Input (`queries/payments.sql`):

```sql
-- name: TransitionPayment :one
UPDATE payments
SET status = @status, version = version + 1, updated_at = now()
WHERE id = @id::uuid AND version = @version
RETURNING id, from_user_id, to_user_id, amount_baisa, status, created_at;
```

- `-- name: TransitionPayment :one` sets the generated function's name and shape.
  `:one` means one row back, `:many` means a slice, `:exec` means no rows, and
  `:execrows` means "tell me how many rows were affected".
- `@status`, `@id`, `@version` are named parameters that become struct fields.

Output (`repo/payments.sql.go`, shortened):

```go
type TransitionPaymentParams struct {
	Status  types.PaymentStatus `json:"status"`
	ID      string              `json:"id"`
	Version int32               `json:"version"`
}

func (q *Queries) TransitionPayment(ctx context.Context, arg TransitionPaymentParams) (TransitionPaymentRow, error) {
	...
}
```

From the service layer I just call
`qtx.TransitionPayment(ctx, repo.TransitionPaymentParams{...})` and get a typed
row back. No `Scan`, no counting placeholders, no `interface{}`.

### Optional filters with `sqlc.narg`

The expense list can filter by category, payer, and a search word, all optional.
In sqlc that's one query with nullable named args:

```sql
-- name: ListExpenses :many
SELECT e.id, m.user_id AS paid_by, e.amount_baisa, e.category, e.description,
       e.occurred_on::text AS occurred_on, e.split_type, e.created_at
FROM expenses e
JOIN memberships m ON m.id = e.paid_by
WHERE e.group_id = @group_id::uuid
  AND e.deleted_at IS NULL
  AND (sqlc.narg('category')::expense_category IS NULL OR e.category = sqlc.narg('category'))
  AND (sqlc.narg('paid_by')::uuid IS NULL OR m.user_id = sqlc.narg('paid_by'))
  AND (sqlc.narg('search')::text IS NULL OR e.description ILIKE ('%' || sqlc.narg('search') || '%') ESCAPE '\')
ORDER BY e.occurred_on, e.created_at;
```

Each `sqlc.narg(...)` becomes a pointer field in the params struct. `nil` means
"don't filter by this", and the `IS NULL OR ...` pattern makes Postgres skip that
condition. One query handles every filter combination.

> A small related detail in the service layer: the search word goes through
> `escapeLike()` first, which escapes `%`, `_` and `\`. Together with the
> `ESCAPE '\'` in the SQL, searching for `"50%"` finds the actual text `50%`
> instead of treating `%` as a wildcard.

### The type mapping, `sqlc.yaml`

Out of the box, sqlc maps Postgres types to driver-specific types like
`pgtype.UUID`. I overrode the mappings so the generated code speaks my app's
language:

```yaml
overrides:
  - db_type: "uuid"
    go_type: "string"
  - db_type: "timestamptz"
    go_type: { import: "time", type: "Time" }
  # Postgres enums map to MY OWN enum types in server/types:
  - db_type: "payment_status"
    go_type: { import: "expense-splitter/types", type: "PaymentStatus" }
  - db_type: "membership_role"
    go_type: { import: "expense-splitter/types", type: "MembershipRole" }
  ...
```

The last part is my favorite trick: the database enums and my Go enum types hold
the same values, so `p.Status == types.PaymentSettled` compares a database column
against a Go constant, fully type-checked, with no string casting anywhere.

### The golden rule

```
queries/*.sql   ← I write this
repo/*.sql.go   ← sqlc writes this. I NEVER edit it by hand.
```

Every generated file starts with `// Code generated by sqlc. DO NOT EDIT.` When
the repo code needs to change, I change the SQL or the schema and regenerate.

## pgx, the driver underneath

`database/init.go` builds a **pgxpool** (a pool of connections that all the
request goroutines share) and pings it once at startup, so a wrong DSN fails
immediately. Services use the pool to open transactions (`s.db.Begin(ctx)`), and
the generated queries can run on either the pool or a transaction:
`qtx := s.q.WithTx(tx)` rebinds the same typed queries into the transaction. You
see that line in every multi-step service in the project.

![sqlc generate](../assets/screenshots/expense-splitter/sqlc-generate.png)
*`make sqlc` running, plus the generated repo files.*
