# calculate-total-quantities-purchased-by-sku.json

## File Metadata

- **Path**: `tasks/calculate-total-quantities-purchased-by-sku.json`
- **Type**: JSON
- **Size**: 3023 bytes (21 lines, ~334 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task scans all orders, regardless of status, and counts up the lifetime quantity purchased for each SKU, listing each SKU with its quantity and all related order names. This task demonstrates Shopify's bulk operations API.",
  "halt_action_run_sequence_on_error": false,
  "name": "Calculate total quantities purchased by SKU",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.topic == \"mechanic/user/trigger\" %}\n  {% capture bulk_operation_query %}\n    query {\n      orders {\n        edges {\n          node {\n            id\n            __typename\n            name\n            lineItems {\n              edges {\n                node {\n                  id\n                  __typename\n                  quantity\n                  sku\n                }\n              }\n            }\n          }\n        }\n      }\n    }\n  {% endcapture %}\n\n  {% action \"shopify\" %}\n    mutation {\n      bulkOperationRunQuery(\n        query: {{ bulk_operation_query | json }}\n      ) {\n        bulkOperation {\n          id\n          status\n        }\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% elsif event.topic == \"mechanic/shopify/bulk_operation\" %}\n  {% assign quantities_by_sku = hash %}\n  {% assign order_names_by_sku = hash %}\n\n  {% for object in bulkOperation.objects %}\n    {% case object.__typename %}\n    {% when \"LineItem\" %}\n      {% assign sku = object.sku | default: \"(no sku)\" %}\n      {% assign quantities_by_sku[sku] = quantities_by_sku[sku] | default: 0 | plus: object.quantity %}\n\n      {% if order_names_by_sku[object.sku] == nil %}\n        {% assign order_names_by_sku[sku] = array %}\n      {% endif %}\n\n      {% assign _count = order_names_by_sku[sku].size %}\n      {% assign order_names_by_sku[sku][_count] = object.__parent.name %}\n    {% endcase %}\n  {% endfor %}\n\n  {% if event.preview %}\n    {% assign quantities_by_sku[\"ABC123\"] = 20 %}\n    {% assign order_names_by_sku[\"ABC123\"] = \"#12345,#67890\" | split: \",\" %}\n    {% assign quantities_by_sku[\"DEF456\"] = 20 %}\n    {% assign order_names_by_sku[\"DEF456\"] = \"#12345,#67890\" | split: \",\" %}\n  {% endif %}\n\n  {% capture summary -%}\n    Quantity purchased by SKU, across all time and all order statuses:\n\n    {% for keyval in quantities_by_sku -%}\n      {% assign sku = keyval[0] -%}\n      {% assign quantity = keyval[1] -%}\n\n      * {{ sku }}: {{ quantity }} ({{ order_names_by_sku[sku] | join: \", \" }})\n    {% endfor %}\n  {% endcapture %}\n\n  {% assign summary = summary | unindent | strip %}\n\n  {% action \"echo\" summary %}\n{% endif %}",
  "subscriptions": [
    "mechanic/user/trigger",
    "mechanic/shopify/bulk_operation"
  ],
  "subscriptions_template": "mechanic/user/trigger\nmechanic/shopify/bulk_operation",
  "tags": [
    "Orders",
    "Products",
    "SKU"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Calculate total quantities purchased by SKU". 

## Detailed Analysis

**JSON Structure:**

- `docs`: string
- `halt_action_run_sequence_on_error`: boolean
- `name`: string
- `online_store_javascript`: object
- `options`: object
- `order_status_javascript`: object
- `perform_action_runs_in_sequence`: boolean
- `script`: string
- `subscriptions`: Array
- `subscriptions_template`: string

## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

Usage depends on the project context. See related files for integration examples.

## Dependencies and Related Files

No explicit dependencies detected.

## Security and Performance Notes

No obvious security concerns detected in automated scan.

## Testing and Validation

Testing should be performed according to project standards.
