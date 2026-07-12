# Expense Splitter, the Settlement Algorithm

This is the heart of the POC. Given everything everyone paid, figure out who owes
whom, with as few payments as possible, and make it balance to exactly zero. In
whole baisa, with no floats anywhere. All of it lives in
`server/services/settlement.go` as **pure functions** (no database, no HTTP),
which is exactly what makes it easy to test.

## Rule zero: money is whole baisa

`1.000 OMR = 1000` baisa. Every amount in the system is an `int64` of baisa. In
the database it's a `bigint`, in Go it's an `int64`, in JSON it's a plain number.
There is no `float64` anywhere near money. Why so strict? Floats can't even store
0.1 exactly, and their tiny errors add up. With whole numbers the math is exact,
and I can actually prove that the shares add up to the total.

Even the PDF prints money without floats:

```go
// omr renders integer baisa as OMR without any float math.
func omr(baisa int64) string {
	return fmt.Sprintf("%s%d.%03d OMR", sign, baisa/1000, baisa%1000)
}
```

Integer division for the OMR part, modulo for the 3-digit fraction. The same `/`
and `%` trick from my very first exercises, now guarding real money.

## Stage 1: fair shares, and where the leftover goes

`total / n` almost never divides evenly. The leftover baisa have to go somewhere,
and they have to go to the **same place every time**, so the same input always
produces the same plan:

```go
// fairShares splits total among n members. total/n is the base; the leftover
// (total % n) baisa each go to the first members in the caller's stable order,
// so the shares always sum exactly to total. Same input -> same output.
func fairShares(total int64, n int) []int64 {
	base := total / int64(n)
	rem := total % int64(n)
	shares := make([]int64, n)
	for i := range shares {
		shares[i] = base
		if int64(i) < rem {
			shares[i]++          // the first `rem` members carry one extra baisa
		}
	}
	return shares
}
```

Example: 1000 baisa across 3 members gives `334, 333, 333`. The rule is: the
first `r` members (in a stable order, sorted by user id) each carry exactly one
extra baisa. Nothing is ever created or lost. `TestFairShares` checks the exact
shares and that they always add up to the total.

## Weighted and subset splits (bonus #4)

An expense can be split among a **subset** of the group (fuel among the 4 people
in the car, not all 8) or by **weights** (the person alone in the single room owes
more of the lodging). `weightedShares` is the same idea, generalized:

```go
func weightedShares(total int64, weights []int64) []int64 {
	var totalWeight int64
	for _, w := range weights { totalWeight += w }

	shares := make([]int64, len(weights))
	var allocated int64
	for i, w := range weights {
		shares[i] = total * w / totalWeight    // whole-number division, rounds down
		allocated += shares[i]
	}
	rem := total - allocated                   // rounding down leaves a few baisa
	for i := 0; rem > 0 && i < len(shares); i++ {
		shares[i]++                            // hand them out, one each, in order
		rem--
	}
	return shares
}
```

Each person gets `total × weight / totalWeight` (rounded down), then the leftover
baisa get handed out one at a time in stable order. Two things are always true:
the shares add up exactly to the total, and
`weightedShares(t, [1,1,…,1])` equals `fairShares(t, n)`. An equal split is just
weights of all 1.

`buildFairShares` then puts it all together. Each expense carries its split
instruction (an empty user list means "equal across all members", otherwise only
the named users owe, scaled by their weights), and every member's total fair
share is the sum of their piece of every expense.

## Stage 2: the payment plan

After the fair shares, each member has a **net balance**: what they paid minus
their fair share. Negative means they owe money, positive means they should get
money back. Now build the list of transfers that brings everyone to zero:

```go
func computePlan(balances []types.MemberBalance) []types.Transfer {
	// 1. Split people into debtors (net < 0) and creditors (net > 0). Zeros drop out.
	// 2. Sort debtors biggest-debt-first, creditors biggest-credit-first
	//    (ties broken by user id, so the result is always the same).
	// 3. Two pointers:
	plan := []types.Transfer{}
	i, j := 0, 0
	for i < len(debtors) && j < len(creditors) {
		owe := -debtors[i].net
		credit := creditors[j].net
		amt := min(owe, credit)
		plan = append(plan, types.Transfer{From: debtors[i].user, To: creditors[j].user, Amount: amt})
		debtors[i].net += amt
		creditors[j].net -= amt
		if debtors[i].net == 0   { i++ }     // this debtor is done, move on
		if creditors[j].net == 0 { j++ }     // this creditor is repaid, move on
	}
	return plan
}
```

In words: the biggest debtor pays the biggest creditor as much as possible.
Whoever hits zero steps aside. Repeat until everyone is at zero.

### Why greedy, and what it guarantees

- Finding the true **minimum** number of payments is NP-hard (it boils down to
  the subset-sum problem), so chasing the perfect answer inside an API call is
  not realistic.
- The greedy approach still gives a strong promise: **every transfer finishes off
  at least one person**, so the plan has at most `n − 1` payments. Compare that
  to the naive "everyone pays everyone" which can be `n × (n−1)`.
- **Speed:** `O(n log n)` for the two sorts plus `O(n)` for the matching loop.
- **Same input, same plan, always.** The sorts break ties by user id, so
  recomputing from the same balances gives the identical plan. That matters for
  auditability.

### The reference case

The spec's own example, pinned by `TestComputePlanReferenceCase`. Shares are 60
each. Ahmed paid 100 (so +40), Omar paid 80 (+20), Mohammed paid 0 (−60):

```
mohammed -> ahmed : 40
mohammed -> omar  : 20
```

Two payments, and everything balances. `TestComputePlanReconciles` goes further:
for every case, including the **two-owed, two-owing** shape (`+30, +10, −25, −15`)
that the simple example hides, it replays the plan and checks that every person
lands on exactly zero and that money out equals money in.

```bash
make test-pkg PKG=./services RUN='TestFairShares|TestComputePlan'
```

![Settlement tests passing](../assets/screenshots/expense-splitter/settlement-tests.png)
*The settlement test run with the plan printed.*

## Where it all runs: closing the group

`POST /groups/:id/close` (`services/close.go`) is where the math meets the
database. One transaction, in this order:

```go
tx, _ := s.db.Begin(ctx)
defer tx.Rollback(ctx)
qtx := s.q.WithTx(tx)

status, _ := qtx.LockGroup(ctx, groupID)        // SELECT ... FOR UPDATE  ← the lock
if status != types.GroupOpen {                   // checked again UNDER the lock
	return nil, types.NewConflictError("group is not open")
}

members, _ := qtx.ListApprovedMembers(ctx, groupID)   // the divisor: REAL members
paidRows, _ := qtx.SumPaidByMember(ctx, groupID)      // per-member totals (SQL SUM)
catRows, _  := qtx.SumSpendByCategory(ctx, groupID)
allocRows, _ := qtx.ListExpenseAllocations(ctx, groupID)

fair := buildFairShares(memberIDs, allocationsFromRows(allocRows))
balances := ...                                  // net = paid - fair, per member
plan := computePlan(balances)                    // the pure algorithm

qtx.MarkGroupClosed(ctx, groupID)
runID, _ := qtx.CreateSettlementRun(ctx, ...snapshot as JSONB...)
for _, t := range plan {
	qtx.CreatePayment(ctx, ...)                  // one payment row per transfer, status=pending
}
tx.Commit(ctx)
```

Details that matter:

- **`expected_member_count` appears nowhere in this code.** The spec calls it a
  planning hint that must have zero effect on any calculation. Fair share divides
  by the count of real approved members at settlement time. And it really has no
  effect: nothing in the math ever reads it.
- **The snapshot is saved as JSONB** in `settlement_runs`: the total, the member
  count, spend per category, and every member's paid/fair/net at the moment of
  closing. The plan comes from frozen data, not from re-reading live tables
  later.
- **A plan with zero transfers settles immediately.** If everyone's net is
  already zero there's nothing to confirm, so the group jumps straight to
  `settled` at close.
- **The `FOR UPDATE` lock plus the re-check under it** is what makes two people
  closing at once safe, and the unique constraint on `settlement_runs.group_id`
  is the database-level backstop that makes a second settlement impossible. Both
  are explained in [page 07](07-concurrency-and-locking.md).

After the close, `GET /groups/:id/settlement` returns the plan with each
payment's status, plus a simple counter: `settled_count` out of `total_count`
("3 of 5 settled"). A partially settled group is a normal state, not an error.

![Settlement plan response](../assets/screenshots/expense-splitter/settlement-plan.png)
*`/groups/:id/settlement` showing the plan and "N of M settled".*
