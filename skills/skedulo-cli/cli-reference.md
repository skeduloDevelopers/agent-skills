# Skedulo CLI Command Reference

## Tenant Commands

| Command | Flags | Needs `-a` |
|---------|-------|------------|
| `sked tenant login web` | `--json`, `-a`, `-d`, `-t`, `-l`, `-u` | Optional (sets alias for new login) |
| `sked tenant login access-token` | `--json`, `-a`, `-l`, `-d` | Optional |
| `sked tenant list` | `--json`, `--columns`, `-x`, `--filter`, `--output`, `--sort` | No |
| `sked tenant display` | `--json`, `-a`, `-r`, `-p` | Yes |
| `sked tenant set-default` | `--json`, `-a` (required) | Yes (required) |
| `sked tenant logout` | (none documented) | No |

## Artifact Commands

All artifact commands follow: `sked artifacts <type> <operation> [flags] -a <alias>`

### Operations by Type

| Type | Stage | get | list | upsert | delete | Identifier |
|------|-------|-----|------|--------|--------|------------|
| automation | Alpha | Yes | Yes | Yes | Yes | `--name` |
| config-variable | GA | Yes | Yes | Yes | Yes | check `--help` |
| custom-agent | Alpha | Yes | Yes | Yes | Yes | check `--help` |
| custom-field | GA | Yes | Yes (`--objectName` required) | Yes | Yes | `--name` + `--objectName` |
| custom-object | GA | Yes | Yes | Yes | Yes | `--name` |
| form-builder | GA | Yes | Yes | Yes | Yes | check `--help` |
| function | GA | No | Yes | Yes | Yes | `--name` |
| horizon-custom-action | Beta | Yes | Yes | Yes | Yes | check `--help` |
| horizon-list-config | Beta | Yes | Yes (`--objectName` required) | Yes | Yes | `--name` + `--objectName` (`DEFAULT_LIST` is the object's default list) |
| horizon-page | GA | Yes | Yes | Yes | Yes | `--slug` |
| horizon-template | GA | Yes | Yes | Yes | Yes | `--name` |
| horizon-tenant-config | Beta | Yes | Yes | Yes | Yes | none (one per tenant) |
| mobile-extension | GA | Yes | No | Yes | Yes | `--defId` |
| public-page | Beta | No | Yes | Yes | Yes | `--name` |
| record-access-policy | Beta | Yes | Yes | Yes | Yes | check `--help` |
| standard-object-override | Beta | Yes | Yes | Yes | Yes | check `--help` |
| triggered-action | GA | Yes | Yes | Yes | Yes | `--name` |
| url-override | GA | Yes | Yes | Yes | Yes | check `--help` |
| user-role | GA | Yes | Yes | Yes | Yes | `--name` |
| web-extension | GA | No | No | Yes | Yes | `--name` |
| webhook | GA | Yes | Yes | Yes | Yes | `--name` |

Beta and Alpha types only appear on tenants that have them enabled. Automation, custom-field, custom-object, public-page, record-access-policy and standard-object-override are Pulse-only. If a type's commands are missing, run `sked artifacts update-descriptors -a <alias>` to refresh the list for the tenant.

### Common Artifact Flags

| Flag | Used on | Purpose |
|------|---------|---------|
| `-a <alias>` | All artifact commands | Target tenant (REQUIRED) |
| `-f <file>` | upsert, create, update | Path to artifact JSON file |
| `-o <dir>` | get | Output directory |
| `-w <seconds>` | upsert, delete | Wait timeout (default: 900s) |
| `--json` | All commands | JSON output to stdout |
| `--name <value>` | get, delete, upsert | Artifact identifier |
| `--slug <value>` | horizon-page only | Page identifier (instead of --name) |
| `--objectName <value>` | custom-field, horizon-list-config | Required parent object name |

**Note:** `create` and `update` are deprecated on all artifact types. Use `upsert` instead.

## Function Commands (Local Dev)

| Command | Flags | Needs `-a` |
|---------|-------|------------|
| `sked function dev DIRECTORY` | `--json`, `-p`, `-f` | No (local only) |
| `sked function generate -n <name> -o <output>` | `--json` | No (local only) |

## Package Commands

| Command | Flags | Needs `-a` |
|---------|-------|------------|
| `sked package deploy local -p <path>` | `--json`, `-a`, `-v`, `-d` (dryRun), `-i` | Yes |
| `sked package deploy registered -p <name>` | `--json`, `-a`, `-v` (version), `--verbose`, `-i` | Yes |
| `sked package list` | `--json`, `-a`, `-q` | Yes |
| `sked package register -s <source>` | `--json` | No (irreversible!) |

## Web Extension Commands (Local Dev)

| Command | Flags | Needs `-a` |
|---------|-------|------------|
| `sked web-extension dev DIRECTORY` | `--json`, `-h` (host) | No (local only) |

## Log Commands

Requires CLI 5.1.2 or later. Run `--help` on each for flags.

| Command | Purpose |
|---------|---------|
| `sked logs triggered-action` | Execution logs for one triggered action, by name |
| `sked logs webhook` | Execution logs for one webhook, by name |
| `sked logs function` | Logs for a function |
| `sked logs tail` | Poll for new log entries as they arrive |
| `sked logs export` | Export logs for every artifact of a type |

## HTTP Command

Requires CLI 5.1.2 or later. `sked http <path> -a <alias>` sends a request to the tenant's API with the saved token attached, so there is no bearer token to copy.

| Flag | Purpose |
|------|---------|
| `-X` | HTTP method (GET, or POST when `-d` is set) |
| `-H "Key: Value"` | Request header, repeatable. A JSON body needs `-H "Content-Type: application/json"` |
| `-d` | Request body |
| `-o <file>` | Write the response body to a file |
| `-f` | Exit non-zero on a 4xx or 5xx response |
| `--json` | Structured output with status, headers and body |

## Artifact Descriptions

Understanding what each artifact represents helps you choose the right one to modify.

**Note:** Artifact availability is tenant-specific. Some types may be in alpha/beta with limited rollout — a type available on dev may not be on UAT. If a command fails unexpectedly, the type may not be enabled on that tenant.

| Artifact | What it is | Key detail |
|----------|-----------|------------|
| **custom-object** | Defines a data schema (like a database table) | Create objects before adding fields to them |
| **custom-field** | A field on a custom object (column on the table) | Types: String, Integer, Decimal, Date, DateTime, Time, Checkbox, Picklist, MultiPicklist, TextArea, URL, Lookup, Has-many |
| **function** | Server-side code that runs on Skedulo's platform (bundled) | JSON metadata + `source` directory with the actual code. Deploy the JSON file, not the directory |
| **horizon-page** | A pointer to a horizon-template — defines the page's name, slug, and published state | To change the page's **UI**, update the **horizon-template** instead |
| **horizon-template** | The actual UI component for a page (bundled) | Contains the React/TypeScript source code. This is what you modify to change what a page looks like |
| **web-extension** | A bundled UI artifact deployed into the Skedulo web app (bundled) | JSON metadata + `source` directory |
| **webhook** | A GraphQL subscription that pushes data to an external URL | The `query` field defines what data is sent; `url` is where it goes |
| **triggered-action** | Fires when data changes and calls a URL (usually a function) | Needs a function URL — discover it via `sked artifacts function list --json` |
| **public-page** | A publicly accessible page (bundled) | No authentication required to access |
| **mobile-extension** | Extends the Skedulo mobile app (bundled) | JSON metadata + `source` directory |
| **user-role** | Defines permissions for a group of users | Uses permission patterns with wildcard support (`skedulo.tenant.*`) |

**Bundled artifacts** (function, horizon-template, web-extension, public-page, mobile-extension) have a `source` field pointing to a directory containing the implementation. Always deploy using the JSON metadata file, not the source directory.

## Artifact JSON Schemas

**Do not use the examples below as templates for creating artifacts.** They are minimal reference for recognizing artifact structure only.

For complete, type-specific schemas (especially custom fields which vary by type): clone `https://github.com/skeduloDevelopers/SkeduloCLIExamples` and read the relevant examples. See "Look up artifact schemas" rule in SKILL.md.

**File naming convention:** `{name}.{artifact-type}.json`
