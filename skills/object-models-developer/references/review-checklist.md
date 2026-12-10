# Object Models Review Checklist

The single checklist for reviewing object-model artifacts — used by the build agent's review
phase and `/object-models:review`.

Two deterministic gates own what they can prove, so don't re-derive either:
`scripts/validate_object_models.py` for per-file structure, and `scripts/validate_relationships.py`
for the workspace-local relational rules (a custom object's paired `Name`, and HasMany bindings whose
target is in this workspace). Both run at review **and** at deploy, so don't re-verify their findings by eye.

Everything below is what neither can decide — it needs SPEC.md, or tenant context via MCP. In
particular: whether a Lookup target that is **not** in this workspace actually exists on the tenant,
and whether the deploy order is right given what the tenant already has.

## Modelling

- Object names are plural. The validator only warns on a singular name (`warning: object … should
  be plural`) because it can't tell `Staff` from `CPTCode` — decide each warning here. Casing, file
  names and directories are already enforced by the validator.
- Every entry in `src/object-model/naming-exceptions.json` names something already deployed to a
  tenant under that name; a new artifact is never an exception
- Standard-object reuse was considered: every requirement entity was checked against
  `references/standard-objects.md`, and each custom object has a one-line justification in
  SPEC.md for why no standard object covers it
- Every custom field was started from its type's golden (`references/golden/<Type>.custom-field.json`).
  The validator already errors on a missing golden key; judge the values: each String / URL /
  TextArea `maxLength` is a deliberate size for the data, not a leftover. A TextArea at 255 is
  almost always a notes field that will truncate
- Each paired `<Object>-Name.custom-field.json` is well-shaped: String, `required: true`,
  `unique: false`, sensible `maxLength`, non-blank default. (That the file *exists* at all is
  proven by `validate_relationships.py` — judge its contents, don't re-check its presence.)
- No custom field on a standard object shadows a known platform field (`Jobs.Start`,
  `Jobs.End`, `Accounts.Name`, audit fields, `UID`, …) — if unsure, flag for human verification
  rather than blocking

## Relationships

- Every Lookup `relationship.targetObjectName` resolves: a workspace custom object, a standard
  object, or present on the tenant via `__type` introspection (`references/tenant-auth.md`) —
  remember `--dryRun` passes dangling targets
- HasMany bindings whose child is **outside** this workspace resolve to a real Lookup on that
  child pointing back at THIS parent — `validate_relationships.py` already proves the in-workspace
  ones, but a child that lives only on the tenant needs `__type` introspection
- Multiple HasMany to the same child use distinct `targetObjectIdFieldName`s
- A deploy-order plan for relationships exists in SPEC.md: parent object → child object → child
  Lookup → parent HasMany
- No circular required-Lookup pairs (insert deadlock)

## Display & round-trip

- `showIf` expressions reference fields that exist on the same parent object
- State files retrieved from existing standard-object picklists kept
  `field.type: "StandardPicklist"` (not coerced to `Picklist`)
- `validate_object_models.py --base <deployed ref>` passes after `git fetch` (read-only
  attributes: `SKILL.md` → Guardrails); outside a git repo, diff those attributes by hand
- A passing `--dryRun` is not proof that a redeploy works: it passes read-only constraint changes.
  For a field already on the tenant, compare the file's `field.type`, `multipleAllowed` and
  `constraints` with `sked artifacts custom-field get --objectName <O> --name <F> -a <alias>`.
  Every Boolean is `required: true` (the validator rejects `false`; SPEC.md wording such as
  "not required" maps to the default value, not to `required`)

## Picklist defaults

- A required single-select picklist carries `constraints.defaults.defaultValue` (the insert
  default). The `default: true` entry is the Create-form pre-fill and may differ from it; a
  picklist meant to start empty ("Select") has every entry `default: false`

## Consistency & handoff

- Every SPEC.md feature marked `[x]` has a matching file on disk, and every file on disk maps to
  a feature (no orphans); field types in JSON match the SPEC descriptions
- Post-deploy admin steps are planned for new custom objects: permission-set object/field access
  and (if the tenant uses RAP) a Record Access Policy rule — noted in SPEC.md or the handoff
- Skedulo-for-Salesforce workspaces (`force-app/` present): registration steps documented per
  environment instead of Pulse deploy artifacts
