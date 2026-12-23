# transaction-aggregator

## What this is

Transactions from four banking sources (card, EFT, debit order, internal transfer) arrive on Kafka as Avro records; one Node consumer per source categorises and stores them in PostgreSQL, and a Fastify API secured with Keycloak serves each user's transactions. Python producers generate the synthetic data, and a Next.js demo portal shows the API. Everything runs locally on Docker Compose; nothing is deployed. It depends on no other estate repo (its producers use the published `avro-datagen` package).

## Commands

```bash
make up                 # the whole system on Docker Compose (fixed seed); make up UI= without the dev UIs
make up-all             # plus the obs profile: OpenTelemetry collector and Tempo
make down / make clean  # stop; clean also deletes the Kafka and Postgres volumes
make produce            # one run of all four producers
make migrate            # apply database/migrations
```

Per app, from `apps/api`, `apps/consumer` or `apps/portal` (after `npm ci`), as CI runs them:

```bash
npm run check             # tsc
npm run test:unit         # node:test, unit only
npm run test:integration  # api and consumer: Testcontainers, needs Docker
npx @biomejs/biome ci .   # lint and format check
npm run spell             # cspell (api, consumer)
npm run build             # portal only
```

From `apps/producers`: `uv sync --locked`, `uv run pytest`, `uv run ruff check src`, `uv run pyright src`.

## Layout

```
apps/api/          # Fastify REST API: transactions, categories, spending; OpenAPI in openapi/
apps/consumer/     # Kafka consumer per source: categorise, insert, dead-letter what it cannot store
apps/producers/    # Python synthetic data generators (avro-datagen)
apps/portal/       # Next.js demo banking portal
database/          # Drizzle schema, migrations, grants, role setup
schemas/           # Avro schemas, the contract between producers and consumers
infrastructure/    # docker-compose.yaml and the config of Kafka, Schema Registry, Postgres, Keycloak, observability
api-client/        # Bruno collection for the API
docs/adr/          # decisions, plus self-contained HTML explainers (open them in a browser)
loadtests/         # load tests
```

## Rules specific to this repo

- A pull request that changes an app must bump that app's version (`package.json` or `pyproject.toml`); CI checks it with `scripts/check-version-bump.ts`.
- A schema change must stay compatible: `npm run schema:check` in `apps/consumer`.
- The code style below applies to every app. Every line gets read and defended out loud, so write for the reader, not for line count.

These rules apply to every app in this repo. Every line gets read and defended out loud, so write for the reader, not for line count.

### Naming

- **A function's name says what it does,** with a meaningful verb: `buildPageCursor`, `chooseReadSort`, `loadCategories`.
  - Never use `toX`. It names the output type, not the work.
  - Never use a bare noun (`cursorParams`). It reads like a value at the call site.
- **Predicates** start with `is` or `has`: `isForeignKeyViolation`, `hasCursor`.
- **Error factories** are the one exception to the verb rule. Name them `<problem>Error`, so a throw says what is thrown: `throw notFoundError()`.
- **Use full, precise names, with no abbreviations or acronyms.** This covers variables, parameters, callback arguments and test fixtures as well as functions.
  - `issue`, not `i`
  - `transaction`, not `t` or `tx`
  - `options`, not `opts`
  - `response`, not `res`
  - `previous`, not `prev`
  - `deadLetterRecord`, not `dlqRecord`
- **Exception:** a name fixed by something outside the code stays as it is.
  - database columns
  - wire fields, such as `links.prev`, the standard link relation
  - library APIs
  - the standard words `Id`, `URL`, `SQL`, `JSON` and `UUID`
- **Test fixture builders** are verbs too: `buildValidMessage`, not `validMessage`.

### Loops

- To build one array from another, declare the result and fill it in a `for (const item of items)` loop.
- Don't use `.map()`, `.reduce()`, `.flatMap()` or a `Map` used as a fold.

```ts
const data = [];
for (const row of page.rows) {
	data.push({ transactionId: row.transactionId, category: row.category });
}
```

### Functions

- **Declare every function with `function`.** Never store one in a `const` or `let`, however short: `const buildUrl = (id) => …` becomes `function buildUrl(id) { … }`.
  - The only arrows are inline callbacks that a library's signature asks for, such as `.sort((first, second) => …)` or `mock.fn(async () => ROWS)`.
- **Declare every function at the top level of its module,** never inside another function. A nested function can read and change its parent's variables, so the reader has to hold both bodies at once. Lift it out and pass what it needs as parameters.
  - This holds in tests too: a helper goes at the top of the file, not inside a `suite` or `test` callback.
  - There are two exceptions: the inline callbacks above, and the one function a factory returns (below).
- **A function called directly is a plain function that takes its dependencies as parameters:** `normaliseTransaction(transaction, transactionType)`.
- **A function passed as a callback that needs state comes from a factory.** `createDeadLetterSender(producer, topic)` stores the state and returns `sendToDeadLetterQueue`.
  - The factory does its setup, then `return async function name(…) { … }`. It declares nothing else; helpers stay at the top level and take parameters.
  - Its result is a value: store it in a `const` at the call site.
  - Use a closure, not a class: a method passed as a callback loses `this`. Use a class when several methods share state, like the API's repositories.
- Keep state out of module scope. Boot builds `const`s and passes them on; no module-level `let` assigned later.
- Prefer step-by-step statements over dense expression chains.
- **Let TypeScript infer return types.** Annotate one only when the compiler needs it, or would infer the wrong type:
  - a type predicate (`value is Links`) or an assertion (`asserts value`), where the annotation is the behaviour
  - a recursive function, whose return type TypeScript can't infer
  - a returned literal that would widen, such as `"next"` inferred as `string`
  - a returned function whose parameters take their types from the annotation, and would otherwise be `any`
  - a function that returns `any`, such as `JSON.parse`'s result, which the annotation narrows to `unknown`
  - a function that only throws or exits, which TypeScript infers as `void` rather than `never` (`assertNever`)

### Types

- **Object shapes are `interface`.** Unions, `z.infer` and other computed types are `type`. Biome enforces this with `useConsistentTypeDefinitions`.

### Comments

- A comment explains what the code does and why it's shaped that way.
- Don't cite decision IDs (`D61`) in code. The rationale lives in the docs.

## Gotchas

- Dead-letter records keep the raw bytes as received; never re-encode or alter them (fixed once in the consumer).
- The consumer applies backpressure when the database falls behind; a change to batching must keep it (see `docs/adr/consumer-batching.html`).
- `make up` always produces the same records (seed 42, history ending 2026-10-21); `make produce` uses a fresh seed. Pass `SEED=` and `ANCHOR_DATE=` to change a run.
- Tracing is off unless you use `make up-all`: compose defaults `OTEL_SDK_DISABLED` to true.
