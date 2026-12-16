---
name: page-builder
description: Use when authoring or editing a Page Builder content.json for a Skedulo Horizon page — adding a tab, building a list page with custom columns, configuring ListView listConfig or relationshipResolution, or composing PageHeader, FieldLayout, RelatedList and Container components and their Nunjucks templates, or building a Page Builder V2 (mortar) page with RecordPageHeader, RecordDetailsSummary, mortar ListView, RelatedRecordsList, Section, Tabs, Accordion or SplitPane. Covers the PageConfiguration schema, the classic and V2 component libraries, V2 templating limits, and ResourceName casing. HorizonPage and HorizonTemplate artifact schemas live in the horizon-page-developer skill.
---

# Page Builder Skill

**Page Builder** is the declarative page system on the Skedulo Horizon platform. A Page Builder
page is defined by a **PageConfiguration** JSON (`content.json` inside a `HorizonTemplate`) that
composes registered UI components into a header + tabs layout — no React required.

This skill is the authoring reference for `content.json`: the PageConfiguration schema, the
component library, Nunjucks templating, and list configuration. Artifact schemas
(HorizonPage / HorizonTemplate) and flavor selection live in the `horizon-page-developer` skill.
Full-page examples live in [references/page-patterns.md](references/page-patterns.md).

> Page Builder is currently **open beta** — pre-GA, subject to change.

---

## Page Builder V2 (mortar)

Page Builder V2 is a new renderer and in-place editor for the same `content.json`. Its components
ship in the Breeze `mortar` package (`packageName: "mortar"`). The full V2 reference is
[references/page-builder-v2.md](references/page-builder-v2.md). Read it before you write or change
a V2 page.

- V2 reads and saves the same `page-builder-<slug>` templates, and honours `enableOverride`.
  Both renderers show a page that you deploy.
- An Administrator turns V2 on from a banner in the Configure panel. The choice is stored for that
  browser only, so test every page in both renderers.
- V2 resolves only a subset of Nunjucks in component properties. A filter without parentheses
  other than `| int` renders `''`, and `{% else %}`, `{% for %}` or any other block tag blanks the
  whole property. The reference lists the forms that work.
- `mortar/ListView` has its own properties (`baseFilter`, a `columns` array, `defaultSort`). Do not
  copy a classic `listview/ListView` `listConfig` into it.
- On `mortar/ListView`, `canSelect: true` also shows a Delete button, because `allowDelete` defaults
  to `true`. Set `allowDelete: false` to keep selection without Delete.

---

## Finding Object Fields and Relationships

Use the **GraphQL Schema MCP Server** to explore the data model before referencing any field:

- List objects and top-level fields: `mcp__plugin_horizon-page_graphql-schema__search_schema`
- Field details for a type: `mcp__plugin_horizon-page_graphql-schema__introspect_type`
  (e.g. `type_name: "Jobs"`)

This is the canonical source for exact field names (e.g. `JobStatus`, not `Status`), relationship
definitions (e.g. `JobAllocations → Resource`), and nested paths for
`relationshipResolution.allow`.

---

## PageConfiguration Structure

```json
{
  "id": "page-builder-job",
  "template": "tabs",
  "type": "object_record",
  "resourceName": "Jobs",
  "enableOverride": true,
  "sections": {
    "header": {
      "packageName": "page-builder",
      "component": "PageHeader",
      "properties": {
        "title": "{{ Name if Name != null else UID }}"
      }
    },
    "tabs": [
      {
        "name": "Details",
        "packageName": "page-builder",
        "component": "FieldLayout",
        "route": "details",
        "properties": {
          "displayMode": "showAll",
          "chromeless": false
        }
      }
    ]
  }
}
```

### Root properties

| Property | Type | Required | Notes |
|---|---|---|---|
| `id` | string | Yes | Match the HorizonPage `slug` (see **Page URLs**) |
| `template` | string | Yes | `"tabs"` or `"header-body"` — see table below |
| `type` | string | Yes | `"object_record"`, `"list"`, `"create"`, or `"custom"` |
| `resourceName` | string | Yes | Object display name (see **ResourceName Casing**); `""` for `type: "custom"` |
| `enableOverride` | boolean | No | Recommend `true` — Page Builder saves go to an override page instead of the base; see **Override templates** |
| `sections` | object | Yes | `header` (optional PageComponent) + `tabs` (required array) |

### Override templates

With `enableOverride`, a Page Builder save creates or updates an override page `<base slug>-override`.
Page Builder gives it no template name, so the tenant names its `HorizonTemplate`
`<base slug>-override-template`. For base page `page-builder-job`, the override template is
`page-builder-job-override-template`. The base template keeps the name it was deployed with.

Once the override exists, the tenant renders it instead of the base, so a later deploy of the base
template has no visible effect. To keep an admin's edits:

1. Retrieve the override with `sked artifacts horizon-template get`.
2. Merge it into the base `content.json` and deploy the base.
3. Click "Reset to defaults" at the bottom of the Configure page panel, which deletes the override.

### The two templates

Every page uses the same `sections` structure; the `template` picks the layout engine:

| Template | Type | Use case | URL sync | Record context |
|---|---|---|---|---|
| `tabs` | object_record | Detail pages with multiple info tabs | Yes | Yes (`record` + `recordContext` props injected) |
| `header-body` | list, create, custom | List/create/custom pages | No | No |

Use `"custom"` with `"template": "header-body"` and `"resourceName": ""` when the page manages its
own data (settings dashboards, booking grids, embedded custom components).

**Key points:**

- The `tabs` array is **always** required, even for single-tab layouts
- Each tab should have a `route` property (required for `tabs` template, optional for
  `header-body`). It becomes the last segment of the detail page URL (see **Page URLs**)
- `showIf` (Nunjucks boolean expression, e.g. `"{{ JobStatus == 'Completed' }}"`) hides a node when
  it renders exactly `false`, so an empty render shows it. To hide a node when a field is empty, use
  `"{{ true if Description else false }}"`, not `"{{ Description }}"`.
  Where you put `showIf` depends on the node:
  - On a tab or on the header, set `showIf` on the node itself.
  - On a component nested inside a tab, the classic renderer reads only `properties.showIf`. V2
    reads both places, so `properties.showIf` works in both renderers. Both editors save `showIf`
    on the node, so move it into `properties` on a nested component.
- A tab `name` can be a template, such as `"{{ _.host.objectLabel('Jobs', 'plural', 'Jobs') }}"`.
  It renders against the record.
- Any node accepts an optional `roles` array to restrict visibility by user role. Role names are
  not case sensitive. If `roles` is omitted, the node is visible to all roles:

```json
{
  "name": "Admin Settings",
  "packageName": "page-builder",
  "component": "FieldLayout",
  "route": "admin",
  "roles": ["Administrator", "Scheduler"],
  "properties": { "displayMode": "showAll" }
}
```

- Any component accepts an optional `display` object for presentation: `mode` (`"Card"` /
  `"None"`), `columns` (1–12 on a 12-column grid, `"Flexible"` or `"Auto"`), `collapsible`
  (`"Left"` / `"Right"` / `"Top"` / `"Bottom"` / `"None"`), `padding`. `columns` sizes the
  width in a `"row"` Container and the height in a `"column"` Container: see **Container**.

### Page URLs

The Page Builder router derives the page slug from the URL. `<name>` is the object name in
kebab case, such as `shift-types` for `ShiftTypes`:

| URL | Page slug |
|---|---|
| `/p/<name>` | `page-builder-<name>-list` |
| `/p/<name>/create` | `page-builder-<name>-create` |
| `/p/<name>/<uid>[/<route>]` | `page-builder-<name>` |

Jobs and Resources detail pages use the singular slugs `page-builder-job` and
`page-builder-resource`. Use these URLs for links between an object's pages. For overrides, see
**Override templates**.

Only `/job/<UID>` and `/resources/<UID>` redirect to these URLs on their own. A legacy
`/l/<object>/<UID>/<tab>` link, such as a record opened from global search, still opens the legacy
shell, where Page Builder components fail to load. Add a URL override per route with the
`url-override` plugin (`/l/accounts/:accountID/overview` to `/p/accounts/:accountID/overview`).

### Page type patterns

- **Detail page** (`object_record` + `tabs`): header with Nunjucks title, multiple tabs
  (`FieldLayout`, `RelatedList`, `Container`), each with a `route`
- **List page** (`list` + `header-body`): header with a Create `LinkButton`, one `ListView` tab —
  see **ListView Component** below
- **Create page** (`create` + `header-body`): header, one `CreateFieldLayout` tab

Full JSON for all three is in [references/page-patterns.md](references/page-patterns.md).

### ResourceName Casing

`resourceName` must match the object's **display name**: PascalCase, each word capitalized, with a
**single space between words** for multi-word objects — e.g. `"Schedule Plan"`, `"Shift Types"`,
`"Resource Region"`. Take the exact display name from the schema; do not invent word boundaries.

- Never lowercase or concatenate: `"scheduleplan"`, `"schedule plan"`, and `"SchedulePlan"` are all
  wrong — use `"Schedule Plan"`.
- Standard objects keep their special plural casing: always `"Jobs"` and `"Resources"`.
- This is separate from the page `slug` / file names, which stay lowercase-kebab (slug
  `page-builder-schedule-plan-list`, resourceName `"Schedule Plan"`).
- Use the same `resourceName` everywhere on the page — the page-level value and any
  component-level value (e.g. `CreateFieldLayout`) must match exactly. V2 (mortar)
  components are the exception: follow their `resourceName` rules in
  [references/page-builder-v2.md](references/page-builder-v2.md).

---

## Nunjucks in Properties

All string properties are processed through **Nunjucks** before reaching components:

```json
{
  "properties": {
    "title": "{{ Name if Name != null else UID }}",
    "code": "<div>Customer: {{ Account.Name }}</div>",
    "subtitle": "Created by {{ $User.Name }} on {{ CreatedDate }}"
  }
}
```

**Available variables:**

- `{{ FieldName }}` — any field from the record. **All Skedulo object properties use uppercase
  names** (`Name`, `Description`, `JobStatus`) — use the exact casing from the schema.
- `{{ $User.Name }}`, `{{ $User.FirstName }}`, `{{ $User.Email }}`, `{{ $User.Roles }}` — current
  user
- `{{ _.record.primaryKeyValue }}` — the row's record UID inside list column templates (for
  building links, or as the `uid` attribute of a component cell — see **RelatedList**)
- Filters and conditionals: `{{ Total | number(decimals=2) }}`,
  `{{ CreatedDate | date("MMM D, YYYY") }}`, `{% if ... %}...{% endif %}`

**Dates and time zones.** The date filter is `date(format)` with Moment-style tokens (`ddd D MMM
YYYY`, `h:mma`, `HH:mm`); there is no `dateFormat` filter. Date/time values render in the
viewer's device time zone. To show them in a record's time zone, convert first with `date("tz", <time zone field>)`, then
format; `z` prints the zone abbreviation:

```njk
{% if Start %}{% set tzStart = Start | date("tz", Timezone) %}
{{ tzStart | date("DD-MMM-YYYY HH:mm (z)") }}{% endif %}
```

Use `Region.Timezone` when the object has no time zone field of its own (in a list, add both
`Region` and `Region.Timezone` to `relationshipResolution.allow`). A second argument to a format call, such as
`date("HH:mm", Timezone)`, is ignored and the value stays in the viewer's zone.

**Object labels.** Tenants can rename objects. To show the tenant's label, use
`{{ _.host.objectLabel('<ObjectName>', 'singular' | 'plural', '<default text>', 'sentence' | 'capital') }}`.
`<ObjectName>` is the schema name with no spaces, such as `'Jobs'` or `'ShiftLocations'`. The last
two arguments are optional. The default text must not contain quotes, backslashes or braces. The Page Builder editor uses this call for header titles, "Create"
labels and back links.

**JavaScript is NOT supported** in templates — Nunjucks and HTML only.

**Array relationships**: loop with conditions to filter and access nested properties:

```njk
{% for allocation in JobAllocations %}{% if allocation.Status != 'Cancelled' and allocation.Status != 'Declined' %}{{ allocation.Resource.Name }}{% if not loop.last %}, {% endif %}{% endif %}{% endfor %}
```

Nested access like `allocation.Resource.Name` only works when every level of the path is
whitelisted in `relationshipResolution.allow` — see **ListView Component**.

---

## Component Library

### Code

Render custom HTML, Nunjucks, or embedded platform components — custom headers, formatted text
(Tailwind `tw-` prefix classes), dynamic content:

```json
{
  "packageName": "page-builder",
  "component": "Code",
  "name": "Custom HTML Header",
  "properties": {
    "code": "<div class='tw-text-2xl tw-font-bold'>{{ Name }}</div>"
  }
}
```

Embed other components inside `code` via `<platform-component>` tags. Always close each one with
`</platform-component>`: a self-closing `<platform-component ... />` is not closed in HTML, so the
elements after it are swallowed and do not render (the validator rejects it):

```html
<platform-component
  package-name="icons"
  name="Icon"
  icon="briefcase"
  size="20"
></platform-component>
```

### Icon

500+ BoxIcons:

```json
{
  "packageName": "icons",
  "component": "Icon",
  "name": "Briefcase Icon",
  "properties": { "iconName": "briefcase", "size": 20, "color": "#666" }
}
```

This list is for the `icons`/`Icon` component only. LinkButton `leadingIcon` accepts a smaller set
that is not documented here: leave `leadingIcon` out unless you checked the name on a tenant.
`leadingIcon='user'` is known to throw `TypeError ... reading 'viewBox'` on every load, and only
`chevronLeft` is verified.

Common icons: home, menu, search, cog, grid, dashboard, user, edit, trash, save, copy, calendar,
briefcase, building, car, plane, check, error, chat, phone, plus, minus, chevronLeft, chevronRight.

### Container

Multi-column layouts and component grouping. **Use `"Container"`, NOT `"LayoutContainer"`** — the
latter is not a registered component name.

```json
{
  "packageName": "page-builder",
  "component": "Container",
  "name": "Layout Container",
  "properties": {
    "displayDirection": "row",
    "gap": 16,
    "padding": 16,
    "backgroundColor": "gray",
    "children": [
      { "packageName": "page-builder", "component": "FieldLayout",
        "properties": { "displayMode": "showAll", "chromeless": true },
        "display": { "columns": 6, "mode": "Card" } },
      { "packageName": "page-builder", "component": "RelatedList",
        "properties": { "resourceName": "History", "query": "entityId:{{ UID }}" },
        "display": { "columns": 6, "mode": "Card" } }
    ]
  }
}
```

Properties: `displayDirection` (`"row"`/`"column"`), `gap`, `padding`, `children`, `distribute`
(`"start"`/`"center"`/`"end"`/`"space-between"`/`"space-around"`/`"space-evenly"`), `align`
(`"start"`/`"center"`/`"end"`/`"stretch"`), `wrap` (boolean), `backgroundColor`
(`"transparent"`/`"gray"` — use gray by default), `size` (`"fill"`/`"fit"`).

Column widths use the 12-column grid on each child's `display.columns`: two columns → `6` each,
three columns → `4` each.

**`display.columns` sizes a child along the Container's direction.** In a `"row"` Container that is
the width. In a `"column"` Container it is the **height**:

- `"Flexible"` is `flex: 1`, and it is the default when `display.columns` is left out. Flexible
  children split the height equally, and Card mode clips whatever does not fit, so a short card
  under a long list takes half the page and the list is cut off.
- A number `N` is a fixed share of `N`/12 of the height (`flex: 0 0 N/12%`), not a width. It never
  grows or shrinks, and Card mode clips content taller than that share: `1` is about 8% of the
  height. If the Container has no fixed height (for example `size: "fit"`), the share falls back to
  the content height.
- `"Auto"` sets no flex size, so the child is as tall as its content.

Only `"Flexible"` sets `width: 100%`. An `"Auto"` or numeric child takes its width from the
Container's `align`: the default `"stretch"` gives it the full width, while `"start"`, `"center"`
or `"end"` shrink it to its content width. Leave `align` at the default when a column Container
holds `"Auto"` or numeric cards.

`size` defaults to `"fill"` (the Container is 100% of its parent's width and height), so leaving `size` out
does not change this. In a `"column"` Container, keep `"Flexible"` for the one child that should take
the remaining height, and give every short child (a summary card, a small FieldLayout) `"Auto"`:

```json
{
  "packageName": "page-builder",
  "component": "Container",
  "name": "Details Column",
  "properties": {
    "displayDirection": "column",
    "gap": 16,
    "children": [
      { "packageName": "page-builder", "component": "FieldLayout",
        "properties": { "displayMode": "showAll", "chromeless": true },
        "display": { "columns": "Auto", "mode": "Card" } },
      { "packageName": "page-builder", "component": "RelatedList",
        "properties": { "resourceName": "History", "query": "entityId:{{ UID }}" },
        "display": { "columns": "Flexible", "mode": "Card" } }
    ]
  }
}
```

These rules are for the classic renderer. The V2 renderer sizes the children of a `"column"`
Container differently, and it does not read `size`. See **Layout components** in
[references/page-builder-v2.md](references/page-builder-v2.md), and check a column layout in both
renderers.

### FieldLayout

Display fields from the current record:

```json
{
  "packageName": "page-builder",
  "component": "FieldLayout",
  "name": "Details",
  "properties": { "displayMode": "showAll", "chromeless": false }
}
```

- `displayMode`: `"showAll"` or `"organizeManually"` (the default, with full field definitions —
  see [references/page-patterns.md](references/page-patterns.md)). Any other value behaves as
  `"organizeManually"`.
- `chromeless`: **set `true` whenever the FieldLayout sits inside a Container** — hides its own
  border/padding so the container's layout controls presentation

### PageHeader

Title, subtitle (both support Nunjucks and HTML), and action buttons:

```json
{
  "packageName": "page-builder",
  "component": "PageHeader",
  "properties": {
    "title": "Jobs",
    "subtitle": "Status: {{ JobStatus }}",
    "actions": [
      {
        "packageName": "page-builder",
        "component": "LinkButton",
        "properties": { "label": "Create new", "type": "primary", "path": "create" }
      }
    ]
  }
}
```

### LinkButton

Navigation button:

```json
{
  "packageName": "page-builder",
  "component": "LinkButton",
  "properties": {
    "label": "Back to Jobs",
    "type": "transparent-primary",
    "path": "/p/jobs",
    "leadingIcon": "chevronLeft"
  }
}
```

`type`: `"primary"`, `"secondary"`, `"transparent"` or `"transparent-primary"`. `path` may be absolute (`/p/jobs`)
or relative (`create`).

### RelatedList

Related records with filtering and search:

```json
{
  "packageName": "page-builder",
  "component": "RelatedList",
  "name": "Related History",
  "properties": {
    "resourceName": "History",
    "query": "entityId:{{ UID }}",
    "columns": ["CreatedDate", "CreatedBy"],
    "sorting": ["-CreatedDate"],
    "hideSavedViews": true
  }
}
```

**Properties.** `RelatedList` reads `listLabel`, `query`, `queryOverrides` and `lookup` itself and
passes the rest to the list view. The Page Builder editor writes this set:

| Property | Type | Notes |
|----------|------|-------|
| `resourceName` | string | Required. Object display name — see **ResourceName Casing** |
| `objectName` | string | Object name without spaces |
| `listLabel` | string | Heading above the list |
| `query` | string | Filter users can change |
| `queryOverrides` | string | Locked filter; `{{ UID }}` becomes this record's UID. The editor stores the relationship filter here |
| `lookup` | string[] | Lookup fields on this record that point to the related records. When set, `query` and `queryOverrides` are ignored |
| `columns` | string[] | Columns to show |
| `sorting` | string[] | e.g. `["-CreatedDate"]` |
| `scope` | string | Saved-view scope, e.g. `related-list-<mapping>` |
| `canSearch` | boolean | Search box; `true` when omitted |
| `hideSavedViews` | boolean | Hide saved views |
| `hideActionBar` | boolean | Hide the list action bar |
| `displayedActions` | object | `{ "showActions": bool, "displayedActions": string[] }` |
| `freezeFirstColumnDefault` | boolean | Freeze the first column; `false` when omitted |

Other list view properties, such as `limit`, `emptyStateMessage`, `hidePagination` and
`enableDelete`, pass through too. The component's registered metadata names `showSavedViews` and `showActionBar`, but the list reads
`hideSavedViews` and `hideActionBar`; use the `hide*` names. A property that neither `RelatedList`
nor the list view reads is ignored with no deploy or render error, so a misspelled or invented
property fails silently. In particular,
`RelatedList` has no `quickFilters`: only `Calendar` and `MonthCalendar` support quick filters. To
narrow a related list, use `query` or `queryOverrides` (without `lookup`), or leave filtering to
the list's own filter bar.

**`query` vs `queryOverrides`:**

- **`query`** (preferred): the filter users can modify. Escaped filter syntax:
  - Is: `"query": "JobStatus:Dispatched"`
  - One of: `"query": "JobStatus:$in\\[\\\"Pending\\ Allocation\\\",\\\"Pending\\ Dispatch\\\"\\]"`
  - Is not: `"query": "-JobStatus:Pending\\ Allocation"`
  - Not one of: `"query": "-JobStatus:$in\\[\\\"Pending\\ Allocation\\\",\\\"Queued\\\"\\]"`
- **`queryOverrides`** (locked baseline): users can add filters on top but cannot remove this
  constraint. Use only when the filter must be enforced. Default to `query`.

**Bulk actions:** the list has its own action bar (row checkboxes, "N selected", "Deselect all")
unless `"hideActionBar": true`. `displayedActions` picks the actions on it:
`{ "showActions": true, "displayedActions": [] }` shows every action on the resource, names in
`displayedActions` restrict it to those actions, and `"showActions": false` shows none. Never build
a custom bulk bar: add a missing action as a `HorizonCustomAction` (the `horizon-custom-action`
plugin).

**Component in a cell:** a column template can hold a `<platform-component>` with
`uid="{{ _.record.primaryKeyValue }}"`. The component's side — the template example and parsing its
string props — is in the `horizon-component` plugin's `horizon-component-developer` skill,
**Component in a list column**.

### ListView Component

Display a list of records with custom columns and efficient relationship resolution.

> **This is the way to build a list page** — a Page Builder page (`pageType: "PAGE_BUILDER"`,
> `kind: "PAGE_LAYOUT"`, `content.json`, content `type: "list"`) with a `ListView` in
> `sections.tabs` — **not `pageType: "LIST"`**. A `pageType: "LIST"` page only renders the
> object's default `HorizonListConfig` with no page-level customization; the Page Builder +
> ListView approach adds a custom header, extra sections, and per-page columns on the same page.
> Reserve `pageType: "LIST"` for a bare list that renders the default config unchanged.

**Two ways to supply the columns:**

1. **Inline `listConfig`** (below) — columns, ordering, and per-column Nunjucks templates directly
   on the ListView. Self-contained.
2. **Omit `listConfig`** — the ListView **inherits the object's default
   `HorizonListConfig`** (the artifact the `horizon-list-config` plugin deploys for that object).
   Use this when the page should track the object's standard list columns rather than pin its own.

> **Inline `listConfig` vs the `HorizonListConfig` artifact** — same Nunjucks templating,
> different packaging. Inline `listConfig.columns` is a **map** (`id → { title, template }`) with
> templates embedded as strings. A `HorizonListConfig` artifact's `columns` is an **array**
> (`[{ id, title, file }]`) with templates in separate `.njk` files plus
> `objectName`/`name`/`source`. An omitted inline `listConfig` falls back to the deployed artifact.

```json
{
  "packageName": "listview",
  "component": "ListView",
  "name": "Jobs List",
  "properties": {
    "resourceName": "Jobs",
    "listConfig": {
      "columns": {
        "PageBuilder-Item": {
          "title": "Description",
          "template": "<brz-link href=\"/p/jobs/{{_.record.primaryKeyValue}}\">{{Description or UID}}</brz-link>"
        },
        "column-status": {
          "title": "Status",
          "template": "{{ JobStatus }}"
        }
      },
      "ordering": ["PageBuilder-Item", "column-status"],
      "depth": 1,
      "relationshipResolution": {
        "allow": ["CreatedBy", "CreatedBy.userAvatar"]
      }
    },
    "columns": ["PageBuilder-Item", "column-status"],
    "sorting": ["-CreatedDate"]
  }
}
```

To inherit the default `HorizonListConfig` instead, omit `listConfig`. Do not set it to `{}`: an
empty object is used as the config, so the default is never fetched.

```json
{
  "packageName": "listview",
  "component": "ListView",
  "name": "Jobs List",
  "properties": {
    "resourceName": "Jobs",
    "sorting": ["-CreatedDate"]
  }
}
```

**`depth`** — how many levels of related objects are fetched. Default to `1` (main object fields;
lightest call). Use `2` only when you need direct relationships not fetched by default. Higher
depth = heavier API calls; use the lowest depth that satisfies your columns.

**`relationshipResolution.allow`** — the whitelist that controls which nested relationships are
fetched. To access nested properties in your Nunjucks templates, you **must whitelist every level
of the relationship path**:

```jsonc
"relationshipResolution": {
  "allow": [
    "JobAllocations",              // Level 1: the array relationship itself
    "JobAllocations.Resource",     // Level 2: the nested object
    "JobAllocations.Resource.Name" // Level 3: the specific field to access
  ]
}
```

Without all three paths whitelisted, `allocation.Resource.Name` won't be available in your
template — **even with higher `depth` values**. When the ListView inherits the default
`HorizonListConfig`, a missing level silently yields empty output. With an inline `listConfig`, the
list also reads the column templates and adds the `depth` and `allow` entries that they need. Still
list every path, so the config is correct on its own.

The whitelist also prevents circular references (Jobs → Account → Jobs → …), keeps API calls
predictable, and avoids heavy payloads on large datasets — always specify it when columns
reference nested fields (`Account.Name`, `CreatedBy.userAvatar`, `Resource.FirstName`).

Optional: `hideActionBar` and `displayedActions` work as on **RelatedList**: `hideActionBar`
hides the action bar, and `displayedActions` picks the actions on it. Both are top-level
properties of the ListView, not keys inside `listConfig`.

**Page size.** `limit` sets the page size (default `30`). `limitOptions` (a comma-separated string
or a number array, each value 1–200) fixes the page sizes that users can pick. When a saved `limit`
is not in `limitOptions`, the list uses the largest option below it, or the smallest option, and
keeps the saved value.

**Height.** `fillAvailableHeight: true` (default `false`) makes the list fill the space below it.
`minFillHeight` (such as `"300px"`) sets the lowest height that this fill can use.
`manualMaxHeight` sets a fixed maximum height, and the list then ignores `minFillHeight`.

**Action bar slot.** `actionBarExtensionContext: "<context>"` shows the registered components that
support that context in the list action bar, before Sort.

### ModalLauncher

A button that opens other components in a modal:

```json
{
  "packageName": "page-builder",
  "component": "ModalLauncher",
  "properties": {
    "label": "View notes",
    "type": "secondary",
    "modalTitle": "Notes",
    "modalSize": "medium",
    "draggable": "true",
    "contents": []
  }
}
```

`type`: `"primary"`, `"secondary"` or `"transparent"`. `modalSize`: `"small"`, `"medium"`, `"large"`,
`"x-large"` or `"full-page"`. `contents` holds the components to show. `showCloseButton` is
optional. `draggable` lets users move the modal. It needs `modalTitle`, and has no effect on a
`"full-page"` modal.

### RelatedObjects

Several related lists on one tab: `relatedObjects` (the lists) and `listHeight`. With `"auto"` (the
default), one list fills the page, and several lists are each capped at half the screen height, or
300px when that is more. With `"compact"`, each list is 300px high. Build `relatedObjects` in the Page
Builder editor.

### CreateFieldLayout

Form for creating new records (create pages only):

```json
{
  "packageName": "page-builder",
  "component": "CreateFieldLayout",
  "name": "Create Form",
  "properties": { "resourceName": "Jobs", "displayMode": "showAll" }
}
```

---

## Changing an Existing Page

A `content.json` is always the complete page. To change a page, edit the full document and deploy
it. Keep existing tab `route` values, because users can have bookmarks to them. When the base
template sets `enableOverride`, merge the tenant's override first (see **Override templates**).

---

## Learn More

- **[references/page-patterns.md](references/page-patterns.md)** — complete detail/list/create
  `content.json` examples and multi-column layout recipes
- **[Page Builder Home](https://developer.skedulo.com/user-guides/admin-and-config/admin-and-config-webapp/page-builder/)** — official Skedulo guides
- **[List View Customization](https://docs.skedulo.com/developer-guides/customize-and-extend/list-view-pages/)** — list view feature documentation
- **[Advanced Column Configuration](https://developer.skedulo.com/developer-guides/customize-and-extend/list-view-pages/advanced-column-config/)** — column formatting with templates
- **[references/page-builder-v2.md](references/page-builder-v2.md)** — Page Builder V2: the
  mortar components, layout and templating limits
- **[references/page-builder-v2-example.md](references/page-builder-v2-example.md)** — a full V2
  record detail page
- **Breeze V2 components** — use the `horizon-component` plugin for React component authoring
