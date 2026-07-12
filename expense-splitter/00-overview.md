# Expense Splitter, the POC

This is the biggest thing in this repo. After the small exercises and the learning
playground, this is the first project I built that feels like a real backend. It has
a real login system, a real database workflow, file storage, Docker Compose running
everything, and tests that actually prove the security rules work.

## The idea, in plain words

Anyone who went on a group trip knows the problem. Nobody pays equally as the trip
goes. One person books the hotel, another keeps filling the tank, a third pays for
every lunch, and someone pays nothing the whole trip. By the last day the group chat
turns into an argument with receipts and a friend with a calculator who gets it
wrong.

So the POC is a backend that ends that argument:

1. During the trip, members record what they paid.
2. When the trip is over, the system works out each person's fair share, who owes
   whom, and the smallest set of payments that makes everyone even.
3. Each person then pays their friend in real life (cash or a bank transfer) and
   uploads proof, like a photo of the receipt.
4. The person who got paid confirms they received it, then an admin finalizes it.
   Only then does the payment count as settled.

The most important design decision: **the system never touches real money**. There
is no payment gateway. Its whole job is doing the math right and keeping an honest,
evidence-backed record of who confirmed what. That confirmation needs two people
(the creditor and an admin), which is why I call it the two-key flow.

## What the spec asked for

The full spec is in the project's `idea.md`. The short version:

- The system starts with one default global admin.
- New users must be verified before they can do anything real. The states are:
  `registered`, then `pending_verification`, then `verified` or `rejected`.
- Roles belong to the pair of (user, group), not to the user. The same person can
  be the admin of Trip A and a normal member of Trip B. One global admin sits above
  everything.
- All money is integer **baisa** (1.000 OMR = 1000). No floats anywhere in the
  money code. This rule is non-negotiable.
- Groups have invite tokens, join requests need admin approval, and the admin role
  can be handed to someone else.
- Expenses get validated, long descriptions get cut at 80 characters (in a smart
  way), and everything important is written to an audit log.
- The settlement math: fair shares with a fixed way of handling leftover baisa, and
  a payment plan with as few payments as possible.
- The two-key payment flow: `pending`, `proof_submitted`, `creditor_confirmed`,
  `settled`, with `disputed` as the failure path. And there must be no trick that
  lets someone mark their own debt as paid.
- Proof images must be checked as real images (by their bytes, not their file
  name), and hashed so a swapped file can be caught.
- Plus: a public group status page, an audit log API, a PDF report, reminder
  nudges, and protection against things happening at the same time (like two
  admins clicking finalize at once).

## What the finished thing looks like

Five containers, started with one `docker compose up --build`:

| Service | What it is | Port |
|---|---|---|
| `server` | My Go API (built with Echo) | 8080 |
| `db` | PostgreSQL 16, the app's database | 5433 → 5432 |
| `keycloak` | The login system (with my custom theme) | 8081 |
| `keycloak-db` | Keycloak's own separate Postgres | internal only |
| `minio` | S3-style file storage for proof images | 9000 / console 9001 |

> I gave Keycloak its own database on purpose. A login system should never share
> storage with the app it protects.

## The new stuff I learned here

Everything in my earlier repos was `fmt.Println` and `bufio`. This project is where
I picked up the real toolbox:

| New thing | What it does for me | Where I explain it |
|---|---|---|
| **Keycloak** | Handles login for me, so my server never sees passwords | [03. Keycloak](03-keycloak-auth.md) |
| **sqlc** | Turns my SQL files into type-safe Go code | [02. Database](02-database-sqlc-goose.md) |
| **goose** | Numbered SQL migrations that run on startup | [02. Database](02-database-sqlc-goose.md) |
| **Echo** | The web framework (routes, middleware, JSON) | [01. Architecture](01-architecture-and-stack.md) |
| **pgx** | The Postgres driver with a connection pool | [02. Database](02-database-sqlc-goose.md) |
| **cobra** | Gives my binary subcommands (`serve`, `seed`) | [01. Architecture](01-architecture-and-stack.md) |
| **zap** | Structured logging instead of plain prints | [01. Architecture](01-architecture-and-stack.md) |
| **MinIO** | Stores the proof images | [06. Payments](06-payments-two-key-proofs.md) |
| **fpdf** | Builds the PDF report | [08. Extras](08-audit-nudges-report-postman.md) |
| **Database locks** | `FOR UPDATE`, `FOR SHARE`, version columns | [07. Concurrency](07-concurrency-and-locking.md) |
| **Postman** | A 44-request collection to test the whole API | [08. Extras](08-audit-nudges-report-postman.md) |

## How the repo is laid out

```
Expense-splitter/
├── docker-compose.yml      ← the whole stack: db, keycloak(+db), minio, server
├── Makefile                ← run/test/sqlc/token helpers
├── idea.md                 ← the original POC spec
├── postman/                ← a collection covering every endpoint
├── keycloak/
│   ├── Dockerfile          ← stock Keycloak with my theme baked in
│   ├── realm-export.json   ← imported on first boot: client + seed users
│   └── themes/             ← my login/account/email theme (English + Arabic)
└── server/
    ├── main.go             ← 3 lines, hands off to cobra
    ├── Dockerfile          ← multi-stage build, same trick as exercise-GO
    ├── cmd/                ← cobra commands: serve, seed
    ├── config/             ← reads env vars into one struct
    ├── database/
    │   ├── migration/schema/  ← goose migrations
    │   ├── queries/           ← ALL my SQL lives here (sqlc reads this)
    │   ├── repo/              ← code sqlc GENERATES (I never edit it)
    │   └── seeding/           ← creates the default global admin
    ├── keycloak/           ← my client for calling Keycloak
    ├── handler/            ← thin HTTP handlers
    ├── middleware/         ← checks the login token on every request
    ├── router/             ← every route in one file
    ├── services/           ← the business logic and the math
    ├── storage/            ← small MinIO wrapper
    └── types/              ← shared types, enums, API errors
```

## Running it

```bash
docker compose up --build                    # or: make up
docker compose exec server ./server seed     # create the default global admin
curl http://localhost:8080/health            # {"status":"ok","database":"up"}
```

- Server: http://localhost:8080
- Keycloak admin console: http://localhost:8081 (`admin` / `admin`)
- MinIO console: http://localhost:9001 (`minioadmin` / `minioadmin`)

Keycloak needs about 30 to 60 seconds on first boot to import its realm. My server
doesn't wait for it. It starts right away and only fetches the token keys when the
first request comes in, so the startup order doesn't matter.

![The full stack running](../assets/screenshots/expense-splitter/stack-up.png)
*`docker compose ps` with all five services up.*

![Health check](../assets/screenshots/expense-splitter/health-check.png)
*`curl http://localhost:8080/health` returning ok.*

## Read next

1. [Architecture and the stack](01-architecture-and-stack.md)
2. [Database: goose migrations + sqlc](02-database-sqlc-goose.md)
3. [Keycloak: login and the custom theme](03-keycloak-auth.md)
4. [The domain: users, roles, groups, expenses](04-domain-groups-expenses.md)
5. [The settlement algorithm](05-settlement-algorithm.md)
6. [Payments: the two-key flow and proofs](06-payments-two-key-proofs.md)
7. [Concurrency and locking](07-concurrency-and-locking.md)
8. [Extras: audit, nudges, the PDF report, Postman](08-audit-nudges-report-postman.md)
