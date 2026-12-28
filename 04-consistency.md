# Consistency

**Concept.** Every write answers one question: **what has to be true at the
same time?** The answer picks the mechanism. Not choosing is choosing the worst
option by default — a partial effect nobody detects.

**Rules defined here:** `ARC-CON-1` · `ARC-CON-2` · `ARC-CON-3` · `ARC-CON-4`
· `ARC-CON-5` · `ARC-CON-7` · `ARC-CON-8` · `ARC-CON-9` · `ARC-CON-10` ·
`ARC-CON-11` · `ARC-CON-12` · `ARC-CON-13` — the law is the *Invariants* table below; every ❌ item cites the
id it violates.

**Retired ids:** `ARC-CON-6` — retired, not renumbered. A review or commit
citing one points at a rule that no longer exists; the number is never reused.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-CON-1 | Every write operation declares its strategy: transaction, compensation or event. | constitutional | `manual` |
| ARC-CON-2 | A transaction is the size of the atomicity required, never larger. | constitutional | `manual` |
| ARC-CON-3 | A transaction is never left open across an external call. | constitutional | `grit:no-external-call-in-tx` |
| ARC-CON-4 | A transaction is not a concurrency tool: for concurrency, use a constraint, a lock or an atomic operation. | constitutional | `manual` |
| ARC-CON-5 | An event leaves only after the write commits: published inside the transaction, it is recorded in that same transaction as the write it announces (the outbox) and delivered after the commit — at least once, deduplicated by every consumer, so its effect runs once. No side effect leaves the transaction any other way: a direct send that bypasses the outbox — a bus, queue or topic client, an e-mail, an HTTP call — is the violation. | constitutional | `grit:no-publish-in-tx` |
| ARC-CON-7 | Each operation's consistency level is an explicit decision; not everything has to be immediate. | constitutional | `manual` |
| ARC-CON-8 | Write concurrency is handled explicitly: no operation assumes it runs alone. | constitutional | `manual` |
| ARC-CON-9 | A read replica is derived, never authoritative: every write declares which reads it invalidates. | constitutional | `gate:mutation-invalidates` |
| ARC-CON-10 | A write applied before confirmation declares its rollback and reconciles with the authoritative response. | constitutional | `grit:optimistic-write-shape` |
| ARC-CON-11 | A write whose effect reaches other entities declares its blast radius; the impacted set comes from the authority as a read, before the decision to confirm. Every action states the decision — the radius is read, or there is none — and absence is not a decision: an action on one record and an action on a whole collection alike; a state transition written as an update is `manual`. | constitutional | `gate:action-impact` · `manual` |
| ARC-CON-12 | State shared between processes — a lock, a cache, a counter — is answered first where the data lives: a race in the database, a limit of the business in the domain, raw volume at the edge, a slow read by its index and then by a stored read model. When none of them answers, the platform's library does, on the store the project already runs, in a table of its own that no other library reads. A store added beside that one, such as Redis, is never a default: a person approves it and the project's decisions record why. Stopping a repeated request or message is not in this law (`ARC-IDM-1`, `ARC-IDM-6`). | constitutional | `manual` |
| ARC-CON-13 | A reaction is asynchronous — an event and a consumer — only for one of three reasons: another module reacts to the fact; the effect is external, slow or retried, and the person who asked does not wait on it; or one fact fans out to a batch. Everything else runs synchronously, inside the operation: a result the answer depends on, a step of the same module, what the person expects done when the answer arrives. | constitutional | `manual` |

## Choosing the mechanism

```text
one write
└── plain operation

several writes to the same store
└── transaction

two or more undoable effects, at least one outside the store
└── explicit compensation (saga)

store + irreversible, asynchronous or retried external effect
└── persist state → publish event → idempotent handler runs the effect

store + event other components react to
└── write + outbox row in one transaction → commit → send (ARC-CON-5);
    a crash after the commit leaves the row to the relay: at least once,
    and the consumer's deduplication makes the effect run once
```

## ARC-CON-13 · synchronous unless a reason says otherwise

An event and its consumer buy decoupling and retries, and they cost a second
delivery, a second failure mode, a delay the person can see and a test that has
to wait. So asynchrony is chosen for a reason, and there are three:

| Reason | Example | Why the event pays |
|---|---|---|
| Another module reacts to the fact | an organization is deleted; stores, orders and the catalogue each take their rows out of operation | the module that acted does not know, and must not know, who reacts (`ARC-LAY-4`) |
| An external effect that is slow or retried, and the person does not wait on it | the e-mail of an invitation, a translation, a search index | a provider that is down delays the effect, never the answer; the retry and the dead letter are the platform's |
| One fact fans out to a batch | a routine finds 300 shipments to warn about; one work message per shipment | each item fails and retries alone (`ARC-DEL-3`, `ARC-DEL-4`) |

Everything else is synchronous, in the operation itself:

| Synchronous because | Example |
|---|---|
| The answer depends on the result | the provider's customer record a payment needs — created on first need, idempotently (a fixed key the provider honours), in the use-case that needs it; never a chain `organization_created → buyer_created → create the customer` with a routine that retries it |
| It is a step of the same module | the default workspace of a new organization: an orchestrator in one transaction, not a consumer of `organization_created` |
| The person expects it done when the answer arrives | the seat counted when the member is added; the stock taken when the order is placed |

An event is still published for every write, consumed or not: who needs
the fact later already has it. This law decides only whether the **work**
waits for a consumer. A chain of events inside one module, or a consumer whose
effect the same request then reads back, is asynchrony with none of the three
reasons — the delay and the second failure mode, for nothing.

## ARC-CON-5 · the outbox: at least once, effectively once

Sending inside the transaction would announce a write that may still roll
back; sending after the commit alone loses the event when the process dies
between the commit and the send. The outbox closes both: the event is a row
written in the same transaction as the write — it exists exactly when the
write does — and a relay resends any row the send after the commit missed.

```text
BEGIN → write → outbox row → COMMIT → send → mark sent      the usual path
                                     ✗ crash               the relay resends it
```

The price is the duplicate: a send that reached the bus but was not marked,
a relay and a slow send racing. Every consumer deduplicates by the event's
name and its `identifier`, which comes from the fact (`ARC-IDM-2`), so a
duplicate delivery runs the effect once — as long as the event carries that
`identifier`, and short of a consumer crashing between its effect and the
record of it (an effect written as absolute state lands on the same result,
`ARC-IDM-5`). No list of
"critical" events: every event published inside a transaction takes this
path, and no project code chooses it; one published outside a transaction is
sent at once, and a crash before the send still loses it.

So publishing through the event publisher inside a transaction is the
pattern, not the violation. The violation is the send that goes around the
outbox from inside the transaction — a raw bus, queue or topic client, an
in-process emitter, an e-mail delivered inline, an HTTP call: it leaves at
once, a rollback leaves its effect done for a write that does not exist, and a
retry does it again. The gate (`grit:no-publish-in-tx`) flags those transports
inside a transaction and never the publisher's own publish.

## ARC-CON-3 · why never hold a transaction across external I/O

A transaction holds a connection and, depending on the isolation level, rows. An
external call can take seconds or hang. Adding the two turns a third party's
slowness into pool exhaustion — the failure spreads to operations that have
nothing to do with that integration.

```text
❌  BEGIN → charge gateway (2s) → UPDATE → COMMIT
✅  BEGIN → UPDATE → COMMIT → charge gateway
    or:  persist intent → event → handler charges
    or:  provider first, when it owns the state → BEGIN → UPDATE + event → COMMIT
         (a write that fails there is completed by a repeat, never undone)
```

## ARC-CON-4 · a transaction does not solve a race

A transaction guarantees **atomicity**, not exclusion. Two transactions reading
and writing the same row can both succeed with one overwriting the other — the
*lost update*.

```text
database constraint         when the rule is expressible as uniqueness
row lock                    when the rule reads rows that exist — lock them before
                            reading (SELECT … FOR UPDATE), inside the transaction
transaction advisory lock   when the rule counts rows and there is no row to lock
                            ("at most N per organization"): one lock keyed by
                            (tenant, rule), taken inside the transaction
atomic operation            when it is a simple increment/decrement
distributed lock            only when the contended thing lives outside the
                            database (ARC-CON-12)
```

The first four live in the store that holds the data, so they end with the
transaction: a commit or a rollback releases them, and a counter taken under a
row lock comes back on rollback. A lock kept in another store has its own
lifetime — a TTL that can expire while the transaction is still open, or a hold
that outlives a write that rolled back — so it is the weaker answer whenever the
data is in the database.

Work that can outlast that lifetime renews the lock between its steps, and stops
when the renewal is refused: from there on someone else may hold it.

Choosing to "raise the isolation level" almost always trades a race for
deadlocks and lower throughput. Treat the concurrency, not the symptom.

## ARC-CON-12 · shared state, from where the data lives outwards

A lock, a cache or a counter kept apart from the data is a second place where a
fact can disagree with the database. Before one, the plan answers these
questions, in order:

```text
1. Is the state already in the database?
   a counter, a stock, a balance, a sequence → lock the row inside the transaction
   that writes it; a rule counting rows with no row to lock → a transaction
   advisory lock on (tenant, rule). Both release on commit or rollback.
2. Is it a limit?
   a business limit (codes per hour, invites per day) → a rule of the domain over
   its own rows; raw volume → the edge (reverse proxy, API gateway, WAF).
   A shared counter only when the API runs on several instances AND the limit is
   per user and invisible to the edge.
3. Is it a cache?
   the index → then a stored read model a job refreshes → then an in-process memo
   when the API is one process. A shared cache only when several processes must
   see the same value and a miss is expensive.
4. None of them answered?
   the platform's library for it, on the shared store the project already runs,
   each library in a table of its own: a cache, a lock, a counter and the keys
   of the requests never share one, nor use the one the events have.
5. Is that store measured as not enough?
   another one (Redis) is more infrastructure to run, secure, monitor and pay
   for: a person approves it, and the project's decisions record the case.
```

A repeated request or delivery is not on the list. It has one answer, always the
same, and it is not a key in the product's table: the event platform stops a
message (`ARC-IDM-1`), the idempotency library a request (`ARC-IDM-6`).

A scheduled job that must not overlap (`ARC-DEL-7`) is the same question, and
the database answers it in one of three ways, chosen by what the run does:

```text
the whole run fits one transaction with no external call
└── a transaction advisory lock taken with a try first; false → skip the round.
    It ends with the transaction, so it survives a connection pooler.

the run calls a provider, sends a message, or is the size of a batch
├── a lease row: one short transaction of its own claims it
│   (locked_until < now → locked_until = now + lease), the run works outside
│   any transaction, and releases it at the end; a crashed run's lease expires
└── or item by item: each item claimed in its own short transaction
    (FOR UPDATE SKIP LOCKED), its effect keyed per item, so two runs share the
    work instead of excluding each other
```

Holding a transaction open for the whole run to keep a transactional lock is
not one of them: it holds a connection across the external call (`ARC-CON-3`)
and grows the transaction to the batch (`ARC-CON-2`).

## ARC-CON-7 · strong vs eventual

```text
strong                             eventual
──────                             ────────
balance, charge                    search index
critical entity state              dashboard and metric
identifier uniqueness              notification
                                   projection and report
```

The decision has two ends: the backend chooses, but the **frontend needs to
know**. A screen that assumes an immediately consistent read over eventual data
shows the wrong state and blames the user. That is why this law lives here and
not in the backend skill.

## ARC-CON-9 · the other end of the write

Whoever writes tends to look only as far as the commit. But the write leaves a
trace in every replica that has already read that data — query cache on the
client, read model, search index, materialized counter. Each of those is
**derived**: correct while nobody wrote, stale from the commit onward.

```text
committed write
├── which reads just went stale?
│   └── declared along with the write, not discovered by the user
└── who invalidates them, and when?
    └── explicit invalidation, TTL, or event — never "it will refresh itself"
```

When one write makes many entries stale, each entry carries the name they share
since it was written, and the write drops that name. Searching the store for the
keys that look alike reads all of it, and misses the one nobody remembered.

The law does not require immediate invalidation. It requires the answer to be
**written down somewhere**. "The screen updates on the next refresh" is a
legitimate decision; not having thought about it is not.

The symmetric case holds too: a replica is not an authority. A business decision
is never made on a cached value — you read the source.

## ARC-CON-10 · an optimistic write is a transaction without a database

Applying the effect before confirmation is a latency bet: success is assumed so
the user does not wait. Every bet needs a plan for when it loses.

```text
1. snapshot of the current state   ← without it there is no rollback
2. apply the effect locally
3. fire the authoritative write
   ├── success → reconcile with the response (the server may have adjusted it)
   └── failure → restore the snapshot AND show the error (ARC-ERR-7)
```

The two classic mistakes: restoring without saying so — the value "goes back on
its own" and the user never learns the action failed; and not reconciling — the
optimistic value stays on screen as truth, even when the server stored something
else.

Without the three steps declared, the optimistic write is not allowed. The safe
path — wait for the confirmation and invalidate (`ARC-CON-9`) — is always valid.

## ARC-CON-11 · the blast radius of a write

`ARC-CON-9` asks which **reads** a write invalidates. `ARC-CON-11` asks the
harder question: which **entities** it changes besides the one named in the
request.

```text
delete a user            → their sessions die, their tickets are orphaned,
                           the team they alone administer loses its admin
deactivate a plan        → every subscription on it stops renewing
remove a role            → the 14 people holding it lose 3 capabilities
archive an organization  → its projects, invites and integrations go with it
```

Every line above is an effect the person clicking cannot see from where they
stand. A destructive write that reaches other entities is therefore **not
confirmable on a name alone**: the confirmation has to state what else it takes
with it, and it has to state it before the decision, not in a toast afterwards.

The impacted set is a **read of the authority**, published in the same contract
as everything else (`ARC-CTR-1`):

```text
❌  the consumer counts what it happens to have in memory
    lists the 10 loaded rows, hides the other 4,300
    and misses entirely the effects it never fetched

✅  the authority answers "what does this write reach?"
    counts + samples + the categories affected, one read
    the consumer renders what it received
```

The consumer counting is not a shortcut, it is a **second implementation of the
cascade** — and the copy diverges the first time a new relation is added on the
backend, silently, in the direction of under-reporting.

Two properties keep the preview honest:

```text
non-binding   the preview is a snapshot; the authoritative write re-evaluates
              the cascade at execution time
not a lock    reading the radius does not freeze the entities in it
```

Between the preview and the confirm, the world moves: rows are added, others
disappear. The preview exists to make the decision **informed**, not to make it
atomic — the write is what decides, and it decides on the state it finds. When a
divergence between the two matters to the product (a count that would change the
decision), the write says so with a rule error (`ARC-ERR-4`), it does not paper
over it.

An irreversible write with a radius nobody measured is how a single click erases
what nobody knew was attached.

### Worked example · archiving an organization

**1. The authority answers what the write reaches.** The impacted set is a read
of a real relationship — the things that depend on this one — not an invented
"preview" resource. It is a singleton sub-resource of the item, one read for
every action the item offers, keyed by the action; the action itself stays what
it was (a custom method, or the delete):

```text
action    POST   /organizations/{organization_id}:archive
read      GET    /organizations/{organization_id}/impact?action=archive
          200 — always, a blocked action included
          the permission of the action it previews, not the resource's read

{
  action: 'archive',
  reversible: false,
  notice: null,
  impacted: [
    { kind: 'project',     count: 34,  sample: [{ id: 'prj_1', label: 'Atlas' },
                                                { id: 'prj_2', label: 'Beacon' }] },
    { kind: 'member',      count: 128, sample: [{ id: 'usr_9', label: 'ana@…' }] },
    { kind: 'integration', count: 3,   sample: [{ id: 'int_1', label: 'Stripe' }] },
    { kind: 'invite',      count: 12,  sample: [] }
  ],
  blocking: [
    { code: 'billing.open_invoice', count: 1 }
  ]
}
```

It answers with counts first, samples second, because the consumer needs the
magnitude before it needs the names. `count` is the true total and `sample` is
at most twenty records with an `id` and a `label` the reader recognises — never
the whole set, never a page of it. `notice` is the one alert line for an action
that reaches nothing else and still deserves a sentence ("the subscription stops
renewing at the end of the period"). `blocking[].code` is a catalogue code
(`ARC-ERR-1`): the same code the write throws when it refuses, so the consumer
translates it like any other error.

The decision comes before the shape. Every action states one of two answers in
the contract: its radius **is read** (it reaches more than its target, or it
cannot be undone), or it **has none** (it reaches nothing but its target and is
confirmed on its name). An action with neither answer is refused — an action
nobody asked about and an action someone decided reaches nothing would look the
same, and only one of them is a decision. That holds for a write on a whole
collection too (`POST /orders:bulk-cancel`, `DELETE /orders`), whose radius is
read from `GET /orders/impact?action=<verb>`. What the contract can recognise
by shape is an action — a custom method or a delete; a state transition written
as an update (`PATCH /orders/{order_id}` that cancels) is not, so it stays a
review finding until it becomes the custom method it is.

Two fields carry most of the value. `reversible` decides whether the
confirmation is a normal one or an acknowledged one — the person ticks that the
write cannot be undone before the confirm is offered. `blocking` is what turns a scary
dialog into a useful one: something in the radius says the write must not
happen at all, and the user learns it **before** committing to the decision,
not from a `409` afterwards.

**2. The confirmation renders what it received, and nothing it inferred.**

```text
Archive Atlas Group?

This also archives          34 projects · 128 members · 3 integrations
                            12 pending invites are cancelled

Blocked                     1 open invoice must be settled first

[ Cancel ]                  [ Archive ]  ← inert while `blocking` is non-empty,
                                            with the reason attached (ARC-ERR-9)
```

The counts are the authority's, verbatim. The consumer never sums what it has
in memory (`ARC-CON-11`), never hides a category because the sample came back
empty, and never renders the button as absent — inside a confirmation the person
already opened, the blocker is the answer.

**3. The write re-evaluates at execution time.** The preview was a snapshot
(`non-binding`), so the operation counts again inside its own consistency
boundary and decides on what it finds. If the difference matters to the
decision, it refuses with a rule error rather than silently doing more than the
user agreed to:

```text
preview said 34 projects  →  write finds 34  →  proceed
preview said 34 projects  →  write finds 41  →  rule error: the radius grew
                                                 (ARC-ERR-4), user decides again
preview said 34 projects  →  write finds 30  →  proceed; shrinking is safe
```

Growth needs a new decision because the user consented to a smaller blast.
Shrinking does not, because everything they agreed to destroy is still a
superset of what will be destroyed.

## Never do

- Writing to two tables without declaring whether they have to be atomic.
- Opening a transaction and calling an external API inside it.
- Raising the isolation level to "solve" a race.
- A distributed lock, a shared cache or a shared counter for what the database,
  the domain or the edge already answers (`ARC-CON-12`).
- Adding a second shared store, such as Redis, with no decision that approves
  it (`ARC-CON-12`).
- Sending an event, a message or an e-mail from inside a transaction around
  the outbox (`ARC-CON-5`).
- Assuming the operation runs once and alone.
- Moving work to an event and a consumer when no other module reacts, nothing
  external is slow or retried, and nothing fans out — a step of the same module
  or a result the answer needs (`ARC-CON-13`).
- Treating everything as strongly consistent for lack of a decision.
- Writing without saying which derived reads went stale.
- Deciding a business rule on a replica value instead of the source.
- Applying an optimistic effect with no snapshot, no reconciliation, or
  reverting in silence.
- Confirming a write that cascades without stating what it reaches.
- Computing the impacted set in the consumer instead of reading it from the
  authority.
- Treating the impact preview as a lock, or as a promise the write will honor
  unchanged.
- An action that states no impact decision, or an impact read per action
  (`cancel-impact`) instead of one read keyed by the action (`ARC-CON-11`).
