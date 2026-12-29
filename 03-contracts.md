# Contracts

**Concept.** A contract is the canonical definition of a data shape. There is
one, and everything else derives from it. Every time someone rewrites a type by
hand, they create a second truth that will diverge — the only question is when.

**Rules defined here:** `ARC-CTR-1` · `ARC-CTR-2` · `ARC-CTR-3` · `ARC-CTR-4`
· `ARC-CTR-5` · `ARC-CTR-6` · `ARC-CTR-7` · `ARC-CTR-8` · `ARC-CTR-9` ·
`ARC-CTR-10` · `ARC-CTR-11` · `ARC-CTR-12` · `ARC-CTR-13` · `ARC-CTR-14` · `ARC-CTR-15` — the law is the *Invariants* table below; every ❌
item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-CTR-1 | A contract is declared once; downstream types derive by inference or projection. | constitutional | `gate:sdk-shadow` |
| ARC-CTR-2 | A relationship is imported from the owning module; never redeclared in the consumer. | constitutional | `manual` |
| ARC-CTR-3 | A module exposes an **Identity** — key and identifying fields — to be referenced by others. Never the whole entity. | constitutional | `manual` |
| ARC-CTR-4 | A generated artifact is immutable: never edited by hand. | constitutional | `gate:generated-untouched` |
| ARC-CTR-5 | A symbol missing from the generated contract is a contract blocker, not a license for provisional access outside it. | constitutional | `manual` |
| ARC-CTR-6 | A contract-breaking change ships in a way that is compatible with the rollout: both versions coexist while a consumer remains. | constitutional | `gate:contract-delta` |
| ARC-CTR-7 | Data that comes from the contract stays derived from its source; it is never copied into local state that starts living on its own. | constitutional | `grit:no-server-state-copy` |
| ARC-CTR-9 | The wire contract has two edges and one assembly: each module holds its entity schemas; the API holds each route — its request and response, picked from the entities, and its mocks — in the `<name>.controller.contract.ts` beside the controller that serves it, and assembles them in `apps/api/src/contract/contract.ts`, which writes `apps/api/openapi/<audience>.json`. A module imports nothing from the API. A frontend imports neither a module's package nor any file of the API, and it reaches the API only through the SDK generated from that document and its configured client, in the app and in the workspace packages it depends on. One exception: `packages/oauth-clients` runs the OAuth flow, so its raw calls to `/api/v1/auth` pass. | constitutional | `gate:contract-client-boundary` |
| ARC-CTR-10 | A response is composed by choosing an entity's fields (`.pick()`), never by removing them (`.omit()`) or publishing the whole entity, and never names a field the API strips from every response. A field crosses the wire because someone chose it, and the route enforces it at runtime: what the schema does not name does not leave. | constitutional | `gate:contract-response-pick` |
| ARC-CTR-11 | The real API equals its contract, on what the OpenAPI can show. The E2E setup compares, before any case runs, per operation at `/api/v{version}/{audience}`: that it exists, path and query parameters (name, required, schema), required header names, request media types and body schema, success status and response schema. Every route the API serves is a route the contract declares. Not compared: `pattern`, which the document drops; what JSON Schema cannot represent, `z.date()`, `z.bigint()` and `z.map()`; prose, tags, guards, optional headers and error responses. The gate reads statically that every E2E config holds the API it reaches to the contract; the comparison itself runs in the E2E setup, and `turystack-proof run` records it. | constitutional | `gate:contract-drift` · `manual` |
| ARC-CTR-13 | Every mock answers what its route's schema accepts: `verifyContract(contract)` is empty. | constitutional | `gate:contract-mocks` |
| ARC-CTR-14 | A route writes only the mocks that depart from what its declaration derives: `default` comes from the response's field examples, the standard scenarios from the route's `kind` (`denied`, a list's `empty`, one per declared exception) and a declared exception answers as its catalogue class. A written mock the derivation repeats — a `default` the examples build, a scenario the kind derives with the same status and code, a `failure()` spelling a declared exception — is refused, so a schema change moves every mock that follows from it. | constitutional | `gate:contract-derived-mocks` |
| ARC-CTR-15 | The Design keeps no state of its own per resource. Its state is one generic store of the mock runtime, keyed by audience, version and collection: a list's rows are seeded from the scenario the list answers, an item read answers the row its path names, a create adds the row it answers, an update or a custom method merges what it answers into the row, and a delete — or a custom method the route declares as one — takes the row out, so a screen that refetches after a write shows the write until the reset. A route contract writes no store, no seed builder and no lookup of its own; what it writes by hand is a static scenario the derivation cannot build. | constitutional | `gate:contract-no-design-state` |
| ARC-CTR-12 | A route whose mocks answer a failure declares `exceptions`: the classes of its domain's catalogue it answers (`ARC-ERR-1`), imported from the domain's package. The document publishes each code with its status, so the SDK types it, and the Design never shows an error the API does not send. `[]` is a decision: the route answers only the validation error every route can. | constitutional | `gate:contract-route-exceptions` |
| ARC-CTR-8 | Every list's filter, sort and pagination have one definition, used at every edge — endpoint, operation, persistence, client address. The only translation is the operation mapping a parameter to a column; the value never changes format. | constitutional | `grit:no-hand-rolled-filter` · `grit:no-hand-rolled-list-query` · `gate:list-search-codec` |

## Seam · the generated contract

This is the first of the four seams. **One contract, two ends.**

```text
backend                                  frontend
canonical schema  ──── generation ────►  typed SDK
       │                                     │
  shape owner                         shape consumer
```

| | responsibility |
|---|---|
| Backend | declares the shape; any change is a contract change |
| Generation | translates, does not interpret; the artifact is immutable (`ARC-CTR-4`) |
| Frontend — web | derives props, forms and state from the generated SDK; never redeclares |
| Frontend — mobile | the same, from the native-molda client (Swift · Kotlin) generated from the same document |

The canonical schemas — the entity's in its module, the route's beside its
controller — are written before the API exists, as the first part of a delivery and by
themselves (`turystack-harness` › `HRN-59`). So the seam has two sources for one document: the SDK is
generated from the OpenAPI files `apps/api/src/contract/contract.ts` writes, and the real
API publishes its own. `ARC-CTR-11` is what makes them the same document.

`ARC-CTR-5` is the rule that keeps the seam honest: when the symbol does not
exist in the generated code, the answer is to **fix the contract**, not to work
around it with a manual call. The workaround solves today's task and erases the
signal that the contract is wrong.

## ARC-CTR-9 · two edges, one assembly

```text
domains/<domain>        entity schemas · catalogue
       │ imported by the API, never the reverse
apps/api/src/controllers/…/<name>.controller.contract.ts   routes · requests · responses · mocks
       │ assembled by
apps/api/src/contract/contract.ts ──► serves (Design) · proves (e2e)
       │ writes
apps/api/openapi/<audience>.json ──► SDK (react-query-sdk · native-molda) ──► frontend (web · mobile)
```

Only the edges have schemas: what enters and what leaves. The entity is one edge,
and its module owns it. The route is the other, and it sits beside the
controller that serves it, in the API that already depends on the module: so a
route can name its module's catalogue codes (`ARC-CTR-12`) without a cycle.
Inside, an operation takes an internal type, because what reached it was
validated at the edge. The frontend imports neither end, even though it could:
the SDK is its one door on the web and on mobile (`turystack-frontend-pattern` ›
`API-1`), and importing
the schemas would hand it the mocks' neighbours and a second path that
generation does not see. A `packages/contract` left in a repository is a second
contract nobody assembles, and the gates report it.

The contract is permanent. Every endpoint keeps its mock, so the whole app stays
navigable without the real API and the next feature starts the same way
(`turystack-harness` › `HRN-42`).

## ARC-CTR-12 · a failure the Design shows is one the API declares

```text
❌  mocks: { in_use: failure(409, 'iam.role_in_use') }                       the document names no code
✅  exceptions: [iamExceptions.roleInUse], mocks: { in_use: failure(409, …) }  409 iam.role_in_use, typed by the SDK
```

A person validates a screen's error state on a mock (`turystack-harness` ›
`HRN-38`). Without `exceptions` the route publishes no business code, so the
client generated from the document cannot type it, and nothing ties the mock's
code to one the module throws. The catalogue is the module's (`ARC-ERR-1`); the
route imports the class, never writes the code as a string. `defineRoute` refuses
a failure whose code the route does not declare when the contract loads, and the
gate reads the same statically, so a contract nobody loaded yet is not green by
silence. A mock a function builds is read only by `defineRoute`.

## ARC-CTR-10 · pick, never omit

```text
❌  userResponse = user.omit({ password_hash })     new column → goes out
✅  userResponse = user.pick({ user_id, name })     new column → stays in
```

Removal publishes by default: the field someone adds next year leaves in every
response written today, and nothing shows it changed. Choosing makes the wire a
decision somebody wrote down, in a diff a reviewer can read.

A schema that only documents would not hold this. The route parses what the
handler returned before it goes out: keys the schema does not name are stripped,
and a result it refuses is a logged 500, never a silent pass
(`turystack-backend-pattern` › `CTL-L2`).

Parsing has a limit. A `z.union([A, B])` answers with the first branch that
accepts, so with A a subset of B the fields only B names are stripped. Order the
branches from the widest, or discriminate them.

## ARC-CTR-11 · what is proved, and where

Two checks, and they are not the same strength:

| Check | Runs | Proves |
|---|---|---|
| `gate:contract-drift` | statically, on every structure rung | the comparison is wired up: every E2E config of the API passes `contract: './src/contract/contract.ts'` to `e2eConfig`; every `@Route` matches a `defineRoute` by method and path, in its audience |
| the E2E setup | before any case of `test:e2e:smoke` and `test:e2e` (the API a pull request and the Nightly start) and of every stage run | the OpenAPI the API under test publishes equals the contract on each item of the law, over the contract `apps/api/src/contract/contract.ts` assembles — or the run does not start |

**The gate does not compare the API with the contract.** It reads files, and the
shape of a response only exists once the API runs. A green gate says the
comparison is wired; only the E2E setup says it holds. A contract route with no
controller is not a gate finding, because the Design declares routes before
they exist: the comparison reports it as missing. Prose, tags, guards and error
responses are the API's own and compared by neither.

**The comparison does not see everything a schema says.** It compares documents, so
what the document loses cannot differ: `.regex()` leaves no `pattern`, and
`z.date()`, `z.bigint()` and `z.map()` document as an empty schema, equal to
`z.any()`. Real bounds are kept: `max(50)` and `max(100)` differ. What is lost is
proved by the task's own tests. Mock values are not compared either;
`verifyContract` checks them against the schemas (`ARC-CTR-13`). A route declares its `version`,
so two versions can coexist (`ARC-CTR-6`), and an operation at a version the
contract does not declare is reported.

**Contract Sync is a different check.** The Static Checks regenerate
`apps/api/openapi/*.json` from the contract and fail on a diff: they prove the
committed documents — what each SDK is generated from — are the contract's.
They never read the OpenAPI the API publishes, so a controller that drifted from
its `defineRoute` passes them; that is what the E2E setup catches.

## ARC-CTR-13 · a mock answers what its schema accepts

A mock is what a person validates a screen on (`turystack-harness` ›
`HRN-38`): one its route's schema refuses shows a state the real API can never
answer. `verifyContract(contract)` runs every static mock against its schema and
`gate:contract-mocks` holds it to `[]`, through the API's own `tsx`, on every
Pattern Gates. A mock that depends on its request is checked by the mock server
as it answers.

## ARC-CTR-14 · only what departs is written

A mock written by hand is a second statement of what the schema already says:
the `example` of each field, the status and code of each declared exception,
the 403 the access guard answers on every protected route. Written twice, they
diverge — a renamed field leaves a mock behind, a hand-typed message is not the
one the API sends. So `defineRoute` derives them: `default` from the response's
examples, and, on a route that declares its `kind`, the standard scenarios —
`denied` on every audience but `auth`, `empty` on a `list`, and one per declared
exception no written mock answers, under its code's name. A scenario the route
never answers is declared in `unreachable` with its reason (a list that is
never empty), never left to an E2E nobody can write.

What stays written is what differs: a value the examples do not show
(`passwordless`), a scenario named for the screen (`error`, `blocked`, a list's
`many`). A mock never reads or writes the Design's store: that state is the
runtime's (`ARC-CTR-15`). `defineRoute` refuses the repetition, so a
contract that repeats does not load and `gate:contract-mocks` reports it;
`gate:contract-derived-mocks` reads the forms written by hand — a declared
exception spelled as `failure()`, the `denied` a kind derives, `default:
undefined` on a route without a response — in the contract's text, before
anything runs.

## ARC-CTR-15 · the Design's state is the runtime's

A Design is walked as a flow, not one screen at a time: the person removes a
member, the screen refetches the list, and the row must be gone — a list that
brings it back shows a flow the product does not have, and the validation of
that scenario is a validation of a bug. So the Design holds state: in memory,
until the reset.

That state is the same for every resource, so it is written once, in the mock
runtime, never per route. The runtime reads what each route already declares —
its audience, version, method, path, `kind` and response — and keeps one
collection per list route: seeded from the rows the list's active scenario
answers (its `default` from the examples, or a written `many`), read by the
item route whose path param names the row, grown by the collection's create,
merged by an update or a custom method on the item, emptied of the row by its
delete or by a custom method the route declares as a removal (a session's
`revoke`). Paging, the item read and the reset are the runtime's too.

Written per resource, the same mechanism was copied five times — a `stored()`
that seeds the list, a `found()` that looks the row up, a filter in each delete
— each with its own fallback and its own drift: the session list kept two
stores (`many` and the default) and every revoke had to edit both. One store in
the runtime removes the copies and the choice.

## ARC-CTR-3 · why Identity and not the entity

When module A references module B, the temptation is to embed B's whole entity.
That ties A to **all** of B's shape: a new field in B changes A's payload, and a
sensitive field in B leaks through A.

```text
❌  Order.customer = Customer            (name, e-mail, document, address…)
✅  Order.customer = CustomerIdentity    (id + the minimum needed to identify)
```

The Identity is the module's public contract for being referenced. The rest is
internal.

## ARC-CTR-6 · evolution

Compatible with the rollout means that, during the window where old and new
versions coexist, **neither one breaks**.

```text
add optional field      compatible
add required field      breaks — only with a default, or in two steps
remove field            breaks — deprecate, wait for consumers to leave, remove
change field type       breaks — new field, migrate, remove the old one
rename                  breaks — it is remove + add
```

This holds equally for database schema, HTTP contract and event payload. They
are all contracts with a consumer you do not control in the same deploy.

## ARC-CTR-7 · the second truth also happens at runtime

`ARC-CTR-1` kills the second **shape**. `ARC-CTR-7` kills the second **copy**.

Data read from a source and stored in local state stops being that data: it
becomes a photograph with a date on it. The source changes, the copy does not,
and from then on every bug is "why does the screen show the old value" — which
is the same duplicated-type problem, only invisible to `typecheck`.

```text
❌  const [user, setUser] = useState(query.data)    copy that freezes
❌  this.cachedPlan = await plans.find(id)          instance field that ages
✅  derivation: the consumer reads the source and projects what it needs
```

Deriving is free and always correct. Copying requires, at minimum, declaring
when the copy expires — and at that point it is already a cache, which answers
to `ARC-CON-9`.

This does not forbid **local state**: form input, selection, draft and scroll
position are born from the user and belong to the consumer by right. The law is
about data that already has an owner somewhere else.

## ARC-CTR-8 · one list grammar, every edge

A list is a contract with more rules than shape: `>5;<3` is empty, `!cancelled`
excludes, `now-30d` is relative, a page has a ceiling. A generator copies the
shape and drops the rules, so each edge that re-parses the address writes its
own — and the screen, the endpoint and the query disagree about what one filter
means.

```text
address ──► endpoint ──► operation ──► persistence ──► response
  codec      schema     param → column   typed value     same meta
  └──────────── one definition of the grammar ─────────────┘
```

| Edge | Holds |
|---|---|
| Endpoint | the query schema, built from the shared definition |
| Operation | the parsed value, mapped to columns one line per field; scope from the context (`ARC-SEC-1`), never from the query |
| Persistence | that value type per column, and the response meta as defined |
| Client address | the same definition, as a codec: parse on the way in, serialize on the way out |

The mapping is the one translation allowed, because a parameter's name is not a
column's (`amount` → `total_cents`). The value is never reshaped: a range stays
the range the parser produced, never `{ min, max }` rebuilt beside it. A
generated client carries the transport, not the rules — the client installs the
definition itself.

### A list or a search

The same grammar serves two reads, and choosing between them comes before
either. A **list** matches columns: a status, a range, an id, a name that
starts with what was typed — the database answers it exactly, with the row's
own consistency. A **search** ranks documents by how well they match free
text: relevance first, a typo or an accent tolerated, several fields or
entities in one box, counts per facet — and it reads a derived index, so it
carries a write path and a staleness window (`ARC-CON-9`). A list stretched
into a search scans and orders nothing; a search built for a list pays for a
second copy of the data and gets nothing back. The backend's rule is
`turystack-backend-pattern` › `SRC-5`; the index it reads is scoped by the
token like any list (`ARC-SEC-1`).

## Never do

- Rewriting by hand a type the contract already defines.
- A schema in a module other than its entity schemas, a module importing the
  API, or a frontend importing a module or a route contract instead of the
  generated SDK (`ARC-CTR-9`).
- A failure mock on a route that declares no `exceptions`, or a code written as a
  string instead of the catalogue's class (`ARC-CTR-12`).
- Building a response with `.omit()` (`ARC-CTR-10`).
- A store, a seed builder or a row lookup written in a route contract —
  `store.members ??= acmeMembers()`, a `found(store, id)`, a delete that
  filters the list — instead of the mock runtime's one store (`ARC-CTR-15`).
- Treating a green `gate:contract-drift` as proof that the API equals the
  contract; that is the `e2e` rung (`ARC-CTR-11`).
- Editing a generated artifact, even "just to unblock".
- Referencing another module's whole entity when the Identity is enough.
- Making a call outside the generated contract because the symbol does not exist
  yet.
- Shipping a contract-breaking change in a single step, counting on the deploy
  to be atomic.
- Copying contract data into local state and syncing the two by hand.
- Parsing a list's filter, sort or page anywhere but its one definition — a
  coerced `page` in an endpoint, a hand-built query string in a screen
  (`ARC-CTR-8`).
- Reshaping a filter's value between the edges instead of mapping its name to a
  column (`ARC-CTR-8`).
- Taking scope from a list's query instead of the authenticated context
  (`ARC-CTR-8`, `ARC-SEC-1`).
- Building a search index to filter by status and date, or stretching a list's
  `contains` over many columns to fake relevance (`SRC-5`).
