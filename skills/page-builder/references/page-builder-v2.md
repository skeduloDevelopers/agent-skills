# Page Builder V2 — mortar renderer reference

Page Builder V2 renders the same `PageConfiguration` JSON as the classic Page Builder, with a new
renderer and a new in-place editor. The renderer and the V2 components ship in the Breeze `mortar`
package (`packageName: "mortar"`). This file is the authoring reference for V2 pages. The base
schema, the classic components and ResourceName casing are in [../SKILL.md](../SKILL.md).

## How V2 relates to the classic Page Builder

- **Same artifacts.** V2 reads and saves the same tenant templates as the classic builder:
  `page-builder-<slug>`, and `page-builder-<slug>-override` when the base template sets
  `enableOverride: true`. Both renderers show a `content.json` that you deploy. For the slug
  that each URL loads, see **Page URLs** in [../SKILL.md](../SKILL.md).
- **Same document shape.** `id`, `template`, `type`, `resourceName` and
  `sections.header` / `sections.tabs` do not change.
- **Opt-in for each browser.** An Administrator turns V2 on from a banner in the classic Page
  Builder's Configure panel. The V2 editor's top bar can switch back to the classic builder. The
  browser stores the choice in the `localStorage` key `mortar.pbv2`, so it applies to that browser
  only. There is no tenant flag and no URL parameter. Some detail pages always use the V2 renderer.
- **Edit in place.** On a V2 page, the Configure cog adds `?edit=true` to the URL and opens the
  editor on the live page. The editor has a component picker, drag and drop, a property inspector
  and an AI chat pane.
- **One component registry.** V2 mounts every leaf node through the platform component registry,
  which the classic builder also uses. A node from another package, such as `page-builder` or
  `listview`, renders when the app registers that package. For a new V2 page, use the `mortar`
  components below.

Test every page in both renderers before you ship it. The templating rules below are the most
common reason that a page shows values in one renderer and blank values in the other.

## Templating in V2

The V2 renderer finds every field path in the configuration's `{{ }}` tokens, `{% if %}` conditions
and `showIf` templates, and fetches only those fields in one GraphQL query. Then it resolves the
tokens in each component's properties. V2 resolves every string property, and every property whose
registered schema type is `object`, including arrays such as `RecordDetailsSummary.sections`. It
passes any other non-string property through unchanged, so templates inside it do not resolve.

V2 supports these forms in a property:

- `"{{ Name }}"` (the whole string) gives the raw value, with its type kept.
- `"tel:{{ Phone }}"` (inside text) gives the value as text.
- `"{{ Region.Name }}"` follows Lookup relationships.
- `"{{ WeeklyHours | int }}"` is supported.
- Nunjucks renders a `{{ }}` token that holds an expression, as in the classic builder. A token is
  an expression when it has a comparison (`==`, `!=`, `<`, `>`), a keyword (`if`, `and`, `or`,
  `not`, `in`, `is`) or parentheses. For example, `"{{ Name if Name != null else UID }}"`,
  `"{{ Name or UID }}"` and `"{{ Start | date('D MMM YYYY h:mm a') }}"` work.
- `"{% if Field %}…{% endif %}"` and `"{% if Field != null %}…{% endif %}"` are supported.

These forms do not work in V2:

- A filter without parentheses other than `int` in a token with no expression, such as
  `"{{ Total | round }}"`, renders `''`.
- Any other `{% if %}` condition renders `''` for that block.
- `{% else %}`, a nested or unclosed `{% if %}`, `{% for %}` or any other `{%` tag renders `''` for
  the WHOLE property value, including the text around it. For example, a `{% for %}` loop in a
  `page-builder/Code` block renders an empty block in V2.

Rules:

- V2 fetches only the fields that a `{{ }}` token, an `{% if %}` condition or a `showIf` names. A
  template that reads the whole record, such as `{{ Record | dump }}`, does not work in V2.
- `showIf` uses full Nunjucks, with the `$User` and `$Page` globals. V2 hides the node only when the
  result is exactly `false`. When the template fails to render, V2 shows the node.
- V2 reads `showIf` on the node and in `properties.showIf`. For where to put it so that both
  renderers read it, see `showIf` in [../SKILL.md](../SKILL.md).
- A list or a related list resolves its own column, cell and link templates against each row, not
  against the page record. Its direct properties, such as `baseFilter` and `parentId`, resolve
  against the page record.

## Node fields in V2

Every node is a `PageComponent`:

```json
{
  "packageName": "mortar",
  "component": "RecordDetailsSummary",
  "name": "Account summary",
  "properties": { "showIf": "{{ IsActive }}" },
  "display": { "columns": 3, "maxWidth": "320px" },
  "roles": ["Administrator"]
}
```

- `name` is the label in the editor. On a tab node, `name` is the tab label. Give every node a
  name.
- `display` tells the parent container how to size the node:
  - `columns` is a span on a 12-column grid (1–12), `"Flexible"` (fill the remaining space, the
    default) or `"Auto"` (size to the content). This holds for the children of a `"row"`
    Container. The children of a `"column"` Container work differently from the classic
    renderer: a number, or a `maxWidth`, makes the child as tall as its content and lets it shrink
    (`flex: 0 1 auto`). Without a `maxWidth`, `"Flexible"`, `"Auto"` and no `columns` all grow
    and share the height (`flex: 1 1 0`); a `maxWidth` wins, so `"Auto"` with a `maxWidth` takes
    its content height. The classic rules are in the **Container** section of
    [../SKILL.md](../SKILL.md).
  - `minWidth`, `maxWidth`, `minHeight` and `maxHeight` take CSS lengths such as `"320px"`.
  - `mode`, `padding`, `collapsible` and `header` are kept for compatibility with the classic
    builder.
- `roles` shows the node only to users with at least one of the roles. The names are not case
  sensitive. V2 applies `roles` to tabs and to nodes at every level.
- `features` hides a node unless every feature flag in the list is on. Only the V2 record detail
  page applies it, on tabs and nested nodes. The classic renderer ignores `features`, and V2 ignores
  it on list tabs and standalone pages.

## Layout components

| Component | Use | Main properties |
|---|---|---|
| `page-builder/Container` | Flexbox row or column. The main layout node | `displayDirection` (`row`/`column`), `gap`, `padding`, `size` (`fill`), `align` (`start`/`center`/`end`/`stretch`), `backgroundColor` (`gray`), `children` |
| `mortar/Section` | A card with a title around a stack of components | `title`, `children` |
| `mortar/Tabs` | Sub-tabs in a page. Each child is one tab, and the child's `name` is the tab label | `defaultTab` (the label of the tab that opens first), `children` |
| `mortar/Accordion` | Sections that open and close. Each child is one section | `openMultiple` (default `true`), `children` |
| `mortar/SplitPane` | Two children side by side, with a divider that the user can drag. The first child sets the width | `defaultWidth` (default 420), `minWidth` (280), `maxWidth` (720), `fillViewport` (default `true`), `storageKey`, `children` (two nodes) |

V2 renders `children` only on these five components and on `mortar/AnalyticsDashboard`.
`mortar/AccessGate` takes one node in `content` and shows it only when the
session meets every requirement in `requires` (`vendor`: `skedulo`, `salesforce` or `servicenow`;
`permission`: a platform permission).

**Standard tab layout.** The tab root is a row container (`displayDirection: "row"`,
`size: "fill"`, `gap: 16`, `padding: 16`, `align: "start"`, `backgroundColor: "gray"`). Its children
are column containers (`displayDirection: "column"`, `size: "fill"`, `gap: 12`). Use
`display: { "columns": 3, "maxWidth": "320px" }` for a narrow summary column, and
`display: { "columns": "Flexible" }` for the main area. For a tab with one full-width list, use one
column container (`padding: 16`, `backgroundColor: "gray"`) with the list as its only child. V2
does not read `size`. Inside a column container, `display.columns` sizes the height, not the width
(see `display` above).

## Record page components

### mortar/RecordPageHeader — page header

- `title` — a template. When `title` is empty, the header shows the record `Name`, then
  `FullName`, then `fallbackTitle`, then `Details`.
- `subtitle`
- `icon` — `{ "name": "<PhosphorIcon>", "color": "var(--brz-color-blue-500)" }`
- `status` — a lozenge, `{ "label", "color" }`
- `metadata` — an array of `{ "icon": "<PhosphorIcon>", "label", "href?", "format?": "minutes" }`
  that shows under the title. The header does not show an item with an empty label.
- `backLink` — `{ "label", "href" }`. Set `label` for an object with a multi-word name.
- `showBack` — default `true`
- `showEdit`, `editTabRoute`
- `actions` — one node at the right of the header, for example `mortar/RecordActions`

`mortar/RecordActions` shows the object's platform actions: one promoted action and an Actions menu
with the rest. Its properties are `primaryAction` and `menuLabel` (default `"Actions"`). It shows
nothing when the object has no actions.

### mortar/RecordDetailsSummary — read-only details card

`title` (default `"Details"`), `showEdit`, `editTabRoute`, and `sections`, an ordered array of rows.
Each row is one of these:

- `{ "icon": { "name": "Calendar" }, "label": "Start", "value": "{{ Start | date('D MMM YYYY h:mm a') }}", "emptyValue?": "None" }`
  — text
- `{ "kind": "phone" | "email", "icon?", "label", "value" }` — a `tel:` or `mailto:` link
- `{ "kind": "address", "label", "street?", "city?", "state?", "postalCode?", "country?" }`
- `{ "kind": "badge", "label", "when": "{{ Locked }}", "badgeLabel": "Locked", "color": "amber" }`
  — shows only when `when` is true

### mortar/MortarFieldLayout — "Field Layout - V2"

An editable form for the page record.

- `displayMode` — `"organizeManually"` (the default) shows the `fields` that you set. `"showAll"`
  shows every field that the user can write, and ignores `fields`.
- `fields` — the ordered fields and sections of the form. Build them in the V2 editor, which writes
  the full field shape.
- `showCard`, `cardTitle`
- `resourceName` — optional. The form uses the page object when you omit it.

### mortar/MortarCreateFieldLayout — "Create Field Layout - V2"

A create form. It takes the same properties as `MortarFieldLayout`, and `resourceName` is required.
In the editor, you select and order schema fields, and set labels, default values, required and
disabled fields, and lookup filters.

### mortar/RelatedRecordsList — a short list of related records

- `kind` — one of `Contacts`, `Jobs`, `Locations`, `Resources`, `Shifts`, `Holidays`,
  `Availabilities`, `Attendees`, `JobTasks`, `JobAllocations`, `ResourceRegions`,
  `ResourceOverrides`, `ResourceTags`, `HolidayRegions`, `JobTags`, `TagResources`
- `parentId` — the parent record UID, usually `"{{ UID }}"`
- `parentField` — the field on the related object that points to the parent. Each `kind` has a
  default. Set it for a relationship that is not standard.
- `filter` — more EQL. With `unscoped: true`, `filter` alone selects the records.
- `limit` — the maximum number of records. The inspector shows a "Max Results" (`first`) property,
  but the component does not read `first`. Use `limit`.
- `title`, `viewAllRoute` (the tab route for the "View all" link)
- `showMap` — `Locations` only. Shows a map of the locations above the list.
- `link` — see **Links**
- `renderer` — `{ packageName, component }` to replace the default list body

### Other record components

| Component | Use | Main properties |
|---|---|---|
| `mortar/RecordHistoryList` | Audit history. The shipped detail pages end with a History tab (`name: "History"`, `route: "history"`) that holds only this component | `entityId` (`"{{ UID }}"`), `title` |
| `mortar/RecordAttachments` | Upload, list, download and delete files. Hidden when the user cannot view attachments | `parentId` (`"{{ UID }}"`), `cardTitle`, `readOnly` |
| `mortar/RecordCustomFields` | Every custom field of the tenant on the record | `resourceName` (default: the page object), `cardTitle` |
| `mortar/RecordAlert` | An alert banner | `type` (`info`/`success`/`warning`/`error`; default `warning`), `title`, `message` (supports templates) |
| `mortar/LocationMapCard` | A map from a latitude and longitude | `title`, `mapHeight`, `name`, `address`, `latitude`, `longitude` |
| `mortar/AccountAddressMap` | A map and an address | `title`, `street`, `city`, `state`, `postalCode` |
| `mortar/LinkedJobSwimlane` | The job schedule swimlane for the newest job that points to this record | `jobResourceName` (default `Jobs`), `parentField` |

## mortar/ListView — "List view - V2"

The V2 list. Its properties are different from the classic `listview/ListView`. Do not copy a
classic `listConfig` into it.

- `resourceName` — the object API name in PascalCase plural, such as `"JobAllocations"`
- `baseFilter` — EQL that always applies, such as `"AccountId == \"{{ UID }}\""`
- `columns` — see **List columns**. Omit it to get columns from the schema.
- `defaultSort` — `[{ "field": "Name", "direction": "asc" | "desc" }]`
- `showCard`, `cardTitle` — put the list in a card
- `savedViewsScope` — the key for shared saved views. Saved views are on by default. When you
  omit `savedViewsScope`, the list uses `resourceName` as the key.
- `canSearch`, `canSort`, `canCustomizeColumns` (default `true`), `pageSize`, `idAccessor`
  (`"UID"`), `emptyStateMessage`
- `searchableFields`, `searchPlaceholder` — the fields that search reads, and the box text
- `hideActionBar`, `hideQueryBuilder`, `hideViewSelector` — hide parts of the list toolbar
- `create` — `{ "buttonLabel", "title" }` adds a button that opens a create form
- `itemLabel` — the singular noun for one record (`"job"` gives "30 jobs")
- `freezeFirstColumn` — keep the first column in view when the list scrolls sideways
- `groupColumns` — group the columns in the Customize columns menu by each column's `group`
- `draggableRows`, `hideRowDragImage` — let users drag rows to a drop target on the same page. Set
  them only when the page has a drop target.

### Selection, actions and delete

- `canSelect` (default `false`) adds the row checkboxes. When a user selects rows, a selection bar
  replaces the toolbar. It shows the object's bulk actions, Delete and Bulk edit, when each one
  applies. Users can select all the records across pages.
- `allowDelete` (default `true`) puts Delete in the selection bar when `canSelect` is on, so
  **`canSelect: true` alone gives users a Delete button** when the object can be deleted. The user
  confirms first. Rows that fail to delete stay selected. Set `allowDelete: false` to keep selection
  without Delete.
- `actionsEnabled` (default `true`) — `false` turns off all actions and the selection bar.
- `actionNames` — the actions to show, in order. Omit it, or leave it empty, to show every action.
- `maxVisibleActions` (default `4`) — the number of action buttons. The rest go under "More".

### Bulk edit

`canBulkEdit` (default `false`) adds a Bulk edit button to the selection bar, and adds the row
checkboxes. Users set, clear, add or remove values across the selected records, and see the result
of each record, with Undo. An edit that changes more than 1,000 records asks the user to type the
count to confirm.

- Bulk edit works only when `actionsEnabled` is on, `hideActionBar` is off, and the list uses its
  own data.
- The object must be a custom object, or one of: `Jobs`, `Resources`, `Shifts`, `Accounts`,
  `Contacts`, `Locations`, `Regions`, `Activities`, `Availabilities`, `ResourceRequirements`,
  `JobAllocations`, `Tags`, `ResourceRoleMappings`, `ShiftLocationResourceMappings`, `OrgUnits`,
  `ShiftRoles`. Each standard object offers a fixed set of fields and related records, plus its
  custom fields. A custom object offers its custom fields. For any other object, V2 does not show
  the button.
- Bulk edit skips locked, completed and cancelled jobs.
- `bulkEditFieldNames` — the field names or related-record names that users can bulk edit. Omit it
  to offer every eligible field. An empty array offers none and hides the button.
- In the editor, the list's "Allow editing records" checkbox sets `canBulkEdit`. It shows only for
  an object that qualifies.

### List columns

`{ "id", "header", "group?", "sortable?", "minWidth?", "cell?", "cellProps?", "link?", "linkToItem?", "template?", "virtual?", "extraFields?" }`

- `id` is the column key and the GraphQL field: `"Name"`, or one Lookup level such as
  `"Resource.Name"`.
- The schema sets the default cell: dates show as dates, and booleans show as Yes or No. To change
  it, set `cell` to `{ "packageName": "mortar", "component": "<cell>" }` and pass its options in
  `cellProps`.
- `template` is a Nunjucks template that replaces the cell content. The row's fields are its
  variables. `brz-*` elements and `<platform-component>` work. V2 escapes record values and removes
  a `javascript:` URL from `href` and `src`. When the template does not compile or render, the cell
  falls back to `cell`, `cellProps` or the schema cell.
- `virtual: true` marks a column whose `id` is not a field. Render it with `cell` or `template`.
- `extraFields` names every other field that a `cell` or `template` reads. V2 builds the query from
  the column ids only. A field that you do not declare is blank.
- By default only the label column links to the record page. `linkToItem: true` links this column
  to the record page, and `linkToItem: false` removes its link. `link: null` also removes the
  default link.
- `minWidth` sets the column's minimum width.

### Cell components

These cells work on any object. The component picker does not show cells. Set them only as a
column `cell`.

| Cell | `cellProps` |
|---|---|
| `ConditionalLozenge` | `rules` (`[{ "equals": true, "label": "Done", "color": "green", "theme": "border" }]`; the first rule that matches wins; a rule can use `isPast` or `isFuture` for a date), `fallback` (`{ "label", "color" }`), `valueField` (read this row path, not the column value) |
| `DateCell` | `timezone` (such as `"{{ Region.Timezone }}"`), `dateFormat` (`MonthDayYear`/`DayMonthYear`/`YearMonthDay`), `hideTime`, `hideTimezone` |
| `AuditDateCell` | `userField` (such as `"CreatedBy"`) |
| `DateRangeCell` | `startField`, `endField`, `dateFormat` |
| `DateTimeRangeCell` | `startField`, `endField`, `timezone`, `dateFormat` |
| `TimeRange` | `start`, `end`, `timezone`, `dateFormat` |
| `Duration` | `start` and `end`, or `minutes`; `format` (`dhm`, the default; `hm`; or `m`) |
| `HasManyJoin` | `items` (a whole-string template for the has-many array, such as `"{{ ResourceRoleMappings }}"`), `path`, `separator` (default `", "`), `unique`, `excludeField` and `excludeValues` |
| `LockedCell` | none |
| `ResourceAvatarsCell` | `resourcesPath` (default `ActivityResources.Resource`), `fallbackPath` (default `Resource`), `maxVisible` (default 4) |

**Row actions.** `RowActionsMenu` is a kebab menu for each row. Put it in a `virtual` last column
with an empty header. Set `cellProps.resourceName` (required for remove) and `cellProps.actions`, an
ordered array of:

- `{ "type": "edit", "label?", "modalTitle?", "panel": { "packageName", "component", "properties?" } }`
  — opens `panel` in a dialog. The panel gets the row as `item`, and saving refreshes the list.
- `{ "type": "remove", "label?", "confirmTitle?", "confirmMessage?", "confirmLabel?", "noun?" }` —
  deletes the row after the user confirms.

Other `mortar` cells are built for one object, for example the Job, Timesheet and Recurring
schedule cells. Use them only on the list that they are built for.

### Links

`link` on a column takes one of three modes. On `RelatedRecordsList`, `link` takes `route` or
`drawer`.

- `{ "mode": "route", "href": "/p/contacts/{{ UID }}", "isExternal?": false }` — go to the page.
  The template uses the row.
- `{ "mode": "drawer", "panel": { "packageName": "mortar", "component": "RelatedRecordPanel", "properties": { "kind": "Contacts" } }, "drawerLabel?", "drawerSide?": "right", "drawerSize?": "420px" }`
  — open the panel in a side drawer. `drawerSide` is `right` (the default), `left` or `bottom`.
- `{ "mode": "modal", "panel": { "packageName", "component", "properties?" }, "modalTitle?" }` —
  columns only. Open the panel in a dialog. The panel gets the row as `item`. When the panel saves,
  the dialog closes and the list refreshes.

## Page components

These components fill a page or a tab.

| Component | Use |
|---|---|
| `mortar/PicklistManager` | Add, rename, deactivate and reactivate the values of one picklist field, such as `Jobs.Type`. Use it as the only node on the page. Properties: `object`, `field`, `title`, `description`, `itemNoun`, `showDefault`, `scopeBy`, `scopeTrueLabel`, `scopeFalseLabel`. Use it, not a ListView, to manage picklist values |
| `mortar/SchedulePage` | The resource schedule swimlane |
| `mortar/ShiftsRosterPage` | The shift roster, with drag-and-drop assignment |
| `mortar/AnalyticsPage`, `mortar/AnalyticsDashboard` | Analytics dashboards. `AnalyticsDashboard` takes analytics panels such as `AnalyticsKpiRow` and `AnalyticsTrendChart` as `children` |
| `mortar/AIInboxPage` | The AI inbox |

Many other `mortar` components are built for one product page, for example the Job, Timesheet,
Worker and optimization components. They read the page record and expect that object. Use them
only on the page that they are built for.

## Before you add a component or a property

- In the V2 editor, the component picker lists the components that you can add, and the inspector
  shows each component's property schema. Tenants can register their own components, so the lists
  in this file are not complete.
- Do not invent a property key. V2 ignores an unknown key and shows no error.
- Icon names in `mortar` components are Phosphor icons in PascalCase (`Briefcase`, `Calendar`,
  `MapPin`, `Phone`). The classic `icons/Icon` component uses BoxIcons names.

## Example

[page-builder-v2-example.md](page-builder-v2-example.md) is a full V2 record detail page, based on
the Account page that ships with V2.
