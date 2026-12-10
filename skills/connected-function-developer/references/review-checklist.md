# Connected Function Review Checklist

The single checklist for reviewing connected functions — used by the build agent's review phase
and `/connected-function:review`. These are the domain-specific platform rules; general code
quality (types, error handling, security hygiene) is assumed, not itemised.

## Build

- `yarn compile` passes in the function folder when it can run there — see the skill's compile
  guardrail. Judge it by the command's exit status, with its output unpiped:
  `yarn compile | head` exits 0 on a failed compile. The caller decides what a compile that
  couldn't run does to the verdict.

## sked.proj.json

- `description` is ≤ 256 characters — deploy throws a `ValidationException` otherwise. Verify:

  ```bash
  jq -r '.description // ""' sked.proj.json | tr -d '\n' | wc -m
  ```

- Every config var read in code via `configVarClient.get(...)` is declared in
  `settings.configVars` (name, configType, description) — an undeclared var is silently
  `undefined` at runtime.

## Configuration Access

- Config vars are read via `context.configVarClient.get(key)` on an `ExecutionContext` — never
  `process.env` or `dotenv` (locally, `sked function dev` injects `.env` values AS config vars).

## Dependencies

- `package.json` `resolutions` pins `@dabh/diagnostics` to exactly `2.0.3` — not `^2.0.3` — and
  the lockfile reflects the pin. A green production `yarn compile` does not prove this; the
  failure only surfaces in default/dev bundles.

## EQL Filters

- Datetime comparisons (`Instant`/`Date`/`Local Date`/`Local Time` fields — e.g. `Start`, `End`,
  `CreatedDate`, any `*Date`/`*Time` field) use an unquoted literal
  (`Start > 2026-07-04T10:34:04.245Z`), never a quoted string — quoting silently 400s at runtime
  with `Expected type Instant but got String`, invisible under a try/catch.
- `== null` / `!= null` appears only on nullable fields. On a required field (e.g.
  `AvailabilityPatternResources.Start`) the query 400s with `Expected a value for a required field
  but got null`. Check the tenant schema, or the `skedulo-api-developer` skill's
  `references/required-standard-fields.md` for standard objects.
- Tests for filter-building code assert the actual string passed to `withFilter(...)`, not just
  that `execute` resolved.

## Triggered Actions (if applicable)

- Each triggered-action manifest's URL matches a real route in the function
  (`POST /triggered-action/*` path and method agree between the `*.triggered-action.json`
  manifest and `routes.ts`) — a mismatch deploys fine and never fires.
- A handler a triggered action calls parses the array envelope (`TriggerActionPayloadItem<T>[]`,
  record under `data.<objectCamelCase>`) and does not read a flat `body.<field>` or reject arrays —
  either fails on every real trigger. This applies even when the route has a bespoke name like `/link`.
