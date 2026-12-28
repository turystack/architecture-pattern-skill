# Idempotency

**Concept.** Asynchronous delivery is *at-least-once*. Not because the platform
is bad, but because no sender can tell "it failed" from "it answered and the
answer was lost". A duplicate is not an edge case: it is the contract.

**Rules defined here:** `ARC-IDM-1` · `ARC-IDM-2` · `ARC-IDM-3` · `ARC-IDM-4`
· `ARC-IDM-5` · `ARC-IDM-6` · `ARC-IDM-7` — the law is the *Invariants* table
below; every ❌ item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-IDM-1 | Every asynchronous operation assumes duplicate delivery, and the event platform stops the duplicate — never a key or a unique constraint in a table of the product. The one row per notification of a `<domain>_webhook` table is not that: there the row is the notification (`ARC-DEL-10`). | constitutional | `test:duplicate-delivery` |
| ARC-IDM-2 | The deduplication key is stable and comes from the fact — built by the producer from what the action persisted — never generated on arrival nor at publish time. | constitutional | `manual` |
| ARC-IDM-3 | The handler is **commutative**: an old event arriving after a new one does not corrupt state. | constitutional | `test:out-of-order` |
| ARC-IDM-4 | The transition is a function of `(current state, event)`, never of arrival order. | constitutional | `manual` |
| ARC-IDM-5 | An event carries absolute state, never a delta. | constitutional | `manual` |
| ARC-IDM-6 | A repeatable request carries an idempotency key when repeating it produces an effect, and the platform's idempotency library remembers it — never a column or a unique constraint in a table of the product. A uniqueness that is a rule of the business is another thing, and stays a constraint. | constitutional | `manual` |
| ARC-IDM-7 | An operation with retry is idempotent; retry over one that is not duplicates the effect. | constitutional | `manual` |

## Idempotent is not commutative

They are two different properties, and covering only the first leaves half the
problem open.

```text
idempotent    the same event twice does not duplicate the effect
commutative   an old event after a new one does not corrupt the state
```

A queue with no ordering guarantee delivers both situations. `ARC-IDM-1` covers
the first; `ARC-IDM-3` and `ARC-IDM-4` cover the second.

## ARC-IDM-4 · reconcile, do not apply

```text
❌  if (event.name === 'OrderPaid') order.status = 'PAID'
        if OrderCancelled arrived first, the order goes back to paid

✅  order.status = resolveStatus(order, event)
        decides upgrade, downgrade or ignore
```

The wrong version is an implicit state machine that assumes ordering. The right
one is explicit about what to do when the current state is not the expected one.

## ARC-IDM-5 · absolute state

```text
❌  { balance: +100 }              reordered or duplicated, it corrupts
✅  { balance: 350, version: 7 }   reordered, the consumer discards the old one
```

A delta requires ordering and exactly-once — two guarantees the platform does
not give. Absolute state plus a version survives reordering without ordered
transport.

## ARC-IDM-2 · the key comes from the fact

```text
❌  key generated when the message arrived   redelivery generates another; deduplicates nothing
❌  key generated when the event was sent     a retried operation sends a second key for the same fact
✅  key derived from the business fact       the same fact, the same key
```

It is the difference between deduplicating and pretending to deduplicate.

The producer builds the key from the data the action persisted, choosing the
parts that make the fact unique in its context:

```text
create                    the id of the row created
update (repeatable)       row id + a per-row version that strictly increases on every write
                          (a change only to child rows still advances the root's version)
delete / archive          row id + the version the removal wrote (a literal only if never restored)
one-time transition       row id + the transition          (invoice + paid)
repeatable request        the id of the record the request created   (the code sent, not the user)
scheduled work            row id + the window the run covers         (subscription + period, warehouse + day)
external webhook          the id of the row that stored it; asked again: + its attempts
```

A random value or a clock read at send time is not a part: a retry changes it.
A timestamp is a version only when it is persisted with the precision it is
read back with and strictly increases per row; two writes inside the same tick
otherwise share one key, and the second fact is dropped as a duplicate. How
this stack builds it: `turystack-backend-pattern` › `EVT-7`.

## Who stops the repeat

| What repeats | Why it does | Who stops it |
|---|---|---|
| a request: a sale, a charge, something sent | the person taps twice, the network retries | the idempotency library, by the caller's key (`ARC-IDM-6`) |
| a provider's webhook | the provider resends by design | its own row: the route stores each notification once and publishes its event only when it stores (`ARC-DEL-10`) |
| an event | the queue redelivers by design | the event platform |
| a scheduled job | overlap and retry | the event platform, by the run |

### Never a key in the table

A unique constraint over a key looks like the cheapest answer, and it is not one.
It stops the second write and gives the caller no answer; each table solves it
its own way, with its own error; and a column that belongs to the transport stays
in the model of the product for good.

```text
❌  unique(organization_id, idempotency_key)   on the order
✅  unique(organization_id, order_number)      a rule: two orders never share one
✅  unique(invoice_id, attempt_number)         a rule: attempt 2 exists once
✅  unique(provider, provider_event_id)        on `<domain>_webhook`: one row per notification
```

The test is the question the constraint answers. "May two of these exist?" is the
business, and stays. "Did this arrive before?" is the transport, and leaves the
table.

A provider's webhook is the case that looks like the second question and is the
first. The row of `<domain>_webhook` **is** the notification (`ARC-DEL-10`), so
one row per notification is what the table means. The constraint lives there
only: never on the invoice, the payment or any table the effect reaches. The
consumer's own repeats are still stopped by the event platform.

**The library is not in the project yet.** It comes in with the work that needs
it. When that cannot be done now, the risk is written down as open — in the
delivery and in the docs — and no key in a table stands in for it.

## What ordering would cost

Strict ordering is possible — FIFO queue, partition by key — but it implies
**head-of-line blocking**: if message 2 depends on message 1, and 1 is failing,
2 waits. That is incompatible with `ARC-DEL-4`, which requires isolated per-item
failure.

You cannot have both. The platform's choice is **independent failure**, and this
section is its price.

### The ordered exception: a table's change stream

A DynamoDB stream is the partition-by-key case, chosen on purpose:

```text
delivery    at least once — a whole-invocation error or timeout, or a bisected
            retry, runs records again
order       per item key
retention   24 hours
failure     the first failed record stops the batch; the shard retries from it
```

With per-record failure reporting (`ReportBatchItemFailures`) the retry resumes
*from* the failed record: the records before it, already acknowledged, are not
replayed. Duplicates still come — from an invocation that errors or times out
as a whole, which runs the batch again, and from a bisected retry, which runs
part of it twice. Running the records after a failure would apply a newer
change of a key before an older one, so here order wins over `ARC-DEL-4` — for a bounded time: a few
attempts and a maximum record age, then the record leaves for an on-failure
queue and the shard moves on. Ordering does not remove duplicates; the handler
stays idempotent (`turystack-backend-pattern` › `DST-2`).

## Deduplication is the platform's default

Every consumer deduplicates its deliveries before running them: the key is the
consumer, the event's name and its `identifier` (a schedule's run, a stream
record's sequence), held in a store every instance shares, with a lease so a
crashed attempt is taken over and a time to live past every redelivery. A
consumer turns it off only by saying why, next to its code — off is a decision
a review reads, never a default. Nothing in the product repeats this work: not a
column, not a constraint, not a query before the write. It is what makes the outbox's at-least-once
(`ARC-CON-5`) run each effect once; it does not make a handler commutative
(`ARC-IDM-3`), which stays the handler's.

## Never do

- Assume an event arrives once.
- Generate the deduplication key when the message arrives.
- Write a handler that assumes arrival order.
- Publish a delta instead of state.
- Put retry over a non-idempotent operation.
- Treat a duplicate as an infrastructure bug instead of the contract.
- Stop a repeated request or message with a column, a unique constraint or a
  query over the product's table (`ARC-IDM-1`, `ARC-IDM-6`).
