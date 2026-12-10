# Page Builder V2 — example record detail page

A shorter form of the Account detail page that ships with V2. The component reference is
[page-builder-v2.md](page-builder-v2.md).

```json
{
  "id": "page-builder-accounts",
  "template": "tabs",
  "type": "object_record",
  "resourceName": "Accounts",
  "enableOverride": true,
  "sections": {
    "header": {
      "packageName": "mortar",
      "component": "RecordPageHeader",
      "name": "Header",
      "properties": {
        "title": "{{ Name }}",
        "icon": { "name": "Buildings", "color": "var(--brz-color-maroon-500)" },
        "metadata": [{ "icon": "Phone", "label": "{{ Phone }}", "href": "tel:{{ Phone }}" }]
      }
    },
    "tabs": [
      {
        "packageName": "page-builder",
        "component": "Container",
        "name": "Overview",
        "route": "overview",
        "properties": {
          "displayDirection": "row",
          "size": "fill",
          "gap": 16,
          "padding": 16,
          "align": "start",
          "backgroundColor": "gray",
          "children": [
            {
              "packageName": "page-builder",
              "component": "Container",
              "name": "Left column",
              "display": { "columns": 3, "maxWidth": "320px" },
              "properties": {
                "displayDirection": "column",
                "size": "fill",
                "gap": 12,
                "children": [
                  {
                    "packageName": "mortar",
                    "component": "RecordDetailsSummary",
                    "name": "Account summary",
                    "properties": {
                      "title": "Account details",
                      "sections": [
                        { "icon": { "name": "Buildings" }, "label": "Account name", "value": "{{ Name }}" },
                        { "kind": "phone", "icon": { "name": "Phone" }, "label": "Phone", "value": "{{ Phone }}" }
                      ]
                    }
                  }
                ]
              }
            },
            {
              "packageName": "page-builder",
              "component": "Container",
              "name": "Main column",
              "display": { "columns": "Flexible" },
              "properties": {
                "displayDirection": "column",
                "size": "fill",
                "gap": 12,
                "children": [
                  {
                    "packageName": "mortar",
                    "component": "RelatedRecordsList",
                    "name": "Jobs",
                    "properties": {
                      "kind": "Jobs",
                      "parentId": "{{ UID }}",
                      "title": "Jobs",
                      "limit": 5,
                      "link": {
                        "mode": "drawer",
                        "panel": {
                          "packageName": "mortar",
                          "component": "RelatedRecordPanel",
                          "properties": { "kind": "Jobs" }
                        }
                      }
                    }
                  }
                ]
              }
            }
          ]
        }
      },
      {
        "packageName": "page-builder",
        "component": "Container",
        "name": "Contacts",
        "route": "contacts",
        "properties": {
          "displayDirection": "column",
          "padding": 16,
          "backgroundColor": "gray",
          "children": [
            {
              "packageName": "mortar",
              "component": "ListView",
              "name": "Contacts list",
              "properties": {
                "showCard": true,
                "cardTitle": "Contacts",
                "resourceName": "Contacts",
                "baseFilter": "AccountId == \"{{ UID }}\"",
                "savedViewsScope": "account-contacts",
                "columns": [
                  { "id": "FullName", "header": "Name", "sortable": true, "link": { "mode": "route", "href": "/p/contacts/{{ UID }}" } },
                  { "id": "Title", "header": "Title", "sortable": true },
                  { "id": "Email", "header": "Email", "sortable": true }
                ],
                "defaultSort": [{ "field": "FullName", "direction": "asc" }],
                "canSearch": true,
                "canSort": true,
                "canSelect": true,
                "allowDelete": false,
                "canCustomizeColumns": true,
                "idAccessor": "UID",
                "emptyStateMessage": "No contacts",
                "create": { "buttonLabel": "New contact", "title": "New contact" }
              }
            }
          ]
        }
      },
      {
        "packageName": "page-builder",
        "component": "Container",
        "name": "History",
        "route": "history",
        "properties": {
          "displayDirection": "column",
          "padding": 16,
          "backgroundColor": "gray",
          "children": [
            {
              "packageName": "mortar",
              "component": "RecordHistoryList",
              "name": "History",
              "properties": { "entityId": "{{ UID }}", "title": "History" }
            }
          ]
        }
      }
    ]
  }
}
```
