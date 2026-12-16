---
name: object-models-developer
description: Core skill for authoring, reviewing, and deploying Skedulo Pulse object models — custom objects, custom fields on standard objects, Lookup/HasMany relationships, picklists, and constraint-based validation rules. Covers the state-file JSON shapes, naming conventions, workspace layout, and sked CLI surface.
---

# Skedulo Pulse Object Models

The Pulse data model is composed of:

- **Standard objects** (`Jobs`, `Resources`, `Accounts`, `Contacts`, `JobAllocations`, `Shifts`, …) — built-in, cannot be deleted, CAN be extended with custom fields.
- **Custom objects** — defined per-tenant (`AccountNotes`, `Inspections`, `SchedulePlans`).
- **Custom fields** — attached to a custom or standard object. 13 authorable field types (+2 retrieve-only).
- **Lookups (many-to-one, child side)** — one `Lookup` state file with `relationship.targetObjectName`; Pulse auto-exposes both the lookup object (`Account`) and the scalar ID (`AccountId`) at the GraphQL layer.
- **HasMany (one-to-many, parent side)** — the reverse-collection field on the parent, authored as its own state file.
- **Validation** — Pulse has no separate `validation-rule` artifact. Validation is declarative field constraints (`required`, `unique`, `maxLength`, `precision`/`scale`, `defaults`, `display.showIf`, `accessMode`); cross-field server-side rules use Triggered Actions.

## Goal

Produce deploy-ready object-model artifacts: state files the `sked artifacts ... upsert` CLI
accepts on the first try, tracked in SPEC.md, passing
`scripts/validate_object_models.py --workspace .` with exit 0, and reviewed against
`references/review-checklist.md`.

## Guardrails

Platform rules you can't discover by reading the workspace — violations fail silently or at
deploy. The mechanically checkable subset is enforced by `scripts/validate_object_models.py`
(run it; a `PostToolUse` hook also lints every state file on Write/Edit); the rest you must hold:

- **Object names are PascalCase AND plural** (`SchedulePlans`, not `SchedulePlan` / `scheduleplan` / `schedule_plan`), mirroring the standard objects. No `sked_` prefix (reserved for Skedulo platform objects), no `_c`/`__c` suffix (Salesforce, not Pulse). Field names are PascalCase and NOT pluralised — except `HasMany` collection fields, which are plural. The standard-object parent of an overlay field uses its canonical PascalCase-plural identifier too: `objectName: "Jobs"` and `custom-fields/Jobs/Jobs-Event.custom-field.json`, never `jobs`/`jobs-Event`. Normalize the requirement's wording; never copy it verbatim — even when a ticket's JSON spec spells the name differently. (Sole exception: Skedulo-for-Salesforce mirror objects — see that section.) `validate_object_models.py` enforces the casing, file names and directories (the plural rule only warns); a name already deployed to a tenant under another spelling goes in `src/object-model/naming-exceptions.json` as `{"names": ["Object", "Object.Field"]}` rather than being renamed.
- **Every new custom object MUST also author its paired `Name` field** as a separate custom-field state file (`String`, `required: true`, `unique: false`, `maxLength` 255, non-blank default). `Name` is NOT auto-created by the object upsert, and Pulse has no auto-increment for it. Missing `Name` → the object silently cannot be the target of a Lookup: the upsert succeeds, but records display by `UID` only and any Lookup at the object fails to bind.
- **HasMany is authored explicitly** — it does NOT auto-appear when a child has a Lookup back. It has **NO `constraints` block** (the CLI rejects HasMany files that include one). `relationship.targetObjectIdFieldName` carries the **mandatory `Id` suffix** — it names the scalar Pulse derives from the child's Lookup (`AccountId` for a Lookup named `Account`); the bare Lookup name silently breaks the binding. Multiple HasMany to one child need distinct Lookups on the child (distinct `targetObjectIdFieldName`s). Deploy order: **parent object → child object → child Lookup → parent HasMany**.
- **`sked package deploy local --dryRun` passes a dangling Lookup target** — only `__type(name:"<Target>")` GraphQL introspection catches it (see `references/tenant-auth.md`). A Lookup target is valid only if it's a standard object, an in-package custom object, or already on the tenant.
- **Adding a `required` field to an existing object needs a non-blank default** — Pulse rejects it with `Column XYZ must have a default value in order to be added to an existing table`, and a blank `""` does not satisfy `required` either. Exception: `Lookup` has no meaningful default — keep Lookups `required: false` and enforce required-ness via a Triggered Action.
- **`field.type`, `field.multipleAllowed` and every `field.constraints` key are immutable after deploy** — changing `field.type` on an existing field is rejected (`field type cannot be changed`). Adding, removing, or changing any constraint (`defaults`, `required`, `unique`, `accessMode`, `maxLength`, `precision`, `scale`) or `multipleAllowed` on a deployed field of any type is rejected too (`Attempting to modify the following read-only attributes: /field/constraints/<key>`), and `sked package deploy local --dryRun` does not catch it. So size `maxLength` and pick `required`/`unique` right the first time. Only `display`, `description` and `allowedValues` stay editable. Exception: writing out a value the platform already applied to an omitted key — `maxLength: 255` on String / URL / TextArea, `unique: false` — is not a change, so fix a `maxLength`/`unique` "missing" error on a deployed field that way, never by delete + re-create. Leave the rest exactly as deployed; the only path is delete + re-create, losing written data. Run `validate_object_models.py --base <ref deployed on the target tenant>` to catch either change before deploy. `--base` reads the local ref, so run `git fetch` first; a stale ref treats a recently deployed field as new and skips it.
- **Five standard picklists are immutable**: `Jobs.JobStatus`, `Jobs.CustomerConfirmationStatus`, `Resources.Category`, `Activities.Type`, `Availabilities.Status` — they reject both CLI and REST modification. Other standard picklists round-trip via `field.type: "StandardPicklist"` (preserve that type exactly; coercing to `Picklist` is rejected); picklist-value dependencies need the Pulse-only `POST /custom/vocabulary/dependency/entry` REST endpoint.
- **Boolean fields must carry `defaults.defaultValue`** (`true`/`false`) — the CLI rejects Booleans without one.
- **Boolean fields are always `required: true`**, even when the requirement says "optional" or "not required" — that is business wording; express it with `defaults.defaultValue`. The platform stores every Boolean as `required: true`, so a `required: false` file deploys once and then fails every redeploy (`Attempting to modify the following read-only attributes: /field/constraints/required`) while `--dryRun` still passes. A field already deployed that way is fixed by writing `required: true` (it matches the stored value). The validator rejects `required: false` on a Boolean.
- **Start every custom-field file from its golden** — copy `references/golden/<Type>.custom-field.json` (`MultiPicklist` for a multi-select Picklist), then change names and values. The goldens are `sked artifacts custom-field get` output, so they carry every key the platform returns for that type; the validator errors on any golden key a file leaves out. A JSON example in a ticket or sub-issue supplies values only, never the key set.
- **Always set `maxLength` on String, URL and TextArea** — omitted, the platform defaults it to **255 on all three, TextArea included**, so a notes field silently caps at 255 characters. TextArea's hard cap is 131,072; pick a deliberate value.
- **`precision >= scale` on Decimal**, always.
- **`constraints.unique` must be present as a boolean on every String / URL / Int / Decimal field** — a missing key is rejected (`field.constraints.unique must be a boolean value`); set `false` unless the field is a natural key (`true` is valid on all four). TextArea and Date accept a `unique` key but the platform drops it, so the field is never unique — the validator rejects `unique: true` on every other type rather than let it vanish silently.
- **A required single-select Picklist needs `constraints.defaults.defaultValue`** (one of its `allowedValues[].value`s) — without it the upsert fails with `Column … must have a default value`, even on a brand-new object. `defaultValue` is only the server-side insert default; the `allowedValues` entry marked `default: true` is what the web Create form pre-fills. The two are independent: they may differ, and no entry needs `default: true`. A required picklist that should start empty ("Select") keeps `defaultValue` and marks every entry `default: false`. Unlike `defaultValue`, `allowedValues[].default` can be changed after deploy.

## References (load on demand)

| Reference | Read when… |
|---|---|
| [`references/golden/`](references/golden/) | Authoring any field — one complete state file per authorable type, captured from a tenant. Copy it; never hand-write the key set. |
| [`references/field-types.md`](references/field-types.md) | Picking a field type — wire type, constraints, and gotchas per type (all 13 authorable + `Geolocation` / `StandardPicklist` retrieve-only variants). |
| [`references/standard-objects.md`](references/standard-objects.md) | Any standard object is mentioned by name, or a requirement entity might map to a standard object — **always check before proposing a custom object**. Catalog of all 49, grouped into 7 functional clusters. |
| [`references/tenant-auth.md`](references/tenant-auth.md) | Any `sked` CLI call against a tenant — alias-or-token resolution (interactive vs headless), and the `__type` GraphQL introspection recipe for referential checks. |
| [`references/review-checklist.md`](references/review-checklist.md) | The review phase — semantic checks the validator can't make. |

## CLI Surface

```bash
# Object CRUD
sked artifacts custom-object list   -a <alias>
sked artifacts custom-object get    -a <alias> --name <ObjectName> -o <outputdir>
sked artifacts custom-object upsert -a <alias> -f <state-file>
sked artifacts custom-object delete -a <alias> --name <ObjectName>

# Field CRUD (--objectName is the parent object)
sked artifacts custom-field list   -a <alias> --objectName <ObjectName>
sked artifacts custom-field get    -a <alias> --objectName <ObjectName> --name <FieldName> -o <outputdir>
sked artifacts custom-field upsert -a <alias> -f <state-file>
sked artifacts custom-field delete -a <alias> --objectName <ObjectName> --name <FieldName>
```

`-a <alias>` is the tenant alias from `sked tenant list`. Never default it silently — resolve
auth per `references/tenant-auth.md`.

When the user asks to deploy or push the model to a tenant, run no `sked` command yourself, not
even `sked tenant list`. Point them to `/object-models:deploy`, which owns the alias check, the
validation gates and the upserts.

## Workspace Layout (in the consuming project)

```text
<project>/                                    # CX project root = sked package root (holds skeduloPackage.json)
├── skeduloPackage.json
├── SPEC.md                                   # data-model spec, feature checklist
└── src/object-model/
    ├── custom-objects/
    │   └── <ObjectName>.custom-object.json
    └── custom-fields/
        └── <ObjectName>/                     # one subdirectory per object
            └── <ObjectName>-<FieldName>.custom-field.json
```

This matches the canonical CX project templates (`CXPulseProjectTemplate` /
`CXProjectTemplateExample`), so the whole project deploys via `sked package deploy local -p .`
from the root as well as per-artifact upserts. The `<ObjectName>-<FieldName>.custom-field.json`
naming mirrors what `sked artifacts ... get` emits, so files round-trip cleanly.

## Custom Object State File

```json
{
  "metadata": { "type": "CustomObject" },
  "name": "AccountNotes",
  "label": "Account Note",
  "description": "Notes attached to an Account"
}
```

All four keys are required (`description` may be `""`). The file is named after the `name`:
`src/object-model/custom-objects/AccountNotes.custom-object.json`.

**Its mandatory paired `Name` field** (see Guardrails) lives at
`src/object-model/custom-fields/<ObjectName>/<ObjectName>-Name.custom-field.json`:

```json
{
  "metadata": { "type": "CustomField" },
  "objectName": "AccountNotes",
  "name": "Name",
  "field": {
    "type": "String",
    "description": "Display name for this record",
    "display": { "label": "Name", "order": 0, "isAlert": false, "showIf": null,
                 "showOnDesktop": true, "showOnMobile": true,
                 "editableOnMobile": true, "requiredOnMobile": true },
    "constraints": { "required": true, "unique": false, "accessMode": "ReadWrite", "maxLength": 255,
                     "defaults": { "defaultValue": "Untitled" } }
  }
}
```

If a deterministic identifier like `VAC-0001` is required, generate it in a Triggered Action or
upstream integration — the platform will not fill it.

## Custom Field State File — Shared Skeleton

Every custom field shares this skeleton, with per-type extras layered into `field.constraints`,
`field.relationship`, or `field.allowedValues`. It shows the shape only — author from the
type's golden in [`references/golden/`](references/golden/), which carries the per-type keys
too (`unique`, `maxLength`, `precision`/`scale`, …):

<!-- validator: skip — template with placeholders; the goldens are the authoring source -->
```json
{
  "metadata": { "type": "CustomField" },
  "objectName": "<ParentObjectName>",
  "name": "<FieldName>",
  "field": {
    "type": "<FieldType>",
    "description": "",
    "display": {
      "label": "<Field Label>",
      "order": 0,
      "isAlert": false,
      "showIf": null,
      "showOnDesktop": false,
      "showOnMobile": false,
      "editableOnMobile": false,
      "requiredOnMobile": false
    },
    "constraints": {
      "required": false,
      "accessMode": "ReadWrite"
    }
  }
}
```

### `display` block

| Key | Type | Notes |
|---|---|---|
| `label` | string | Required — human-readable label shown in UI |
| `order` | int | Display order; lower = earlier |
| `isAlert` | bool | Renders with alert styling when true |
| `showIf` | string\|null | Conditional-display expression (see below) |
| `showOnDesktop` / `showOnMobile` | bool | Default visibility on Pulse Web / Skedulo Plus |
| `editableOnMobile` / `requiredOnMobile` | bool | Mobile edit/required flags |

`showIf` is a string expression evaluated against the record — supports `==`, `!=`, `&&`, `||`,
parentheses, string and boolean literals (e.g. `"Priority == 'High' || Priority == 'Critical'"`).
Referenced fields must exist on the same object. It fires client-side only — server-side
cross-field rules need a Triggered Action.

### `constraints` block

| Key | Valid on | Notes |
|---|---|---|
| `required` | all except HasMany | Mandatory at insert/update — see Guardrails for the default requirement. Boolean: always `true` |
| `accessMode` | all except HasMany | `"ReadWrite"` or `"ReadOnly"`. `required: true` + `ReadOnly` needs a `defaults.defaultValue` or inserts are impossible |
| `defaults.defaultValue` | scalar types | Server-side default at insert; type must match `field.type` exactly (`Boolean` → bool, `Int` → integer, `Decimal` → number, text types → string, `Date` → `"2026-05-22"`, `Datetime` → `"2026-05-22T12:00:00Z"`, `Time` → `"HH:MM[:SS]"`, single Picklist → an `allowedValues[].value`, independent of the `default: true` form pre-fill). Read-only once deployed |
| `unique` | String, URL, Int, Decimal | Mandatory boolean on these types (see Guardrails) |
| `maxLength` | String, TextArea, URL | Always set it. Omitted, all three default to 255; TextArea cap 131,072 |
| `precision` / `scale` | Decimal | Total digits / digits after decimal; `precision >= scale` |

## The 13 Field Types (+2 retrieve-only)

| Type | Wire type | Typical use / key extras |
|---|---|---|
| String | `String` | Short text; `maxLength` default 255 |
| TextArea | `TextArea` | Long text; `maxLength` default 255 (set it), hard cap 131,072; never unique |
| URL | `URL` | Format-validated at insert; `maxLength` default 255; `unique` mandatory |
| Int | `Int` | 64-bit signed integer |
| Decimal | `BigDecimal` | `precision` + `scale` (money: 10/2 or 18/2) |
| Boolean | `Boolean!` | Always on the wire; default mandatory |
| Date | `LocalDate` | Calendar date |
| Datetime | `Instant` | UTC on the wire; UI renders user timezone |
| Time | `LocalTime` | Wall-clock, no timezone |
| Picklist (single) | `String` | `multipleAllowed: false` + `allowedValues` (`value`/`label`/`active`/`default` per entry; soft-deprecate with `active: false`) |
| Picklist (multi) | `[String!]` | `multipleAllowed: true`; multiple defaults allowed |
| Lookup | object + `<Name>Id: ID` scalar | `relationship.targetObjectName`; name it the singular of the target (`Account` → `Accounts`) |
| HasMany | `[<Child>!]!` | `relationship.targetObjectName` + `targetObjectIdFieldName`; NO `constraints`; name plural, `display.label` singular (the related-list UI already pluralises) |
| Geolocation *(retrieve-only)* | — | Standard objects only; custom `Geolocation` is rejected — use two `Decimal` fields; query via `GeoLatitude`/`GeoLongitude` |
| StandardPicklist *(retrieve-only)* | `String` | Emitted by `get` on an existing standard-object picklist; preserve the type exactly on round-trip |

The complete state file for every authorable type is in
[`references/golden/`](references/golden/); per-type constraints and gotchas are in
[`references/field-types.md`](references/field-types.md) — read the relevant section before
authoring a field type for the first time in a session.

## Common Patterns

### Custom field on a standard object ("overlay")

You only write the custom-field state file — the parent (`Jobs`, `Resources`, …) is
platform-managed. Internally the platform calls this a `DataSchemaFieldOverlay` (HasMany:
`DataSchemaRelationshipOverlay`) — those names surface in deploy error codes (see
`commands/deploy.md` Step 6b for the fix crib). Overlays are tenant-wide: test in a non-prod
tenant first.

### Audit timestamps

Pulse auto-manages `UID` (primary key — never settable), `CreatedDate`, `LastModifiedDate`,
`CreatedBy`/`CreatedById`, `LastModifiedBy`/`LastModifiedById`. Do NOT model these as custom
fields; custom audit needs (e.g. `ResolvedAt`) use a `Datetime` field.

### Parent-with-children (the full Lookup + HasMany pair)

To make `Account → Notes` navigable both ways (`note.Account.Name` and `account.Notes[]`),
author FOUR state files, deployed in this order:

1. `custom-objects/AccountNotes.custom-object.json` — the child object
2. `custom-fields/AccountNotes/AccountNotes-Name.custom-field.json` — mandatory natural key (without it, step 3's Lookup target is unusable)
3. `custom-fields/AccountNotes/AccountNotes-Account.custom-field.json` — Lookup → `Accounts` (auto-derives the `AccountId` scalar)
4. `custom-fields/Accounts/Accounts-Notes.custom-field.json` — HasMany → `AccountNotes` with `targetObjectIdFieldName: "AccountId"`

Reverse the order and step 4 fails — the HasMany can't bind to a Lookup scalar that doesn't
exist yet. Per-shape JSON for steps 3–4 is in `references/field-types.md` §12–13.

### Money

Decimal precision 18 / scale 2 for amounts beyond 100M; 10 / 2 otherwise. Document the choice in
SPEC.md Implementation Notes.

## Skedulo for Salesforce note

If the workspace is a **Skedulo for Salesforce** project (presence of `force-app/` +
`sfdx-project.json`), Salesforce is the master data model. You do NOT create Pulse custom
objects — the SF object is created in `force-app/main/default/objects/`, then **registered** in
Pulse via:

```text
Pulse Web → Settings → Data management → Custom fields → Select object → Add → register each field
```

Three things engineers routinely miss on SF-master projects — flag them in SPEC.md and the
deployment checklist:

1. **Registration is mandatory before GraphQL works.** The connector does NOT auto-map SF objects/fields into the Pulse GraphQL schema — until a field is registered, any Pulse-side Connected Function, Triggered Action, MEX form, or GraphQL query referencing it fails with "field not found".
2. **Registration is per-environment.** Registering in sandbox does NOT propagate — repeat the flow in each Pulse environment (sandbox, UAT, production). Plan it as a deployment-checklist row.
3. **Pulse GraphQL naming differs from SF API naming.** `sked_AccountNote__c` exposes as `sked_AccountNote` (the `__c` drops); `Notes__c` → `Notes`; SF `Id` → Pulse `UID`. Confirm in the target sandbox — connector versions vary.

Determine the flavour before authoring — if ambiguous, ask via `AskUserQuestion` at session
start. For SF-master projects, JSON state files may mirror the registered SF fields for
reference, but they don't get deployed via `sked artifacts upsert`; `/object-models:deploy`
detects `force-app/` and emits a registration reminder.

## Authoring Workflow Recap

1. **Reuse-check** every requirement entity against `references/standard-objects.md` before proposing any custom object
2. **Plan** the model (objects, fields, lookups, picklists, constraints) in SPEC.md before writing JSON
3. **Author** state files under `src/object-model/` — every custom object with its paired `Name` field
4. **Validate**: `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/validate_object_models.py" --workspace .` must exit 0 (a `PostToolUse` hook also lints each Write/Edit as you go)
5. **Review** against `references/review-checklist.md` (semantic checks the validator can't make)
6. **Deploy** explicitly: `/object-models:deploy --alias <alias>`
7. **Verify** in Pulse Web → Settings → Data management

### After deploy — Platform Pages auto-generate

Once a custom object lands in the tenant, Skedulo automatically generates four default Platform
Pages for it (`-create`, `-edit`, `-view`, `-list`), rendered from the state files' display
metadata — no further action needed for a working admin UI. For a customised page, go to
**Pulse Web → Settings → Developer tools → Platform pages** and **duplicate** the
system-generated page rather than editing it directly.
