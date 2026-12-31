# Testing

**Concept.** A test is worth what it **proves**. Test architecture is the
decision of which proofs exist and what each level is responsible for
guaranteeing — not how many tests there are.

**Rules defined here:** `ARC-TST-1` · `ARC-TST-2` · `ARC-TST-3` · `ARC-TST-4`
· `ARC-TST-5` · `ARC-TST-6` · `ARC-TST-7` · `ARC-TST-8` · `ARC-TST-9`
· `ARC-TST-10` — the law is the *Invariants* table
below; every ❌ item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-TST-1 | Each test level has a distinct question; levels do not overlap by accident. | constitutional | `gate:test-levels` |
| ARC-TST-2 | The lowest level runs with no infrastructure at all. | constitutional | `gate:unit-no-infra` |
| ARC-TST-3 | Test data comes from a factory derived from the contract, never from a hand-written literal. | constitutional | `gate:no-literal-fixture` |
| ARC-TST-4 | Behavior that only real infrastructure decides is proved against real infrastructure. | constitutional | `gate:e2e-real-infra` |
| ARC-TST-5 | An asynchronous handler has a duplicate-delivery case **and** an out-of-order delivery case. | constitutional | `test:out-of-order` |
| ARC-TST-6 | The end-to-end suite runs in a configuration of its own; the default suite requires at most the disposable test database its own global setup creates, and nothing else running. | constitutional | `gate:test-config-split` |
| ARC-TST-7 | A test fails loud when the infrastructure is missing; it never passes empty. | constitutional | `gate:fail-loud` |
| ARC-TST-8 | Every file that decides something has a test of its own below end to end, and coverage is measured per file from those levels alone; the end-to-end suite never counts toward it. | constitutional | `gate:business-file-tested` |
| ARC-TST-9 | A case is proved once, at the cheapest level that can be wrong; a higher level never repeats what a lower one proved. | constitutional | `manual` |
| ARC-TST-10 | A test name is written in English, at every level and in every language of code; only a text quoted from the interface or from data keeps the language of the product, between quotes. | constitutional | `gate:test-names-english` |

## ARC-TST-1 · the question each level asks

```text
unit           is the logic right?                everything mocked, no infra
database       does it hold on the real store?    the real repository on a disposable database;
                                                  what leaves the process, mocked at its port
end to end     does the system really work?       no mocks
```

Unit and database are levels of a question, not of a file: both prove one
file's decisions, so both sit in that file's one test file and run in one
suite with one coverage report. A second file per level splits one file's
proof in two and brings a second configuration, a second command and a merge
of reports with it.

The two sides of the product do not have the same levels, and that is
**deliberate**: what needs proving differs. Each stack's skill defines its own.
What the constitution requires is that the levels exist, that they be distinct,
and that `ARC-TST-2` hold at the lowest one.

## ARC-TST-9 · one case, one level

A rule proved in a millisecond and proved again through HTTP, in every audience
that reaches it, finds one bug at many times the price, and a suite that takes
an hour is a suite nobody runs. So before writing a case, ask what can be wrong:

```text
the decision           → unit        a rule, a limit, a transition, an error code
the query, the race    → database    a filter, a unique index, two writes at once
the wiring             → end to end  the operation answers, on the real stack
the way in             → end to end  one sweep per audience: no session, no key
the road               → end to end  a journey across domains; money; a provider
```

End to end keeps few cases, and each one is there because no lower level could
fail for the same reason. Moving a case down, the lower test is written first and
the higher one leaves after: a proof changes place, it never disappears.

## ARC-TST-2 · the test that proves the architecture

If the domain test needs to boot a database, a framework or the network, the
layer leaked (`ARC-LAY-2`). That test is the cheapest dependency-violation
detector there is — more reliable than reviewing imports.

## ARC-TST-4 · what a mock does not prove

```text
a mock proves           my code calls what it should, with what it should
a mock does not prove   the database resolves concurrency the way I assume
                        the queue redelivers the way I assume
                        the query behaves at the volume I assume
```

Concurrency, isolation and delivery semantics are decided by the infrastructure.
A mock returns exactly what you programmed — including the wrong assumption.

When the behavior **is** the guarantee (mutual exclusion, ordering, atomicity),
it needs real infrastructure or it is not proved.

## ARC-TST-5 · the pair that usually goes missing

`ARC-IDM-1` and `ARC-IDM-3` are two different properties, and testing only the
first leaves half of it open.

```text
duplicate delivery    the same event twice → one effect
out-of-order delivery an old event after a new one → state does not corrupt
```

A law with no test is an intention. These two in particular only fail in
production, and in ways that are hard to reproduce.

## ARC-TST-6 and ARC-TST-7 · the default suite

```text
pnpm test               unit and database cases: the database cases on a
                        disposable database the run creates on a local server,
                        each file on a copy, each case rolled back
pnpm test:e2e:smoke     the E2E suite on the local target: the app started on a
                        disposable database, only the most critical cases, in
                        every pull request
pnpm test:e2e           the same suite on the local target: every case, every
                        night
pnpm test:smoke         the same suite against a stage over HTTP: the most
                        critical cases, after every deploy
pnpm test:e2e:full      the same suite against a stage over HTTP: every case,
                        every night
```

One E2E suite, two targets. The files are the same on both: written
against the system from the outside, as a client, so the target is only an
address. On the local target the app is started on a disposable database;
on a stage it is the one deployed. One run per execution, a tenant per file,
everything removed at the end. The smoke retries nothing — a test that needs
a second try is a bug; the full suite retries once and reports what passed
only then as flaky. In `prd` the smoke stays at the edge: it reads, and the
only writes it may send are the ones its config lists as reversible inside
the run's own tenant — any other is refused before it leaves. Every file runs
on every target: what a run needs — a tenant, a platform operator — the test
audience hands it on each, so no file is left out of a stage run and no case
hides behind a condition. Every row a run writes carries the test mark,
stamped by the persistence from the run's context, so its cleanup and the
sweeper find it in any table.

A web app has the same suite, the same three runs and the same two targets,
in a browser: the app's own site — on the local target its built bundle,
previewed beside the API's local target — signed in through the sign-in app
as a person is, every selector a role and a name read from the messages,
whose owner is one package, never another app. The run, the tenants and the
cleanup are the API's; in `prd` the browser's writes are held to the same
edge.

Separating the end-to-end suite is not convenience: it is what keeps the default
suite usable day to day — the database cases stay fast because they need no
app, no network and no shared state, only a server to make a disposable
database on. And `ARC-TST-7` is the counterweight — a test that "skips" when the
infrastructure is missing gives the feeling of coverage without the coverage.

## ARC-TST-8 · what coverage measures

```text
end to end     proves the wiring             never counts toward coverage
unit + database  prove each decision        the floor, per file, is theirs
```

An end-to-end run executes the controller and everything beneath it in one
pass, so a rule nobody tested on its own still reads as covered. Counting only
the levels that aim at one file makes the number mean what it says: this file's
decisions have tests. The stack skills set the floor and the list of files it
applies to; the list is one, read by the gate and by the coverage tool alike.

## ARC-TST-10 · the name is in English

It holds for `describe`, `it`, `test`, `smoke`, `step`, Swift's `@Test` and
`@Suite` and Kotlin's fun `…`.

```text
✅ it('opens "Esqueceu sua senha?" from the sign-in page')
❌ it('abre a recuperação de senha pela tela de entrada')
```

## Never do

- Write a literal entity instead of deriving it from the contract.
- Count the end-to-end run toward coverage, or leave a file of decisions with no test of its own because an end-to-end case passes through it.
- Keep a test file out of a stage run because a stage cannot provide what it needs — the test audience provides it.
- Make the domain test depend on infrastructure.
- Prove concurrency semantics with a mock.
- Leave an asynchronous handler without a duplicate and a reordering case.
- Mix the end-to-end suite into the default suite, or make the default suite need anything but the disposable database its own setup creates.
- Name a test in the language of the product instead of quoting its text inside an English name.
- Split one file's proof into a unit file and an integration file.
- Make the test pass silently when the dependency is not up.
