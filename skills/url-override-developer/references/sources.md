# Sources

Where each Guardrail and fact in `SKILL.md` comes from. "Tenant test" means it was observed with
`sked` CLI 5.1.7 on a Pulse dev tenant on 2026-12-08, with scratch overrides deleted afterwards.

| Fact | Source |
|---|---|
| State file `{"metadata":{"type":"UrlOverride"},"name","from","to"}`, `.url-override.json` extension; `from` starts with `/` or is `:landingPage`; `to` starts with `/`; one `:landingPage` per tenant | docs.skedulo.com, CLI command reference > artifacts > url-override (`/developer-guides/cli/command-reference/artifacts/url-override/`) |
| Commands `list`, `get --name`, `upsert`, `delete --name`; `create` and `update` deprecated | `sked artifacts url-override --help` |
| Slug rule: drop leading `/`, replace runs of non-alphanumerics with `-`, trim `-`, keep case | Platform source; tenant test (`/zz/Test_Case/:fooID/` gave `zz-Test-Case-fooID`) |
| `name` different from the slug returns 400 (`Name '<x>' does not match '<slug>' derived from 'from' path`) | Platform source; tenant test |
| Changing `from` on an existing name returns 400 on `update`; a new `from` is a new name | Platform source |
| `create` on an existing slug returns 409, including a second `:landingPage` | Platform source; tenant test |
| A nameless `upsert` fails with the create conflict once the route exists | Tenant test |
| `sked package deploy` rejects a file without `name` (`Missing param name`) | Tenant test (`sked package deploy local --dryRun`) |
| Upsert keys by slug: a different `from` with the same slug replaces the route (`/a_b` then `/a-b`) | Platform source; tenant test |
| `from: "/landingPage"` replaces the `:landingPage` override | Platform source; tenant test |
| Allowed characters `A-Za-z0-9 - # % _ ? & : = .`, no spaces, no `//` | Platform source; tenant test (space and missing `/` rejected) |
| A `:param` only in `to` is accepted by the API | Tenant test |
| Install order: `UrlOverride` comes after HorizonPage, HorizonTemplate and ConfigVariable | Platform source |
| Packages pick up `*.url-override.json` from any folder under the package root, not only `src/` | Platform source; tenant test (dry-run found files under `src/other/` and in a `got/` folder beside `src/`) |
| A package deploy on an existing route shows `UPDATE` with a diff | Tenant test (`sked package deploy local --dryRun`) |
| Default landing page is the calendar view; admin UI at Settings > Developer tools > Page URL overrides | docs.skedulo.com, Reroute standard Skedulo URLs with page overrides |
| Page Builder redirects only `/job/<UID>` and `/resources/<UID>` to `/p/...` | docs.skedulo.com, Enable Page Builder (URL behaviour) |
| `/p/<name>`, `/p/<name>/<uid>[/<route>]` Page Builder URLs | `horizon-page` plugin, `page-builder` skill (Page URLs) |
| Custom Horizon pages live at `/platform/page/<slug>` | `horizon-page` plugin, `horizon-page-developer` skill |
| Legacy `/l/<object>/<UID>/overview` crashes Page Builder components without an override; fixed by `/l/<object>/:<object>ID/overview` to `/p/<object>/:<object>ID/overview` | Tenant test: with the override, `/l/accounts/<uid>/overview` landed on `/p/accounts/<uid>/` (default tab); without it, the legacy route stayed and showed "Something went wrong" |
| Some tenants carry a default `landingPage` override | `tenant-migration` plugin, `references/cli-artifact-types.md` |
