# auto-tag-orders-with-product-vendors.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-with-product-vendors.json`
- **Type**: JSON
- **Size**: 1789 bytes (21 lines, ~193 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to automatically tag incoming orders with the vendor of each product in the order.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders with product vendors",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\",\n      \"tags\": \"Apple\",\n      \"line_items\": [\n        {\n          \"product\": {\n            \"vendor\": \"Apple\"\n          }\n        },\n        {\n          \"product\": {\n            \"vendor\": \"Nike\"\n          }\n        },\n        {\n          \"product\": {\n            \"vendor\": null\n          }\n        }\n      ]\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% assign product_vendors = order.line_items | map: \"product\" | map: \"vendor\" %}\n{% assign order_tags = order.tags | split: \", \" %}\n{% assign tags_to_add = array %}\n\n{% for vendor in product_vendors %}\n  {% if vendor == blank or order_tags contains vendor %}\n    {% continue %}\n  {% endif %}\n\n  {% assign tags_to_add[tags_to_add.size] = vendor %}\n{% endfor %}\n\n{% if tags_to_add != blank %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ tags_to_add | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Orders",
    "Products",
    "Vendor"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders with product vendors". 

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
