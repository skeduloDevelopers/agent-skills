---
name: url-override-developer
description: This skill enables Claude to define, edit, review, and deploy Skedulo Pulse URL overrides (the `UrlOverride` artifact, `sked artifacts url-override`). A URL override redirects one web-app path to another, or sets the post-login landing page. Use it to send a standard Skedulo URL to a custom Horizon page, to change the landing page, or to fix legacy `/l/` object tab routes that crash after Page Builder is enabled.
---

# Skedulo Pulse URL Overrides Skill

A **URL override** redirects a path in the Skedulo web app to another path. When a user opens the
`from` path, the web app sends them to the `to` path. The reserved `from` value `:landingPage` sets
the page users land on after login. Overrides are managed in **Pulse Web > Settings > Developer
tools > Page URL overrides** and through the `sked artifacts url-override` CLI surface. The tenant
stores them as one list in its org preferences, so every override shares one namespace: its slug.

## Goal

Produce deploy-ready URL-override artifacts: one valid `<name>.url-override.json` state file per
override under `src/url-overrides/`, tracked in SPEC.md, planned against the tenant with
`scripts/plan_url_overrides.py`, and reviewed against `references/review-checklist.md`.

## Guardrails

Platform rules you can't discover from the workspace. Each is stated once here; the rest of the
plugin points here. `references/sources.md` cites the source of each rule.

- **`name` is the slug of `from`, and you always set it.** The slug drops the leading `/`, turns
  every run of characters other than letters and digits into one `-`, trims `-` from both ends, and
  keeps case: `/l/accounts/:accountID/overview` gives `l-accounts-accountID-overview`, and
  `:landingPage` gives `landingPage`. A `name` that differs is rejected with 400. A file without
  `name` is rejected by `sked package deploy` (`Missing param name`), and a nameless `upsert` fails
  with a conflict once the route exists. Name the file `<name>.url-override.json`.
- **The slug is the key, so different paths can collide.** `/a_b`, `/a-b` and `/a/b/` all slug to
  the same name, and the second upsert silently replaces the first route. `from: "/landingPage"`
  replaces the tenant's `:landingPage` override the same way.
- **You cannot change `from` on an existing override.** Changing `from` changes the name, so the
  deploy creates a new override and the old route stays on every tenant. Delete the old one with
  `sked artifacts url-override delete --name <old-name>`, then upsert the new file.
- **`from` and `to` start with `/`**, have no spaces and no empty segments (`//`), and use only
  letters, digits and `- # % _ ? & : = .`. `from` may instead be exactly `:landingPage`; `to` may
  not. `?` and `#` are fine in `to` (`/p/jobs/:jobID?tab=notes#top`).
- **One `:landingPage` per tenant.** A second `create` returns 409; an `upsert` replaces it.
- **Route parameters carry from `from` into `to`.** `:accountID` in `from` fills `:accountID` in
  `to`. A parameter that appears only in `to` is accepted by the API but redirects to the literal
  text, so the validator rejects it.
- **Use `upsert`.** `create` and `update` are deprecated, and `create` returns 409 on an existing
  route.
- **Never overwrite a tenant override silently.** Run `sked artifacts url-override list` and
  `scripts/plan_url_overrides.py` before writing; every UPDATE, REPLACE, COLLIDE or DELETE it reports needs
  the user's decision.

The plugin's `PostToolUse` hook runs `scripts/validate_url_overrides.py` after every Write/Edit of a
state file. The edit is already on disk: the hook reports any rule above that the file breaks, and
the file must be corrected. Full-workspace validation still gates every deploy.

## State File

```json
{
  "metadata": { "type": "UrlOverride" },
  "name": "l-accounts-accountID-overview",
  "from": "/l/accounts/:accountID/overview",
  "to": "/p/accounts/:accountID/overview"
}
```

| Key | Required | Notes |
|---|---|---|
| `metadata.type` | yes | Exactly `"UrlOverride"` |
| `name` | yes in practice | Slug of `from` (see Guardrails). `get` always returns it |
| `from` | yes | Path to redirect, starting with `/`, or `:landingPage` |
| `to` | yes | Path to redirect to, starting with `/` |

No other keys exist; the validator warns on unknown ones.

### Landing page

```json
{
  "metadata": { "type": "UrlOverride" },
  "name": "landingPage",
  "from": ":landingPage",
  "to": "/console/vertical-swimlane"
}
```

Without this override, users land on the calendar view (`/console/calendar`). On some tenants a
`landingPage` override already exists by default: retrieve it before writing one.

## CLI Surface

```bash
sked artifacts url-override list   -a <alias> [--json]              # name, from, to of every override
sked artifacts url-override get    -a <alias> --name <name> -o <dir> # writes <name>.url-override.json
sked artifacts url-override upsert -a <alias> -f <state-file>       # create or replace by slug
sked artifacts url-override delete -a <alias> --name <name>         # remove one override
```

**Always require the user to pass the alias explicitly**, or use the headless token path in
`references/tenant-auth.md`; never default silently.

## Known platform issue: package deploys can drop new overrides

When one `sked package deploy local` or `registered` adds more than one **new** override, the
tenant can save only one of them, and the CLI still prints `Deploying N UrlOverride...
Deployment Successful!`. Existing overrides are unaffected, and each redeploy saves one more of the
missing ones. `--dryRun` plans them all, so it cannot catch this; per-file `upsert` is not affected.

- Always verify after a deploy: `sked artifacts url-override list -a <alias> --json`, then
  `scripts/verify_url_overrides.py --workspace . --tenant <list.json>` (exit 1 names each missing
  or different override). `/url-override:deploy` does this and redeploys until all are saved.
- Consuming projects that deploy in CI (`sked package deploy local` / `registered`) must add the
  same post-deploy `url-override list` check, and fail or redeploy when an override is missing,
  rather than trusting the CLI's success message.

## Workspace Layout (in the consuming project)

```text
<project>/                                   # sked package root (holds skeduloPackage.json)
├── skeduloPackage.json
├── SPEC.md
└── src/
    └── url-overrides/                       # one file per override
        ├── l-accounts-accountID-overview.url-override.json
        └── landingPage.url-override.json
```

`sked package deploy local` picks up `*.url-override.json` from any folder under the package root,
not only `src/`, so the validator's package checks (one landing page, no shared slug) scan the whole
package (skipping `node_modules` and dot-folders). Never leave retrieved copies beside the package:
they deploy too. In a package
deploy, overrides install after pages, templates, components and config variables, so a page they
point at exists first.

## Choosing `to`

| Target | `to` path |
|---|---|
| Page Builder record page | `/p/<object>/:<object>ID[/<tab-route>]`, e.g. `/p/accounts/:accountID/overview` |
| Page Builder list page | `/p/<object>`, e.g. `/p/accounts` |
| Custom Horizon page | `/platform/page/<slug>`, with params as a query: `/platform/page/account-view?uid=:accountID` |
| Standard web-app page | Its path, e.g. `/console/vertical-swimlane` |

`<object>` is the object name in kebab case (`shift-types` for `ShiftTypes`). When `to` targets
`/platform/page/<slug>` and no `HorizonPage` with that slug is in the package, the validator warns:
confirm the page exists on the tenant with `sked artifacts horizon-page list`.

## Recipe: legacy routes after Page Builder is enabled

When Page Builder is on, the web app redirects only `/job/<UID>` and `/resources/<UID>` to their
`/p/...` pages. Other legacy record routes, such as `/l/accounts/<UID>/overview` opened from global
search, still open the legacy shell, and the page shows "Something went wrong" (for a real record:
"Multiple components on this page failed to load"; the console can show `useAppShellDrawer must be
used within an AppShell`). Fix it with one override per legacy route:

1. List what the tenant already has: `sked artifacts url-override list -a <alias>`.
2. Find the legacy routes users reach. Open the record from global search and note the URL; the
   pattern is `/l/<object>/<UID>/<tab>`, and `overview` is the default tab.
3. For each object and tab without an override, write
   `/l/<object>/:<object>ID/<tab>` to `/p/<object>/:<object>ID/<tab>`:

```json
{
  "metadata": { "type": "UrlOverride" },
  "name": "l-contacts-contactID-overview",
  "from": "/l/contacts/:contactID/overview",
  "to": "/p/contacts/:contactID/overview"
}
```

   When the Page Builder page has no tab with that route, it opens its default tab, so the redirect
   still lands on the record.
4. Plan, review and deploy, then open the record from global search again to confirm the Page
   Builder page loads.

## Common Patterns

- **Replace a standard page with a custom page**: `from` is the standard path, `to` is
  `/platform/page/<slug>` or a `/p/...` page.
- **Move a route**: delete the old override by name, then upsert the new file (see Guardrails).
- **Remove a redirect**: `sked artifacts url-override delete --name <name>`; deploys never delete.
