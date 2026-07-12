# Expense Splitter, Concurrency and Locking

Bonus #3 in the spec, and honestly the part I learned the most from. What happens
when two things hit the database at the exact same time? Two admins finalize the
same payment together. An expense lands at the same instant the group closes. This
page is my locking strategy: which tool I used for which race, and why.

## The toolbox

Four different tools, each for a different shape of problem:

| Tool | What it does | Good for |
|---|---|---|
| `SELECT … FOR UPDATE` | Locks the row exclusively. Anyone else who wants it waits. | "Only one of these may run at a time" |
| `SELECT … FOR SHARE` | A shared lock. Friendly with other `FOR SHARE`, blocks `FOR UPDATE`. | "Many at once is fine, but not during the exclusive one" |
| A version column (optimistic locking) | No lock at all. The UPDATE says `WHERE version = X`; whoever comes second matches nothing. | Busy single-row updates where a retry is cheap |
| Unique constraints | The database physically refuses the second row. | The last line of defense, immune to app bugs |

## Race 1: two people close the group at once

`CloseGroup` must compute the settlement **exactly once**, over one consistent
snapshot.

```go
status, err := qtx.LockGroup(ctx, groupID)   // SELECT status ... FOR UPDATE
if status != types.GroupOpen {                // ← checked again UNDER the lock
	return nil, types.NewConflictError("group is not open")
}
```

The pattern is: **lock first, then check again**. Say two admins click close at
the same time:

1. Admin A gets the `FOR UPDATE` lock on the group row. Admin B has to wait.
2. A sees `open`, computes the settlement, marks the group `closed`, commits.
3. B finally gets the lock, reads the status again, sees `closed`, gets a 409.

Without that second check under the lock, B would carry on with the stale `open`
it read before it started waiting. That mistake even has a name (a TOCTOU bug:
time-of-check vs time-of-use), and the re-check is the cure.

## Race 2: an expense lands while the group is closing

The sneaky one. The settlement must include every expense that made it in before
the close, and nothing after. Nothing may slip through the crack.

Recording an expense takes a **`FOR SHARE`** lock on the group row:

```sql
-- LockGroupForExpense
SELECT status, (@occurred_on::date BETWEEN start_date::date AND end_date::date)::bool AS in_range
FROM groups WHERE id = @id::uuid
FOR SHARE;
```

Why `FOR SHARE` and not `FOR UPDATE`? Because of how the locks combine:

- `FOR SHARE` + `FOR SHARE`: **fine together**. Many members can record expenses
  at the same time. No traffic jam on the group row.
- `FOR SHARE` + `FOR UPDATE`: **conflict**. Recording an expense and closing the
  group can never overlap.

So while a close is running, new expenses wait at the group row. When the close
commits, they wake up, see the group is `closed`, and get a 409. And the other
way around: a close can't start while an expense insert still holds its shared
lock. The snapshot is airtight.

## Race 3: two admins finalize the same payment

Covered in detail on [page 06](06-payments-two-key-proofs.md). This one uses the
**version column**:

```sql
UPDATE payments
SET status = @status, version = version + 1, updated_at = now()
WHERE id = @id::uuid AND version = @version
RETURNING ...;
```

Both admins read version 3. The first UPDATE matches, bumps it to 4, wins. The
second matches **zero rows** and gets a 409 telling them the payment was
modified concurrently and to retry. Nobody waits on a lock, and
each payment moves through each step exactly once.

Why optimistic here but a real lock for closing? Closing does a lot of work while
it holds the lock (sums, the plan, many inserts), so making competitors wait
briefly is correct and simple. A payment step is one tiny UPDATE where the loser
retrying costs nothing. Different shapes, different tools.

## Race 4: handing over the admin role

"Exactly one group admin per group, at all times." The handoff demotes the current
admin and promotes the new one **inside one transaction**, demote first, under
this index:

```sql
CREATE UNIQUE INDEX one_group_admin_per_group ON memberships (group_id) WHERE role = 'group_admin';
```

The index makes two admins physically impossible (the promoting UPDATE would
violate it). The demote-first order keeps the transaction valid. And the
transaction makes the swap atomic, so nobody ever sees a moment with zero admins
either.

## Race 5: updating the group vs a close

This one needs no lock at all. Just a careful UPDATE:

```sql
UPDATE groups SET ... WHERE id = @id::uuid AND status = 'open' RETURNING ...;
```

If a close happened between the admin loading the group and saving their edit,
the `status = 'open'` condition matches zero rows and the caller gets a 409. A
lost-update guard in one line of SQL.

## The backstop: constraints beat bugs

Even if every guard above somehow regressed, the schema still holds the line:

```sql
-- a second settlement for the same group is a constraint violation
group_id uuid NOT NULL UNIQUE REFERENCES groups (id)   -- on settlement_runs
```

Plus `one_global_admin`, `one_group_admin_per_group`, and
`one_current_proof_per_payment`. The four rules that must never break are all
enforced by Postgres itself, where no race can beat them. Defense in depth: the
locks make the behavior correct, and the constraints make corruption impossible.

## The whole strategy in one table

| Operation | Tool | The race it kills |
|---|---|---|
| Close group | tx + `FOR UPDATE` + re-check under the lock | settling twice |
| Record/update expense | tx + `FOR SHARE` on the group | an expense slipping past the close |
| Payment step | the `version` check | finalizing twice |
| Admin handoff | demote then promote in one tx + the unique index | two admins (or zero) existing |
| Group update | `UPDATE … WHERE status='open'` + RETURNING | losing an update to a close |
| All of the above failing | UNIQUE constraints | corruption, full stop |

My takeaway: there is no single "locking" answer. You pick per operation, based on
how long the critical part takes, how busy the row is, and whether a retry is
acceptable. And you always keep a constraint underneath as the final word.
