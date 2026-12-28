# Resilience

**Concept.** An **external provider** — a company we call over the network —
fails, and what happens then is decided beforehand. **Our own infrastructure**
does not get that treatment: the database, the cache, the queue, the bus, the
storage and the functions are assumed to be there. Handling their failure in
code is forbidden (`ARC-RES-9`). `ARC-RES-1` to `ARC-RES-8` speak of external
providers only.

**Rules defined here:** `ARC-RES-1` · `ARC-RES-2` · `ARC-RES-3` · `ARC-RES-4`
· `ARC-RES-5` · `ARC-RES-6` · `ARC-RES-7` · `ARC-RES-8` · `ARC-RES-9` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-RES-1 | Every call to an external provider has a timeout. No operation may hang indefinitely. | constitutional | `gate:timeout-declared` |
| ARC-RES-2 | Retry only over potentially transient failure; a client error does not start working by being resent — except the two refusals that mean "not now": timeout (408) and rate limit (429). | constitutional | `manual` |
| ARC-RES-3 | Retry uses backoff with jitter and an attempt ceiling. | constitutional | `manual` |
| ARC-RES-4 | Retry requires idempotency (`ARC-IDM-7`). | constitutional | `manual` |
| ARC-RES-5 | Once attempts are exhausted, the item goes to a permanent-failure strategy — it never disappears. | constitutional | `manual` |
| ARC-RES-6 | A degraded provider does not cascade: it fails fast instead of consuming the caller's resources. | constitutional | `manual` |
| ARC-RES-7 | Degradation is decided per operation: what can serve without the provider, serves; what cannot, fails. | constitutional | `manual` |
| ARC-RES-8 | Timeout, retry and degradation are **expected and observable** failures, not silent exceptions. | constitutional | `manual` |
| ARC-RES-9 | No code handles a failure of the infrastructure we run — database, cache, queue, bus, storage, function: no catch, retry, fallback, timeout, health check or log for the day it is away. Its error is thrown as it is. | constitutional | `gate:no-infra-defense` |

## ARC-RES-9 · infrastructure is assumed to be there

```text
our infrastructure                     external provider
──────────────────                     ─────────────────
Postgres, DynamoDB                     payment gateway
Redis                                  messaging and e-mail provider
SQS, EventBridge, AppSync              identity provider
S3                                     translation, maps, carriers
Lambda, the container, the network     any other company's API
between them
```

"Redis is down", "Postgres refused the connection", "SQS answered an error",
"the Lambda died" are not cases of the product. They are never written in code,
in a spec, in a test, nor raised as an open question. The platform already owns
them: it restarts, redelivers, dead-letters and alarms, and that is
configuration, not code.

A fallback there costs more than the outage. It is code nobody exercises, and it
turns an outage into a wrong answer: a cache that is away reads as "no session",
a query that failed reads as "no such product".

What stays, because it is no infrastructure failure:

| It stays | Why |
|---|---|
| A unique or foreign key refusing a write | the business: the address is taken, the product is in use |
| A conditional write that lost, a stale record | two people acted at once |
| A missing object or row | a fact about the data |
| Idempotency of a consumer (`ARC-IDM-1`) | a queue that works delivers twice |
| The transaction, the outbox, the dead letter queue | mechanisms declared once, not handling written per operation |

So a `catch` around our own infrastructure names the business refusal it waits
for, and rethrows everything else.

## The composition

```text
circuit breaker    outermost — an open circuit does not even try
  retry            repeats while the failure looks transient
    timeout        innermost — budget per attempt
```

The order matters and it is counterintuitive. An outermost timeout would bound
the **entire sequence** of retries, which is almost never what you want: you
want each attempt to have its own budget.

## ARC-RES-2 · what counts as transient

```text
transient                              not transient
─────────                              ─────────────
network failure (no response)          invalid input              400, 422
timeout                  408, 504      unauthenticated            401
rate limit               429           unauthorized / denied      403
temporary unavailability 5xx           not found                  404
                                       business rule violated     409
```

Retrying a client error spends budget and latency to reach the same result. The
practical rule: if the failure is about **what was asked for**, do not retry; if
it is about **the attempt**, retry. 408 and 429 are the two 4xx about the
attempt: the request took too long, or came too often.

A screen waits for one person, so its budget is one more attempt, not a ladder:
a read retries once on a network failure, a 5xx, a 408 or a 429 — after the
`Retry-After` the answer named, and only when that wait is short; a longer one is
shown to the person instead of spent behind a spinner. A worker has no one
waiting and takes the full ladder of `ARC-RES-3`.

## ARC-RES-3 · why jitter

Without jitter, a fleet that failed together retries together — and hits the
recovering provider with the same spike that took it down.

```text
without jitter   ████        ████        ████     ← synchronized spikes
with jitter      ▁▂▃▁▂▃▁▂▃▁▂▃▁▂▃▁▂▃▁▂▃▁▂▃         ← distributed load
```

## ARC-RES-6 · why failing fast protects the caller

A slow provider is worse than a dead one: every call holds a connection and a
thread for the length of the timeout. Under volume, the caller exhausts its
resources and **stops serving too** — including the routes that have nothing to
do with that provider.

The breaker trades a slow exhaustion for an immediate error response. That is
why it is about protecting **the caller**, not the provider.

## ARC-RES-7 · degrading is a product decision

```text
listing without optional enrichment     serves degraded
charging without the gateway            fails — there is no degraded version
```

The one who decides is not the technical layer: it is whoever knows what the
user can do without. The law here is that the decision **exists and is written
down**, not what it was.

## What the system must assume

```text
external provider down      its timeout
its rate limit              its network failure
duplicate event             events out of order
```

None of these is an exception. The architecture has a declared answer for each
one, or it discovers the answer during an incident. Our own infrastructure is
not on this list, on purpose (`ARC-RES-9`).

## Never do

- Catch, retry, time out, degrade or log a failure of our own infrastructure.
- Ask what happens when Redis, Postgres, SQS or a Lambda is down, or write a test
  that simulates it.
- Call an external provider without a timeout.
- Retry a client error.
- Retry without an attempt ceiling.
- Retry a non-idempotent operation.
- Discard an item that exhausted its attempts.
- Let a slow provider consume the caller's pool.
- Treat a timeout as a bug instead of an expected, measured failure.
