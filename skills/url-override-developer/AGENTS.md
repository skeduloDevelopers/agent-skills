# Skedulo Pulse URL Overrides

Define, edit, review, and deploy URL overrides: web-app path redirects and the post-login landing page.

## Use this skill when

- Sending a standard Skedulo URL to a custom Horizon page or a Page Builder page
- Changing the page users land on after login (`from: ":landingPage"`)
- Fixing legacy `/l/<object>/<UID>/<tab>` routes that crash after Page Builder is enabled
- Creating or editing a `*.url-override.json` state file, or running `sked artifacts url-override`

## Key rules

- `name` is the slug of `from` (drop the leading `/`, non-alphanumeric runs become `-`, keep case) and is always set; the file is `<name>.url-override.json`
- `from` and `to` start with `/`; only `from` may be `:landingPage`, and a tenant has one
- The slug is the key: `/a_b` and `/a-b` overwrite each other, and `/landingPage` overwrites the landing page
- Changing `from` creates a new override; delete the old name first
- Every `:param` in `to` must appear in `from`
- List the tenant's overrides before writing, and never overwrite one silently; deploy with `upsert`

## Example

```json
{
  "metadata": { "type": "UrlOverride" },
  "name": "l-accounts-accountID-overview",
  "from": "/l/accounts/:accountID/overview",
  "to": "/p/accounts/:accountID/overview"
}
```
