# Layers and boundaries

**Concept.** Dependency direction is the only thing that keeps a system from
turning into a graph. It is not a folder convention: it is the rule that decides
what may import what, and it is the cheapest to check and the most expensive to
recover.

**Rules defined here:** `ARC-LAY-1` · `ARC-LAY-2` · `ARC-LAY-3` · `ARC-LAY-4`
· `ARC-LAY-5` · `ARC-LAY-6` · `ARC-LAY-7` · `ARC-LAY-8` · `ARC-LAY-9` ·
`ARC-LAY-10` — the law is the
*Invariants* table below; every ❌ item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-LAY-1 | Dependency order: contract → domain → operation → delivery. Never the reverse. | constitutional | `biome:noRestrictedImports` |
| ARC-LAY-2 | The domain's rules and operations import no transport, no persistence, no framework and no adapter. What they need from outside is a port the domain declares (`ports/`); the infrastructure behind it is quarantined in the same domain's `adapters/`, reached only through the port and wired only by the domain's module. | constitutional | `biome:noRestrictedImports` · `gate:adapter-imports` |
| ARC-LAY-3 | The delivery boundary does not import persistence directly. | constitutional | `biome:noRestrictedImports` |
| ARC-LAY-4 | A module is a consistency boundary: it writes only its own data, and none of its operations calls another module's. An action that crosses modules is a flow, above them, which calls each one's public operation and hands the fact of one to the next. Reading is not calling: an operation may join another module's data in its own statement, to show, filter or order its own, and never writes that data nor judges its rule. | constitutional | `biome:noRestrictedImports` · `gate:domain-no-other-operation` |
| ARC-LAY-5 | A module has a public surface, and an import that reaches past it is forbidden. A package's or a domain's surface is its barrel; a web app has no barrel, and a feature's surface is its components and hooks, by file (`turystack-frontend-pattern` › `STR-2`). | constitutional | `biome:noRestrictedImports` · `gate:barrel-shape` · `gate:direct-imports` |
| ARC-LAY-6 | Organization is by domain/feature. There is no mandatory technical layer folder (`infrastructure/`, `strategies/`, `helpers/`) and no global folder that groups files by technical type. | constitutional | `gate:folder-shape` |
| ARC-LAY-7 | A specific helper lives with its owner; `support/` only when cross-use is real, and only for pure functions. | constitutional | `gate:folder-shape` |
| ARC-LAY-8 | Infrastructure covered by an owned library is used directly, never wrapped again. A port stands for a provider outside the system, and only for one: an integration without a library sits behind a port owned by the domain that needs it; its adapter lives in that domain, takes its configuration from the domain's module — which each delivery app configures from its own typed config — and is injected through the port. No app and no package holds an adapter. | constitutional | `biome:noRestrictedImports` · `gate:adapter-structure` · `manual` |
| ARC-LAY-9 | An operation does one thing and never calls another operation. Composing is its own layer, and only composes — never persistence, never an adapter; it may read the moment and the session, so every operation it runs works on the same ones. An orchestrator composes operations of its own module; a flow composes operations of any module and steps; a step, the piece two flows share, composes operations of any module. None calls another of its own kind. A read one join answers is one operation, and composes nothing. | constitutional | `gate:operation-composition` |
| ARC-LAY-10 | A read, a write and a rule each exist in one operation. A second need for them composes that operation through an orchestrator or a flow; it never copies the query, the write or the rule into a new operation. A join that brings another module's fields into a read copies nothing: the write and the rule stay with their owner. | constitutional | `manual` |

## Why ARC-LAY-4 separates the write from the read

Writing another module's data looks like a shortcut and is the start of
irreversible coupling: its rules now run in two places, and the owner can no
longer change one without finding the other.

Reading it is another matter. An invoice that shows its organization's name is
one question to one database. Asked through the owner's operation it becomes
two trips, or one per row, and it can no longer be filtered or ordered by that
name except in memory. The schema is shared and typed, so a renamed field fails
the build of whoever reads it. So a read joins, and it is preferred; a write, a
rule and a verdict stay with their owner.

```text
✅  ListInvoicesUseCase  → invoice join organization    a read: one statement, its own
❌  ListInvoicesFlow     → ListInvoicesUseCase
                         → GetOrganizationUseCase       two operations, or one per row,
                                                        for what a join answers
❌  CreateOrderUseCase   → writes the customer          the customer's rules now live twice
❌  CreateOrderUseCase   → GetCustomerUseCase    an operation composing an operation (ARC-LAY-9)
❌  CreateOrderUseCase   → CustomerPort          the same call, hidden behind an interface
✅  CreateOrderFlow      → GetCustomerUseCase
                         → CreateOrderUseCase    each module keeps its own contract
```

The use-case receives the fact its rule decides on — the customer, the plan's
limit — in its input, and the rule over that fact stays in its module. A port between two
modules looks like decoupling and is the opposite: the asking module declares
what the other must answer, somebody binds one to the other, and the order of
the calls is written nowhere. The flow writes it, in one file.

The cost is one indirection. The return is that each module keeps the ability to
evolve without coordinating with its neighbors, and that two modules which need
each other's facts never depend on each other: both sit below the flow.

## Why ARC-LAY-9 and ARC-LAY-10: compose, never copy

An operation that calls another operation hides a graph inside a class: its
dependency list grows with every callee's, a cycle between two operations is a
constructor away, and nobody can say from the outside which writes one call
makes. Naming the composition — an orchestrator — keeps every operation a leaf
and puts every sequence where it can be read in one file.

The second failure is quieter. A new operation needs the customer, or needs
to reserve stock, and the fastest path is to write the query again — one more
`findFirst` on the same table, one more copy of the guard. Now the read has two
owners, the next filter lands in one of them, and the two answers drift apart.
`ARC-LAY-10` closes that path: what exists is reused, and the reuse is an
orchestrator.

```text
❌  CreateOrderUseCase   reads the customer, checks it is active, creates the order
    IssueInvoiceUseCase  reads the customer, checks it is active, issues the invoice
                         the same read and the same rule, twice

✅  GetActiveCustomerUseCase   reads the customer, checks it is active    (once)
    CreateOrderUseCase         creates the order from the customer it receives
    CreateOrderOrchestrator    GetActiveCustomerUseCase → CreateOrderUseCase
```

Before writing an operation, list the operations that already exist in the
module and in the modules it will act on. Each new one takes a single
responsibility the list does not cover yet; whatever the list already covers is
called through an orchestrator, or a flow when it is another module's. No layer
calls its own kind, so the depth of any request stays readable from two files at
most: the flow and, when two flows share a piece, its step.

**What counts as a copy.** Reuse is of the owned piece, not of the call. A
query lives once, in its module's persistence, and any operation of that module
may call it — loading its own aggregate to prove it exists is the operation's
own work (the validation ladder's first rung), not a copy. What `ARC-LAY-10`
forbids is writing a query, a write or a guard a second time. An orchestrator
is needed when the reused piece is another operation's whole responsibility —
another module's verdict, or a write with its own rule — never just to load the
operation's own aggregate, nor to show what a join brings.

**Where each sits, and who may call whom.** All four are the operation layer;
delivery calls any but a step (`ARC-LAY-1` is unchanged: contract → domain →
operation → delivery).

| Piece | Lives in | May call | Never calls |
|---|---|---|---|
| Use-case | its module | its own persistence, joins included, a library, the port of a provider | another operation, another module |
| Orchestrator | its module | use-cases of its module | another orchestrator, another module |
| Step | the composing package | operations of any module | a step, a flow |
| Flow | the composing package | operations of any module, steps | a flow |

An action that touches two modules starts as a flow. A step is born at the
second use: the lines two flows would repeat. The composing package owns no
table, entity, port nor rule — a rule found there belongs to the module whose
fact it judges.

## Dependency outward, not inward

```text
                    ┌──────────────┐
   delivery ───────►│              │
                    │  operation   │
                    │      ↓       │
                    │    domain    │  ← does not know the outside exists
                    │      ↓       │
                    │   contract   │
                    └──────────────┘
```

If the domain needs to talk to the world — send an email, charge a card — it
declares **what it needs** — a port — not **who does it**. The implementation
is an adapter quarantined in the same domain, beside the port and behind it:
the domain's module binds it to the port, and the delivery app only hands that
module its configuration (`ARC-LAY-2`, `ARC-LAY-8`). An operation sees the
port; nothing outside the domain sees the adapter.

## The ARC-LAY-2 test

A domain that respects `ARC-LAY-2` runs in a test **with no infrastructure at
all**: no database, no network, no framework — each port mocked, no adapter
booted. If the domain test needs to boot something, the layer leaked.

That is the practical criterion — more reliable than reading the imports.

## Never do

- Importing from inside another module instead of from its public surface.
- Putting a business rule in the delivery boundary to "avoid an indirection".
- Creating `src/infrastructure/` because the architecture "asks for it".
- Using `support/` as the destination for ownerless code.
- Making the domain know the transport to "simplify".
- An operation importing from the domain's `adapters/` instead of depending on its port, or an app reaching a domain's adapter by name (`ARC-LAY-2`).
- An adapter in a delivery app or in a shared package, or one that reads the environment instead of the options its domain's module hands it (`ARC-LAY-8`).
- Injecting an operation into another operation, even inside the same module (`ARC-LAY-9`).
- An orchestrator, a flow or a step that reads a table, calls an adapter or calls another of its own kind (`ARC-LAY-9`).
- An operation of a module calling another module's, or a port between two modules that hides the call (`ARC-LAY-4`, `ARC-LAY-8`).
- Writing another module's data from an operation, or composing two operations — or calling one per row — for a read one join answers (`ARC-LAY-4`).
- A step with one caller, or a rule written in the package that composes modules (`ARC-LAY-9`).
- Writing a query, a write or a guard that an existing operation already owns (`ARC-LAY-10`).
- Writing an operation before listing the ones that already exist (`ARC-LAY-10`).
