# Page Builder

Author the `content.json` (PageConfiguration) that a Skedulo Horizon Page Builder template renders.

## Use this skill when

- Building a list, detail, or create page from Page Builder components
- Building or changing a Page Builder V2 (mortar) page
- Adding tabs, headers, field layouts, or related lists to a page
- Configuring an inline `listConfig`: columns, ordering, sorting, `depth`
- Writing Nunjucks column templates or component properties
- Embedding a registered React component via Page Builder JSON

## Key rules

- `id` matches the HorizonPage `slug` (see SKILL.md **Page URLs**)
- `template` is `tabs` or `header-body`; `type` is `object_record`, `list`, `create`, or `custom`
- Object properties use the schema's exact casing (`JobStatus`, not `Status`) — verify every field
  and relationship path against the GraphQL schema, because unverified fields render empty with no
  error
- Inline `listConfig.columns` is a **map** of id → `{title, template}`, never the
  `HorizonListConfig` artifact's array shape
- `relationshipResolution.allow` must whitelist **every level** of a nested path
  (`JobAllocations`, `JobAllocations.Resource`, `JobAllocations.Resource.Name`) — a missing level
  silently yields empty output, even at higher `depth`, when the list inherits the default
  `HorizonListConfig`
- Use the lowest `depth` that satisfies the columns; default to `1`
- The component is `Container`, not `LayoutContainer`
- `RelatedList` uses `queryOverrides` (not `queryOverride`); a property neither it nor the list
  view reads, such as `quickFilters`, is ignored silently
- Dates use `date(format)`; for a record's time zone, convert with `date("tz", <field>)` first
- Page Builder V2 (mortar) renders the same `content.json` with a different component set and a
  subset of Nunjucks: read the SKILL.md "Page Builder V2" section and `references/page-builder-v2.md`
  first, and test every page in both renderers
- On a nested component, put `showIf` in `properties.showIf`; the classic renderer reads only that
  place below tab level
- To inherit the default `HorizonListConfig`, omit `listConfig`; `{}` does not inherit
- For the `HorizonPage` / `HorizonTemplate` artifact schemas, see `horizon-page-developer`
