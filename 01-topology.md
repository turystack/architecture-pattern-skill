# Topology

**Concept.** Topology is the decision of **what becomes a separate process**. It
changes lifecycle, deploy and failure mode — it does not change the domain. A
use case is the same code in a monolith and in a lambda; what changes is who
calls it and how the process dies.

**Rules defined here:** `ARC-TOP-1` · `ARC-TOP-2` · `ARC-TOP-3` · `ARC-TOP-4`
· `ARC-TOP-5` · `ARC-TOP-6` · `ARC-TOP-7` · `ARC-TOP-8` · `ARC-TOP-9` · `ARC-TOP-10` — the law is the
*Invariants* table below; every ❌ item cites the id it violates.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| ARC-TOP-1 | An app exists when it has its own lifecycle: distinct deploy, scale or failure mode. Not because the folder got big. | constitutional | `manual` |
| ARC-TOP-2 | Domain and operations are identical in any topology; only the delivery point and the dependency registration change. | constitutional | `gate:domain-placement` |
| ARC-TOP-3 | Each app declares its own configuration and registers only the provider closure it consumes. | constitutional | `manual` |
| ARC-TOP-4 | A folder exists when it has real code. An empty zone standing in for a layer is forbidden. | constitutional | `gate:folder-shape` |
| ARC-TOP-5 | A short-lived process does not sustain background work: what needs to keep going is declared as its own delivery. | constitutional | `grit:no-background-loop` |
| ARC-TOP-6 | Configuration is validated when the process boots and is consumed through a typed service; application code never reads a raw environment variable. | constitutional | `grit:no-ambient-env` |
| ARC-TOP-7 | The clock is a declared dependency, injected like any other. Business code never reads the current time from the runtime. | constitutional | `grit:no-ambient-clock` |
| ARC-TOP-8 | Every environment variable a Turystack lib, the CLI, the infra or the pipeline names is spelled as in the catalog `@turystack/nestjs-config/env` (`ENV`), and a project's config schema takes catalogued keys through `envSchema(...)`. A project may own extra keys only where the app declares its environment — its config schema, or a frontend app's `ImportMetaEnv` / env file — and never under a catalogued alias. | constitutional | `gate:env-names` · `manual` |
| ARC-TOP-9 | Every workflow in `.github/workflows` is generated from `pipeline/pipeline.ts` by `@turystack/pipeline` and never edited by hand — a workflow without the generated header fails, there is no hand-written exception — and every project folder of `apps/`, `domains/` and `packages/` is named in that declaration. | constitutional | `gate:pipeline-in-sync` |
| ARC-TOP-10 | Infrastructure is declared in `infra/infra.ts` (`defineInfra` of `@turystack/infra`) and deployed only by `turystack-infra` with an explicit `--stage`; every app of kind `api`, `spa`, `docs` or `workers` in `pipeline/pipeline.ts` has its entry there, and every entry names a declared app of that kind. Apps read the stage only from SSM. | constitutional | `gate:pipeline-in-sync` |
| ARC-TOP-11 | Who the product is — its display name, its mark, its wordmark and its colours — lives in `packages/brand` (`@<project>/brand`) and nowhere else. Every web app serves its `public/` as its root (favicon, marks), screens read `brand.name` and `brand.assets`, the theme's build takes its primary colour from `src/brand.json`, and the API and the workers dress every e-mail with `emailBrand()`. No other file spells the name in code — a locale file included: a sentence says `{brand}`, filled from `brand.name` where it is shown — holds a brand colour as hex or ships a copy of its files; each web app's tab title is written from `brand.json` at build. | constitutional | `gate:brand-single-source` |

## One repository shape, two process lives

The repository is always a monorepo. There is no second shape to detect and no
migration between shapes, because a product with one app and a product with six
have the same tree — the domain is a package either way, and the second app
costs a folder rather than a refactor.

What genuinely varies is **how long the process lives**.

| | Long-lived | Short-lived (serverless) |
|---|---|---|
| Deploy unit | an app in `apps/` | one function per delivery |
| Domain lives in | `domains/<name>`, one package each | the same packages |
| Contract lives in | entity schemas in `domains/<name>`; routes beside the API's controllers | the same files |
| HTTP delivery | the API app | HTTP function |
| Async delivery | a handler app | one function per source |
| Scheduling | a handler app | infrastructure scheduler |
| Process life | long | **short — freezes after responding** |

The domain does not appear in that table, and that is the point: `ARC-TOP-2`
says it is identical in both, so the only thing a topology decision may change
is the delivery point and the dependency registration.

The contract does not move either (`ARC-CTR-9`). Each domain holds its entity
schemas, whatever process imports it; the API holds each route — request,
response and mocks — beside the controller that serves it, and assembles them in
`apps/api/src/contract/contract.ts`. A frontend app imports neither: it consumes the SDK
generated from `apps/api/openapi/<audience>.json`. Its mock is a
process of its own only on a developer's machine: `pnpm design`, never deployed
(`turystack-harness` › `HRN-40`).

## ARC-TOP-5 in practice

The difference that breaks designs the most is process life. A background loop,
a cache warm-up, a dispatcher — all of it works in a long-lived process and
**dies halfway** in a short-lived function.

```text
long process      internal loop + signal        works
short-lived       loop dies mid-batch           does NOT work
                  ↓
                  the work becomes its own delivery, woken from outside
```

That is why a component doing continuous work declares the mode it runs in
instead of detecting the runtime. **Implicit detection fails silently**: the
code thinks it is in a long-lived process, starts a loop, and the function
freezes halfway.

## ARC-TOP-7: the clock is infrastructure

Configuration was never the only thing the runtime hands a process for free. The
current time is the other one, and it is the one that hides.

```text
env var        obviously external  →  everyone already injects it
current time   feels like a fact   →  read straight from the runtime
```

Both are ambient capabilities: values the process receives from outside itself
and cannot control. Treating one as a dependency and the other as a language
feature is how a business rule becomes untestable.

Three consequences follow, and each of them is a real defect, not a purist's
complaint:

- **`ARC-TST-2` becomes impossible to satisfy.** The lowest test level is
  supposed to run with no infrastructure at all. A rule that reads the runtime
  clock has infrastructure inside it, so proving "the refund window closes after
  72 hours" needs either a frozen clock or a test that lies about what it
  covers.
- **The rule cannot be replayed.** Reprocessing an event from last week
  re-evaluates its deadlines against today, so a handler that was correct when
  it first ran produces a different answer on redelivery — which collides
  head-on with `ARC-IDM-3`.
- **Timezone becomes implicit.** A runtime clock carries the host's zone. The
  same rule then decides differently depending on where it is deployed, and
  nobody wrote that decision down.

The fix is small: the operation receives the instant it should reason about,
the same way it receives its input. What differs per stack is only who provides
it — the mechanism belongs to the stack skill.

## ARC-TOP-8: one spelling per variable

A variable is a contract between whoever sets it — the infra, the pipeline, a
`.env` — and whoever reads it. Two spellings of one value (`STORAGE_BUCKET`
here, `BUCKET_NAME` there) fail as an unset variable at boot, or worse, as a
default nobody chose.

So the spelling lives once, in the catalog `@turystack/nestjs-config/env`:

- `ENV` — one entry per name: owner, secret or not, where it is set, and the
  validator.
- `envSchema('PORT', 'DATABASE_URL')` — the catalogued keys for a config
  schema, spelling and validation both taken from `ENV`.
- `originEnvName('back-office')` → `BACK_OFFICE_ORIGIN` and
  `streamEnvName('order')` → `STREAM_ORDER` — the two pattern-named families
  (the first validated by `ORIGIN_SCHEMA`).
- `ENV_ALIASES` — old or wrong spellings mapped to the catalog name, so the gate
  names the fix (`STORAGE_BUCKET → use BUCKET_NAME`).

A key the project owns is fine: it is declared by hand where its app reads
its env, and `.env.example` may list it. Infra and the pipeline own no keys.

**What `gate:env-names` checks**, against the catalog the project has
installed (without it the gate reports `skipped`, never `pass`):

- an alias anywhere it reads — `config.schema.ts`, every `.env*` (root,
  `apps/*`, `packages/*`, `infra/`), any string in `infra/**` and
  `pipeline/**`, a workflow's keys, `${{ }}` references and `run:` assignments;
- a `config.schema.ts` key that is catalogued but written by hand instead of
  through `envSchema(...)` (an origin: through `ORIGIN_SCHEMA`) — plain,
  quoted or computed keys, and a `defineConfigSchema(shape)` whose `shape` is
  a `const` in the same file;
- a `.env.example` key neither catalogued nor declared — by a
  `config.schema.ts`, or by its own app's `ImportMetaEnv`
  (`src/env.d.ts`, `src/vite-env.d.ts`) or zod env file (`src/env.ts`,
  `src/lib/env.ts`);
- an uncatalogued name in an env position of `infra/**` or `pipeline/**`
  (keys of an `environment` / `env` / `secrets` / `variables` / `ssm…` object,
  strings passed to a `secret` / `ssm` / `…env` call or held in a `secrets`
  array, `process.env.X`), in `infra/.env.example`, or under a workflow's
  `env:` and in its `secrets.X` / `vars.X` — GitHub's own names excepted
  (`GITHUB_*`, `RUNNER_*`, `ACTIONS_*`, `CI`, `NODE_AUTH_TOKEN`, the
  `NPM_TOKEN` and `GITHUB_TOKEN` secrets) and a service container's `env:`,
  which is the image's own contract (`POSTGRES_PASSWORD`);
- an `<X>_ORIGIN` that is no folder of `apps/` (`CONSOL_ORIGIN`,
  `CORS_ORIGIN`), and a `STREAM_<X>` that is no DynamoDB table the project
  declares through `.table({` — accepted when no table can be read.

**What stays `manual`:** a variable read anywhere else — a string built at
runtime, an infra name outside the env positions above, a shell script outside
a workflow, a deploy console. A review checks those against the catalog.

## ARC-TOP-9: the pipeline is declared, not written

`pipeline/pipeline.ts` names every app with its kind, every domain and every
package; `pnpm pipeline:generate` renders the workflows from it, each opening
with `# generated — do not edit`. To change what CI runs, change the
declaration and regenerate. `pnpm pipeline:check` — run in the Pull Request
workflow and by `gate:pipeline-in-sync` — fails on a hand edit, a stale
workflow, or a project folder the declaration does not name. A project not
ready to run keeps its entry with `enabled: false`, never a deleted line: its
jobs stay listed, disabled.

## ARC-TOP-10: the infrastructure is declared, not clicked

`infra/infra.ts` says where each app runs — the API on ECS Fargate behind API
Gateway, each SPA on CloudFront, the blueprint on Amplify, the workers' role
and network — and `turystack-infra up --stage <stage>` deploys it; there is
no default stage. Every value an app reads is written to
`/<stage>/<project>/<KEY>` in SSM. The deploy workflows are rendered from it,
so `pnpm pipeline:check` — and `gate:pipeline-in-sync` — fail when a
deployable app has no entry, or an entry names no declared app. An app off in
the pipeline is off here too: `amplify({ app: 'blueprint', enabled: false })`.

## ARC-TOP-11: the brand is one package

A product is born wearing a brand — the Tury one until it has its own — and
that brand is read from four sides: the web apps (favicon, the shell's mark,
the sign-in header), the theme (the primary colour), and the API and the
workers (the e-mail layout). It lives once, in `packages/brand`:

| What | Where | Read by |
|---|---|---|
| Name, colours (hex) | `src/brand.json` → `brand` | screens (`brand.name`), the theme's build, `emailBrand()` |
| Mark — the favicon | `public/mark.svg` → `brand.assets.mark` | every app's `index.html`, the shell, the sign-in |
| Wordmark | `public/logo.svg` → `brand.assets.logo` | wherever the product introduces itself |

Every web app's `publicDir` is `packages/brand/public`, so each file exists on
every app's origin and ships with every build. An e-mail opens with the
product's name, written: Gmail and Outlook render no SVG. A project that wants
its logo there exports it as a PNG into `public/` and gives the layout its
absolute URL on the sign-in app (`AUTH_APP_URL`), because an inbox has no
origin. The colours are hex because an
e-mail client reads neither `oklch()` nor a custom property; the theme turns
the primary into `--primary` for the web, under the theme's own `theme.css`.

A rebrand is that folder. `gate:brand-single-source` refuses the second
spelling the rebrand would miss: the name in code, a brand colour as hex, a
`mark.svg` / `logo.*` / `favicon.*` outside the package. Locale files are code
too: a sentence that names the product says `{brand}` where its language puts
the name, and the call site fills it — `t('title', { brand: brand.name })` on
the web, the e-mail layout's `brand` on the backend — so every language follows
a rebrand. Each web app's `<title>` (`<brand> · <app>`) is written into
`index.html` at serve and build by a Vite plugin that reads `brand.json`.
Only the blueprint (`blueprint/`) is exempt: it is the internal documentation site, wears
the tool's own mark, and its pages are prose about the product.

## Changing a delivery point

Moving an operation from an HTTP route to a queue handler, or from a long-lived
process to a function, is swapping the delivery point and registering a
different provider closure. Nothing in `domains/` moves, because it was never in
the app.

If such a move requires rewriting a use case, the boundary was wrong from the
start — probably because the rule leaked into the delivery boundary, violating
`ARC-DEL-1`. That is the failure the shape is chosen to make visible early.

## Never do

- Creating an app because the folder grew, with no distinct lifecycle.
- Duplicating the domain across apps instead of sharing a package.
- Keeping a domain inside a delivery app because there is only one app today.
- Detecting the runtime to decide behavior instead of declaring it.
- Registering, in a small handler, the provider closure of operations it never
  runs.
- Creating an empty layer folder to "reserve the spot".
- Spelling the product's name, a brand colour or a copy of its logo outside
  `packages/brand` — the rebrand misses exactly that copy.
- Reading the current time inside a business rule, an entity or a use-case
  instead of receiving it (`ARC-TOP-7`).
- Deriving a deadline from the host's timezone instead of from a declared one.
- Creating or changing a stage's resources by hand, or running a deploy
  command without `--stage` (`ARC-TOP-10`).
- Naming an environment variable outside the catalog — an alias such as
  `JWT_SECRET`, a catalogued key re-declared by hand instead of through
  `envSchema(...)`, or a `.env.example` key no config schema declares
  (`ARC-TOP-8`).
