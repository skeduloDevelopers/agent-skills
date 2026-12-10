# MEX Review Checklist

Use this checklist to validate a completed MEX form. Go through each section and verify all items.

Mechanical rules — `defId` snake_case, `engineVersion`, the package descriptor (present in the form folder
or its parent, `metadata.type: "MobileExtension"`, `source` resolving to the form, `defId` matching
`upload_config.json`), `contextObject`, `contextObjectFields`, and in `ui_def.json` `multiLine` and
online-only surfaces in an offline form — are enforced by `scripts/validate_mex_form.py`. Run it first and
treat a non-zero exit as a failure:

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/scripts/validate_mex_form.py" [form-id]/upload_config.json [form-id]/mex_definition/metadata.json [form-id]/mex_definition/ui_def.json
```

It finds the descriptor itself from `upload_config.json`; add the descriptor's exact path to the command to
validate its fields too.

Forms under `src/mobile-extensions/` can use `--workspace .` from the repo root instead. A `WARN` on
`engineVersion` means anything other than `"1.0.0"` — keep `"1.0.0"` unless the target tenant is known to
accept the newer value ([Metadata & Upload](./metadata-upload.md)).

## 1. Structure & Schema

- [ ] Folder `mex_definition/` exists.
- [ ] Files `upload_config.json` (at root), `mex_definition/ui_def.json`, `mex_definition/instanceFetch.json`, `mex_definition/static_resources/locales/en.json`, `mex_definition/staticFetch.json`, `mex_definition/metadata.json` exist and are valid JSON.
- [ ] `upload_config.json` has `name`, `defId`, and `engineVersion`.
- [ ] A `<defId>.mobile-extension.json` descriptor's `source` points at this form folder (validator).
- [ ] Read-only forms (no create/edit requirement) set root `"readonly": true` in `ui_def.json` so Save is hidden ([Page Types](./ui/page-types.md)).
- [ ] `mex_definition/metadata.json` has `summary`, `email`, and `contextObject`.
- [ ] `contextObjectFields` in `metadata.json` is only defined when it has at least one entry.

## 2. Data Fetching

- [ ] `mex_definition/instanceFetch.json` and `mex_definition/staticFetch.json` use `"type": "GraphQl"`.
- [ ] `__vocabulary` in `staticFetch.json` follows the `ObjectName:FieldName` format.
- [ ] GraphQL queries follow the MEX JSON format (siblings as keys, `object`, `fields`, `filter`).
- [ ] **CRITICAL**: Filter expressions use `${varName}` syntax (NOT `{{varName}}`).
- [ ] **CRITICAL**: Variables used in `filter` are ALWAYS defined in the `variables` block (e.g., `{"varName": "$job.UID"}`). Reject any filter with variables but no `variables` block.
- [ ] Queries use `"limit"` (NOT `"take"`) for record limiting.
- [ ] Queries fetching a single record use `"limit": 1` to return an object (not an array).
- [ ] Dot notation is used correctly for relationship fields.
- [ ] **CRITICAL**: Every field in `instanceFetch.json` / `staticFetch.json` (including each segment of a dotted path) was confirmed against the schema — graphql-schema MCP `introspect_type`, or when the MCP is unavailable, a `__type` introspection via `sked http /graphql/graphql`. No guessed names (e.g. Contacts has `FullName`, not `Name`). One bad field fails the whole fetch.

## 3. UI Definition

- [ ] `mex_definition/ui_def.json` has `firstPage` and `pages` map at the root.
- [ ] Each page in the `pages` map has exactly ONE Page Type (e.g., `flat`, `list`).
- [ ] If a `flat` page uses `mode: "steps"`, it must have a valid `stepDef` and NO `children`.
- [ ] `stepDef` must contain `stepValue` and a `steps` array with at least one step.
- [ ] Each step in `stepDef.steps` must have a `key` and a `ui.items` array.
- [ ] View Components are correctly nested.
- [ ] Required properties for components (e.g., `type`, `title`, `valueExpression`) are present.
- [ ] Navigation properties (e.g., `itemClickDestination`) use valid page names from the `pages` map.
- [ ] Every acceptance criterion in `SPEC.md` maps to concrete config. On an offline list, a "filter by X" criterion has `search.offlineSearch.advancedFilter` (inside `offlineSearch`, not beside it) — search alone does not satisfy it.
- [ ] Offline forms (no `settings.fullOnlineMode: true`) use none of the [online-only surfaces](./online-mode.md#online-only-surfaces-throw-in-an-offline-form) — list page `onlineMode`, object `pageDataExpression`, `upsert`/`delete` `onlineMode`, `asyncExpression` validators, custom buttons with `query` (validator).
- [ ] Pickers needing server-side search in an offline form use `onlineSource` (not `onlineMode`) with `selectPage.searchBar` set ([Editor Components](./ui/editor-components.md#online-search-in-an-offline-form-onlinesource)).
- [ ] Text editors use lowercase `multiline`, never `multiLine` (validator).
- [ ] Offline lists with a required order use the list page `orderBy.expression` (`"<field> asc|desc"`), not only a query-level `orderBy`. (Online lists use `onlineSearch` / `onlineMode.orderBy` — see [Online Mode — List Page](./online-mode-list-page.md).)

## 4. Data Binding & Expressions

- [ ] `valueExpression` and `sourceExpression` use correct syntax (e.g., `formData.xxx` or `sharedData.xxx`).
- [ ] `selectEditor` using Picklists (`sharedData.__vocabulary.xxx`) does NOT use `structureExpression`.
- [ ] `selectEditor` using Picklists has `displayExpression` set to `converters.ui.translatePicklist(valueExpression, sourceExpression)` — NOT raw `pageData.FieldName`. This ensures the displayed label matches the vocabulary label rather than the raw stored value.
- [ ] Pages navigated to from a `list` (via `itemClickDestination`) use `pageData.FieldName` for editing, NOT `formData.Array[index]`.
- [ ] Flat pages using `pageDataExpression` bind their editors to `pageData.FieldName`.
- [ ] Localized keys (e.g., in `title`, `text`, `caption`, `placeholder`) are PURE STRINGS (e.g., `"MyLabel"`) and NOT wrapped in `${...}` in `ui_def.json`. `summary` in `metadata.json` is plain text, not a localized key (see [Metadata & Upload](./metadata-upload.md)).
- [ ] Localized keys correspond to entries in `mex_definition/static_resources/locales/en.json`.
- [ ] Conditional display values that can be empty end with `: null`, not `: ''`, so the row shows "Not set" instead of blank ([Formatting display values](./expressions-binding.md#formatting-display-values)).
- [ ] No Date, Time, Boolean or Decimal value is rendered raw in a locale string — each is formatted per [Formatting display values](./expressions-binding.md#formatting-display-values).
- [ ] Any test of display text renders the expression and asserts on the result, not on the `${...}` template string.
- [ ] Expressions in `showIf` and `mandatoryIf` use supported operators and follow nesting rules.
- [ ] A `showIfExpression` or ternary that tests a Decimal, Integer or Boolean field by truthiness to check whether a value is present is a defect: use `!= null`, since a stored `0` or `false` is falsy ([Expression in `showIfExpression`](./expressions-binding.md#expression-in-showifexpression)).

## 5. Consistency

- [ ] `defId` in `upload_config.json` uses snake_case (underscores) and contains NO hyphens (`-`).
- [ ] `defId` in `upload_config.json` matches the project identifier.
- [ ] `contextObject` in `metadata.json` matches the intended target object.

## 6. Custom Functions (only if the form uses them)

Skip this section if the form has no `custom_functions/` directory and all flags in `upload_config.json` (`fetchFunction`, `staticFunction`, `saveFunction`, `validateFunction`, `searchFunction`) are `false`.

- [ ] **Flags match handlers**: Each `true` flag in `upload_config.json` (`fetchFunction`, `staticFunction`, `saveFunction`, `validateFunction`, `searchFunction`) has a corresponding registered handler in `params.ts` (`searchFunction` ⇔ `params.search`). No flag is `true` without an implementation.
- [ ] **Data key contract**: The key returned in `fetcher.ts` `data: { "MyKey": ... }` exactly matches `"pageDataExpression": "formData.MyKey"` in `ui_def.json`. Mismatches silently render empty pages.
- [ ] **Handler return shape**: All handlers return `{ status, data?, message?, objectMapping? }`. Fetch handlers use `Status.SUCCESS` for missing data (never `ERROR`). Save handlers include `objectMapping`.
- [ ] **`params.ts` registrations**: All implemented handlers are imported and registered. No handler file exists that is not registered.
- [ ] **GraphQL generated types**: Queries reference types from `graphql/__graphql/generated.ts` (not hand-written). `yarn generate` has been run after any `.graphql` file changes.
- [ ] **Save whitelist**: `graphQLSaveWithPayloadGenerator` uses `pick()` to whitelist fields — never sends full objects.
- [ ] **Cache refresh**: Save handlers call `refreshEntity` after custom inserts.
- [ ] **Untouched scaffold files**: `index.backend.ts`, `localDevIndex.ts`, `tracing.ts`, and `graphql/__graphql/generated.ts` are not modified.
- [ ] **Scaffold pruned**: no `src/params.v2.example.ts` or `src/v2/` unless `metadata.json` sets `"useDataFlowVersion": "2"`; no unused `.graphql` files or unused `src/index.frontend.ts`; `tsconfig.json` has `"strict": true`; `src/buildscripts/esbuild.backend.ts` `target` matches the repo's Node version ([Step 0b](../../mex-custom-function-builder/SKILL.md#step-0b-prune-and-align-the-scaffold)).
- [ ] **Vocabulary bindings**: If `staticFetcher.ts` returns vocabulary keys, `ui_def.json` select fields reference them as `sharedData.__vocabulary.<Key>`.

## 7. Runtime verification (beyond static review)

A clean static review proves the JSON is well-formed — not that the form behaves correctly when it runs. Where credentials for a test tenant are available, finish by verifying the form at runtime in a browser: confirm it renders, fetches populate the data, expressions/validators resolve as intended, backend calls succeed, and a save sends the right record shape. See [Verify with LDM](./verify-with-ldm.md) for the full procedure and checklist.
