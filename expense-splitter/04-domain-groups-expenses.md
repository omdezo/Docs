# Expense Splitter, the Domain: Users, Roles, Groups and Expenses

This page covers the business rules: account verification, the per-group role
model, how permission checks work, group and membership management, and expense
recording with its validation and the 80-character truncation rule.

## The user's life in the system

A user exists in two places at once:

1. **Keycloak** holds their login and password ([page 03](03-keycloak-auth.md)).
2. **My `users` table** holds their verification status and the global-admin flag.

The verification states (a Postgres enum):

```
registered → pending_verification → verified
                                  ↘ rejected
```

- `POST /verification` is the user saying "please verify me"
  (`registered` becomes `pending_verification`).
- `POST /admin/users/:id/approve|reject` is the **global admin** deciding.

A user who isn't verified can log in and see `/me`, but can't join groups, record
expenses, or be part of any settlement.

## The principal: who is calling?

Almost every service starts with the same line:

```go
caller, err := s.principalByKeycloakID(ctx, id.Subject)
```

The token's `sub` (the Keycloak user id) gets resolved to a **Principal**, my
little "who is this" struct:

```go
type Principal struct {
	UserID             string
	Email              string
	IsGlobalAdmin      bool
	VerificationStatus VerificationStatus
}
```

If no local row is linked to that subject yet, the caller gets
`403 "account not registered"`. A valid Keycloak token alone is not enough; you
also have to be registered in the app.

## Roles live on the (user, group) pair

The most important modeling rule from the spec: **a role belongs to the pair of
user and group**, not to the user. The same person can be `group_admin` of Trip A
and a plain `member` of Trip B:

```sql
CREATE TABLE memberships (
    group_id uuid NOT NULL REFERENCES groups (id),
    user_id  uuid NOT NULL REFERENCES users (id),
    role     membership_role   NOT NULL DEFAULT 'member',    -- group_admin | member
    status   membership_status NOT NULL DEFAULT 'requested', -- requested | approved | rejected
    UNIQUE (group_id, user_id),
    ...
);
```

Above all the groups sits the **global admin**: a single flag on `users`, and the
`one_global_admin` index guarantees there is only ever one.

## The permission layer, `services/authz.go`

All permission checks go through one small `Authorizer` with three methods:

```go
func (a *Authorizer) RequireGlobalAdmin(p *types.Principal) types.APIError
func (a *Authorizer) RequireVerified(p *types.Principal) types.APIError
func (a *Authorizer) RequireGroupRole(ctx, p, groupID string, need types.MembershipRole) types.APIError
```

`RequireGroupRole` loads the caller's membership row for **that exact group** and
hands the decision to a small pure function:

```go
func decideGroupRole(p *types.Principal, m types.Membership, found bool, need types.MembershipRole) types.APIError {
	if p.IsGlobalAdmin {
		return nil            // the global admin passes EVERY group check, no membership needed
	}
	if !found {
		return types.NewForbiddenError("not a member of this group")
	}
	if !m.Active() {
		return types.NewForbiddenError("membership not approved")
	}
	if !m.Satisfies(need) {
		return types.NewForbiddenError("insufficient group role")
	}
	return nil
}
```

Three things I like about how this turned out:

- **The spec's global-admin rule is literally the first if.** The spec says any
  "is the caller this group's admin?" check must also pass for the global admin,
  without needing a membership row. One line.
- **It's a pure function.** No database, no context. So the entire permission
  matrix is unit-tested directly in `authz_test.go`, every combination of caller,
  membership, and requirement.
- **Having a membership row is not enough.** Only `approved` memberships count.
  A `requested` one can't do anything yet.

## Groups

### Creating one, two flavors

`POST /groups` behaves differently depending on who calls it:

- **A verified user** creates a group and automatically becomes its `group_admin`
  (the approved membership row is inserted in the same transaction).
- **The global admin** creates a group *for others*. They must name a
  `group_admin_user_id`, that member gets the admin role, and the global admin
  stays out of the group entirely. They are not part of the trip or the split; the
  spec is explicit about that.

Every group gets two random tokens at insert time (schema defaults):

- `invite_token` is shared privately. Verified users use it to ask to join.
- `status_token` is the **public** share token for the no-login status page.

Two separate tokens on purpose: knowing the public status link must not let a
stranger request to join the group.

### Update and close

- `PATCH /groups/:id` is for the group admin, and only while the group is open.
  The SQL itself enforces it (`UPDATE ... WHERE id = $1 AND status = 'open'
  RETURNING ...`). If zero rows come back, the group was closed in the meantime,
  and the caller gets a 409.
- `POST /groups/:id/close` is the big one: it freezes the expenses and computes
  the settlement. Full walkthrough in [page 05](05-settlement-algorithm.md).

### The public status page

`GET /public/groups/:token` is the only group view with no login. Given the status
token, it returns exactly four things: the trip name, the status, the total spent,
and the member count. **No per-person money details.** The spec draws that privacy
line, and the SQL only selects those four columns, so there is nothing extra to
leak.

## Membership: invite and approve

Joining is always "request, then approve". There is no open self-join:

```
verified user + invite token → POST /groups/join            (status: requested)
group admin  → GET  /groups/:id/requests                    (see who's waiting)
group admin  → POST /groups/:id/members/:userId/approve     (requested → approved)
             → POST /groups/:id/members/:userId/reject      (requested → rejected)
```

Other membership rules from the spec, each with its own guard in the code:

- **A member with any recorded expense can't be removed.** Removing them would
  corrupt the split. The service checks for expenses (and expense shares) before
  allowing `DELETE /groups/:id/members/:userId`.
- **The admin handoff** (`POST .../promote`): the current admin gives the role to
  another approved member. The demote and the promote run inside one transaction,
  under the "one admin per group" unique index, so there is exactly one admin at
  every moment. Details in [page 07](07-concurrency-and-locking.md).

## Expenses

### Recording one, `POST /groups/:id/expenses`

`services/expenses.go` checks everything the spec asks for, inside one
transaction:

```go
g, err := qtx.LockGroupForExpense(ctx, ...)   // FOR SHARE lock + date range check
if g.Status != types.GroupOpen  { return 409 "group is not open" }
if !g.InRange                    { return 400 "occurred_on is outside the trip dates" }

m, err := qtx.GetMembership(ctx, ...)          // caller must be an approved member
```

My favorite detail is how **"you can only record what YOU paid" is enforced**. The
expense's `paid_by` column stores the caller's own membership id, and there is
simply no API field for "who paid". You cannot record an expense for someone else
because there is no way to even ask for it.

The date check happens in SQL, in the same locked read:

```sql
SELECT status, (@occurred_on::date BETWEEN start_date::date AND end_date::date)::bool AS in_range
FROM groups WHERE id = @id::uuid
FOR SHARE;
```

(Why `FOR SHARE`? So an expense can't sneak in while the group is being closed.
That story is on [page 07](07-concurrency-and-locking.md).)

For weighted or subset splits (bonus #4), every user named in `shares[]` is
checked to be an approved member of this group. Otherwise settlement could hand
debt to a stranger.

### Editing and deleting: your own, while open

- `PATCH .../expenses/:expenseId` works only while the group is open and only on
  your own expenses (`old.UserID != caller.UserID` gives a 403). If the **amount**
  changed, the audit log records the before and after values. That's a spec
  requirement.
- `DELETE` is a **soft delete** (it sets `deleted_at`), so the row stays for the
  audit history. Changing the shares of an existing expense is rejected with
  "delete and re-record". Editing a split in place is asking for trouble.

### Listing, filters, and the 80-character rule

`GET /groups/:id/expenses?category=&paid_by=&q=` uses the dynamic sqlc query from
[page 02](02-database-sqlc-goose.md). The listing applies the spec's little
formatting rule (req #11): descriptions longer than 80 characters get cut **at a
word boundary** with `...`. You should get `"dinner at the ..."` and never
`"dinner at the har..."`:

```go
func truncateDescription(s string) string {
	const ellipsis = "..."
	if utf8.RuneCountInString(s) <= descriptionMaxLen {
		return s
	}
	runes := []rune(s)
	budget := runes[:descriptionMaxLen-len(ellipsis)]

	lastSpace := -1
	for i := len(budget) - 1; i >= 0; i-- {
		if budget[i] == ' ' { lastSpace = i; break }
	}
	if lastSpace < 0 {
		return string(budget) + ellipsis     // one giant word, hard cut
	}
	head := strings.TrimRight(string(budget[:lastSpace]), " ")
	return head + " " + ellipsis
}
```

How it works: keep a budget of 77 runes (80 minus the three dots), walk backwards
to the last space inside that budget, cut there, and add ` ...`. It works on runes
(`[]rune`, `utf8.RuneCountInString`), so multibyte text like Arabic never gets cut
in the middle of a character. This is the runes lesson from my exercises repo,
now doing a real job.

Only the **listing** truncates. The full description stays complete in the
database.

## The summary, `GET /groups/:id/summary`

Returns the money picture the spec asks for: name, dates, member count, total
spent, spend per category, and for each member their **paid**, **fair share**, and
**net balance** (paid minus fair share). For an open group it's computed live; the
same math later becomes the frozen settlement snapshot.

![Create group via Postman](../assets/screenshots/expense-splitter/postman-create-group.png)
*Creating a group in Postman, with the tokens in the response.*

![Group summary](../assets/screenshots/expense-splitter/group-summary.png)
*The `/groups/:id/summary` response.*
