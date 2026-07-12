# Expense Splitter, the Extras: Audit, Nudges, the PDF Report and Postman

The supporting pieces that turn the core into a complete product: the audit trail,
the reminder nudges, the PDF report, the admin endpoints, and the Postman
collection I used to drive the whole API.

## The audit log (req #16)

Every action that matters writes an audit row: who did it, what happened, the
before and after, and when:

```sql
CREATE TABLE audit_log (
    id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    group_id      uuid REFERENCES groups (id),
    actor_user_id uuid REFERENCES users (id),
    action        text NOT NULL,
    before        jsonb,
    after         jsonb,
    created_at    timestamptz NOT NULL DEFAULT now()
);
```

The habit that makes it trustworthy: the audit write happens **inside the same
transaction** as the change it describes. `writeAudit(ctx, qtx, …)` takes the
transaction's queries, so if the audit insert fails, the whole operation rolls
back with it. There is no code path where something happens without leaving its
trace.

What gets logged (each with a dotted action name): `expense.created`,
`expense.amount_changed` (with the before and after amounts, an explicit spec
item), `expense.deleted`, `group.closed`, `group.fully_settled`, membership
approvals and rejections, the admin handoff, `payment.proof_submitted`,
`payment.creditor_confirmed`, `payment.settled`, `payment.rejected`. And when the
global admin uses their override, the action gets an `.override` suffix
(`payment.settled.override`). Overrides are never invisible.

`GET /groups/:id/audit` returns the trail (admins only).

## Reminder nudges that don't spam (bonus #5)

`POST /groups/:id/nudges?hours=N` creates reminders for a partly settled group:
for **debtors** sitting on a `pending` payment, and for **creditors** sitting on a
`proof_submitted` one, both older than the threshold.

The interesting requirement is "don't spam". Calling the endpoint five times in a
row must not send five reminders. I solved that in the database, not with app
bookkeeping:

```sql
CREATE TABLE notifications (
    payment_id        uuid NOT NULL,
    recipient_user_id uuid NOT NULL,
    nudge_type        nudge_type NOT NULL,     -- debtor | creditor
    last_sent_at      timestamptz NOT NULL DEFAULT now(),
    UNIQUE (payment_id, recipient_user_id, nudge_type)
);
```

The upsert only "fires" again if the last send is older than the threshold. When
it doesn't fire, zero rows come back, and the service counts that as skipped:

```go
_, err := s.q.UpsertNudge(ctx, ...)
switch {
case errors.Is(err, pgx.ErrNoRows):
	result.Skipped++      // already nudged within the threshold, don't spam
	continue
}
```

First call sends, the next four skip. Delivery is the structured log (the spec
allows email or log). Swapping in real email later only touches one place.

## The PDF report (req #19)

`GET /groups/:id/report.pdf` works only for **fully settled** groups (409
otherwise). It's built with **fpdf**, a pure Go PDF library:

```go
pdf := fpdf.New("P", "mm", "A4", "")
pdf.SetFont("Helvetica", "B", 18)
pdf.Cell(0, 10, "Settlement Report")
...
pdf.CellFormat(width, 7, text, "1", 0, "L", true, 0, "")   // bordered table cells
```

The report contains the trip details, every member's paid / fair share / net, the
full expense list, and the payment plan with **who confirmed and who finalized
each payment**. That last part is rebuilt from the audit trail:

```go
case a.Action == "payment.creditor_confirmed":
	confirmedBy[a.PaymentID] = lookup(*a.ActorUserID)
case strings.HasPrefix(a.Action, "payment.settled"):
	by := lookup(*a.ActorUserID)
	if strings.HasSuffix(a.Action, ".override") {
		by += " (override)"      // overrides show up even in the final PDF
	}
	finalizedBy[a.PaymentID] = by
```

This is the audit log paying off. The report doesn't need any extra
"confirmed_by" columns anywhere, because the history *is* the data. And the money
is printed by the float-free `omr()` helper (`baisa/1000` plus a padded
remainder).

## The admin endpoints

The global admin's toolkit, all guarded by `RequireGlobalAdmin`:

- **Users**: `GET /admin/users?status=` (filter by verification status),
  `GET /admin/users/:id` (details including memberships), `POST .../approve` and
  `.../reject` (the verification decision), and `DELETE /admin/users/:id` (only
  allowed when the user has no memberships).
- **Groups**: `GET /admin/groups` (all groups with member counts and totals), and
  `DELETE /admin/groups/:id` for **untouched groups only**. The `GroupHasHistory`
  query checks for expenses, payments, settlement runs, or audit entries, and
  refuses if it finds any. Nothing with history ever gets hard-deleted.

## The Postman collection

`postman/expense-splitter.postman_collection.json`: **44 requests in 10 folders**,
ordered like a real session. This was my end-to-end testing tool the whole way
through.

The trick that makes it flow is **auto-chained variables**. Each important
response saves what the later requests will need. Login saves the `access_token`,
Create group saves the `groupId` and `inviteToken`, the Settlement plan saves a
`paymentId`, and so on. Run **Login** first, then go top to bottom, and the whole
happy path runs without copying a single id by hand:

1. Login (as the seed admin), 2. Register a member, 3. Approve them,
4. Create a group (the admin-assign flavor), 5. Join and approve the membership,
6. Record expenses, 7. Close the group, 8. The two-key payment flow, 9. The PDF.

Practical notes from using it: tokens die after about 5 minutes (re-run Login when
you see a 401), the image proof needs a real file picked in the Body tab, and for
the PDF use Postman's "Send and Download".

![Postman collection](../assets/screenshots/expense-splitter/postman-collection.png)
*The collection folders in Postman.*

![Login request](../assets/screenshots/expense-splitter/postman-login.png)
*The Login request saving the token into the variables.*

## Testing, the map

Where each promise is proven. Everything runs through the Docker-pinned toolchain:

```bash
make test                                            # everything
make test-pkg PKG=./services RUN='TestTamper'        # one area, verbose
make test-file FILE=services/settlement_test.go      # one file's tests
```

| Suite | What it proves |
|---|---|
| `settlement_test.go` | shares always sum exactly; the spec's reference case; plans balance to zero (including the two-owed, two-owing case) |
| `weighted_test.go` | weighted and subset splits still balance |
| `tamper_test.go` | the three integrity claims plus the bounded override, over the whole space |
| `authz_test.go` | the permission matrix (`decideGroupRole`) |
| `payments_test.go` | the transition engine's behavior |
| `expense_test.go` / `expenses_test.go` | the 80-character word-boundary rule, validation |

The common thread: all the load-bearing logic (the settlement math, the state
machine, the permission checks) was written as **pure functions**, so the tests
need no database, no HTTP, and no containers. It's the same input-to-output
testing style as the `Calc` functions in my exercise-GO repo, just applied to code
that really matters now.
