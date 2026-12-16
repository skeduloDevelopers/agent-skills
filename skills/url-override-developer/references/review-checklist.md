# URL Override Review Checklist

The single checklist for reviewing URL-override state files. The build agent's review phase and
`/url-override:review` both use it. Run the validator first; its errors are Critical and block
deploy.

## Validator (Critical)

- `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/validate_url_overrides.py" --workspace .` exits 0
- That covers: `metadata.type`, `name` equal to the slug of `from`, the filename, leading `/`,
  allowed characters, one `:landingPage`, no shared slug in the package, no `/landingPage` path,
  and no `:param` in `to` (path, or a whole query value such as `?uid=:id`) that `from` lacks

## Tenant and history (Critical)

- `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/plan_url_overrides.py" --workspace . --base <base-branch>` shows no DELETE, or each DELETE is
  listed in SPEC.md with the delete command to run on every tenant. A DELETE means a file's `from`
  changed or the file was removed: the old override stays on the tenant until someone deletes it
- When an alias or token is available, `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/plan_url_overrides.py" <target> --tenant <list.json>` shows no UPDATE, REPLACE or COLLIDE
  the user hasn't approved. `<target>` is the named file for `/url-override:review <name>`, else `--workspace .`. REPLACE means a tenant route with another `from` holds this slug

## Known platform issue: package deploys can drop new overrides (Critical)

A package deploy that adds more than one new override can save only one of them while printing
`Deployment Successful!`; the dry run cannot catch it.

- After any deploy, `sked artifacts url-override list -a <alias> --json` piped through
  `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/verify_url_overrides.py" --workspace . --tenant -` exits 0.
  A MISSING name means redeploy and check again
- A project that deploys in CI (`sked package deploy local` / `registered`) has a post-deploy
  `url-override list` check that fails or redeploys when an override is missing

## Intent

- Each override's purpose is in SPEC.md (Page Builder legacy route, custom page, landing page)
- `to` points at a page that exists: a `/p/...` Page Builder page for the object, a `HorizonPage` in
  the package or on the tenant for `/platform/page/<slug>`, or a standard web-app path
- Route parameters keep their meaning: `:accountID` in `from` lands where the target page expects
  the record UID
- No override sends a path to itself or into a chain (`A` to `B`, `B` to `C`)
- A Page Builder legacy-route fix covers every tab users reach, not only `overview`

## SPEC.md consistency

- Every override marked complete in SPEC.md has a matching file on disk
- Every file on disk is accounted for in SPEC.md
- Tenant overrides found in Phase 1 that the package does not own are listed, untouched
