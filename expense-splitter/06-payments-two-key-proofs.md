# Expense Splitter, Payments: the Two-Key Flow and Proofs

This is the trust core of the POC. No money moves through the system, so trust has
to come from **evidence plus people confirming**: the debtor uploads proof, the
creditor says "yes, I got it", and an admin finalizes. Only then is a payment
`settled`. And the tests actually prove there is no shortcut around it.

## The state machine

Every payment from the settlement plan starts as `pending` and moves like this:

```
                submit proof                confirm                    finalize
  pending ────────────────▶ proof_submitted ────────▶ creditor_confirmed ────────▶ settled
     ▲       (debtor)            │  ▲       (creditor)         │        (admin)      (final)
     │                   dispute │  │ re-submit                │ reject
     │                (creditor) ▼  │ (debtor)        (admin)  ▼
     └─────────────────────── disputed ◀───────────────────────┘
```

- **Two keys.** Reaching `settled` needs the **creditor's** confirmation AND an
  **admin's** finalize. One of them alone is never enough.
- **Disputes go back to the debtor.** A `disputed` payment can only be fixed by
  submitting new proof and running both keys again.
- **`settled` is final.** For everyone, including the global admin.
- **The global admin override** is the one allowed exception: they can finalize
  or reject any payment that isn't settled yet, at any step. And that is *all*
  they can do.

## One pure function makes every decision

Every state change goes through `validatePaymentTransition` in
`services/payments.go`. One function, no database, no HTTP:

```go
func validatePaymentTransition(action paymentAction, actor paymentActor, status types.PaymentStatus) (types.PaymentStatus, types.APIError) {
	if status == types.PaymentSettled {
		return "", types.NewConflictError("payment is already settled")   // final, for everyone
	}

	switch action {
	case actionSubmitProof:
		if !actor.IsDebtor {
			return "", types.NewForbiddenError("only the debtor may submit proof")
		}
		if status != types.PaymentPending && status != types.PaymentDisputed {
			return "", types.NewConflictError("proof can only be submitted for a pending or disputed payment")
		}
		return types.PaymentProofSubmitted, nil

	case actionConfirm:      // the creditor's key
		if !actor.IsCreditor { ... }
		if status != types.PaymentProofSubmitted { ... }
		return types.PaymentCreditorConfirmed, nil

	case actionFinalize:     // the admin's key
		if actor.IsDebtor {
			return "", types.NewForbiddenError("a debtor cannot settle their own payment")
		}
		if !actor.IsGroupAdmin && !actor.IsGlobalAdmin { ... }
		if actor.IsGlobalAdmin {
			return types.PaymentSettled, nil          // the allowed override
		}
		if status != types.PaymentCreditorConfirmed { ... }
		return types.PaymentSettled, nil
	...
	}
}
```

**The whole anti-cheating idea lives in the ORDER of the checks in finalize.** The
"are you the debtor?" ban comes *before* any admin power is even considered. So a
debtor who also happens to be the group admin still can't push their own payment
through. No combination of roles sneaks past.

The actor is just four booleans, worked out per request:

```go
actor := paymentActor{
	IsDebtor:      p.FromUserID == caller.UserID,
	IsCreditor:    p.ToUserID == caller.UserID,
	IsGroupAdmin:  ...,   // an approved group_admin membership in this payment's group
	IsGlobalAdmin: caller.IsGlobalAdmin,
}
```

## The engine: each step happens exactly once

All five endpoints (`/proof`, `/confirm`, `/dispute`, `/finalize`, `/reject`)
share one engine, `transitionPayment`, which does the whole step in a single
transaction:

```go
p, _ := qtx.GetPayment(ctx, paymentID)              // includes p.Version
newStatus, apiErr := validatePaymentTransition(action, actor, p.Status)

if sideEffect != nil {                              // e.g. saving the proof row
	sideEffect(qtx, p)
}

row, err := qtx.TransitionPayment(ctx, repo.TransitionPaymentParams{
	Status: newStatus, ID: paymentID, Version: p.Version,
})
if errors.Is(err, pgx.ErrNoRows) {
	return nil, types.NewConflictError("payment was modified concurrently — retry")
}
```

The UPDATE is guarded by a version number:

```sql
UPDATE payments
SET status = @status, version = version + 1, updated_at = now()
WHERE id = @id::uuid AND version = @version        -- ← the optimistic lock
RETURNING ...;
```

Picture two admins clicking finalize at the same moment. Both read version 3. The
first UPDATE matches and bumps it to 4. The second one matches **zero rows** and
gets a 409. Every payment moves through each step exactly once, and nobody ever
waits on a lock. (More on this pattern in [page 07](07-concurrency-and-locking.md).)

After a successful step, still in the same transaction, the engine also:

- writes the **audit entry** (old status, new status, who did it, what the action
  was called; when the global admin acts from a state a group admin couldn't, the
  action name gets an `.override` suffix, so overrides are always visible), and
- if the payment just settled, counts the remaining unsettled payments. At zero,
  the whole group flips to `settled` (fully settled, read-only), with its own
  audit entry.

## Proofs: text notes and checked images

The debtor's proof (`POST /payments/:id/proof`) comes in two forms, and both go
through the exact same state machine step:

### A text note

A JSON body like `{"note": "paid 40 cash on day 3"}`. Stored along with a sha256
hash of the note and its size in bytes.

### An image, checked by its real bytes (bonus #2)

A multipart form with an `image` file field. The handler caps the size at **5
MiB** (it checks the declared size AND reads through a limited reader, belt and
braces), then the service checks what the file actually is:

```go
// sniffImage checks that data really is an image by its magic bytes.
// A renamed file fails no matter what its extension or headers claim.
func sniffImage(data []byte) (string, bool) {
	ct := http.DetectContentType(data)     // looks at the first bytes
	switch ct {
	case "image/jpeg", "image/png", "image/gif", "image/webp":
		return ct, true
	}
	return ct, false
}
```

`http.DetectContentType` reads the **first bytes of the file**. Every real file
format starts with a known signature (the "magic bytes"). So an `.exe` renamed to
`receipt.jpg` gets detected as an executable and rejected, and the error message
even names what the file really was. The file name and the Content-Type the
client claims are never trusted.

### Where things are stored: bytes in MinIO, facts in Postgres

```go
sum := sha256.Sum256(data)
hash := hex.EncodeToString(sum[:])
key := fmt.Sprintf("proofs/%s/%s", paymentID, hash)

s.store.Put(ctx, key, data, contentType)        // the bytes go to MinIO
qtx.CreateProof(ctx, repo.CreateProofParams{     // the facts go to Postgres
	PaymentID: paymentID, ProofType: types.ProofImage,
	Sha256: &hash, ByteSize: &size, StorageKey: &key,
})
```

- **MinIO** is S3-style object storage running as its own container. My little
  `storage.Client` wrapper connects lazily and creates the `proofs` bucket on
  first use if it's missing.
- The database keeps only the **facts plus the sha256 hash**. If someone swaps
  the file in storage, its hash won't match the recorded one, so tampering is
  detectable. The object key itself even contains the hash.
- Submitting new proof (after a dispute) marks the old row as not current and
  inserts a new one. The `one_current_proof_per_payment` index guarantees a
  single current proof, and the older ones stay as history.

### Getting proofs back (req #18)

- `GET /payments/:id/proof` returns the facts: type, sha256, byte size (the
  spec's "image size"), the note, the timestamp.
- `GET /payments/:id/proof/image` streams back the actual image bytes. If the
  current proof is a text note, this returns a **409** ("the proof is a text
  note, not an image"), not an empty file.
- Who is allowed to look: the debtor, the creditor, that group's admin, or the
  global admin. Checked by `requireProofViewer`.

## The tamper test suite (bonus #1)

`services/tamper_test.go` is my favorite part of the project. Instead of testing
a few happy paths, it walks the **entire space**: every role combination times
every action times every status, all against the pure
`validatePaymentTransition`:

```go
// allActorCombos: every (debtor, creditor, groupAdmin) combination, except
// debtor+creditor together (impossible: from_user <> to_user is a DB CHECK).
```

The three claims from the spec, each pinned by its own test:

1. **`TestTamperClaim1DebtorCannotSelfSettle`**: for every combo where the caller
   is the debtor, every action from every status, none reaches `settled`.
   Including the debtor who is also the group admin.
2. **`TestTamperClaim2TwoKeysRequired`**: across the whole space, the *only* way
   to reach `settled` is an admin finalizing from `creditor_confirmed`, and the
   *only* way to reach `creditor_confirmed` is the creditor confirming from
   `proof_submitted`. Both keys, in order, no exceptions.
3. **`TestTamperClaim3DisputedNeverSettled`**: nothing a normal actor does can
   take `disputed` straight to `settled`. The only way out is the debtor
   submitting new proof.

And the exception is fenced in too. **`TestTamperGlobalOverrideIsBounded`**: the
global admin can finalize or reject any non-settled payment, and can do *nothing
else*. They don't get the debtor's or creditor's keys, and `settled` stays final
even for them. If a future change accidentally widens the override, this test
goes red.

```bash
make test-pkg PKG=./services RUN='TestTamper'
```

![Tamper suite passing](../assets/screenshots/expense-splitter/tamper-tests.png)
*The tamper test run output.*
