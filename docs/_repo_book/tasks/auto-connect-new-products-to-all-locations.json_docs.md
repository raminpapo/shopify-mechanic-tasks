# auto-connect-new-products-to-all-locations.json

## File Metadata

- **Path**: `tasks/auto-connect-new-products-to-all-locations.json`
- **Type**: JSON
- **Size**: 2518 bytes (23 lines, ~209 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Using Shopify's multi-locations feature, and importing products in bulk? Use this task to automatically connect each new product to every location for your store.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-connect new products to all locations",
  "online_store_javascript": null,
  "options": {
    "track_inventory_using_shopify__boolean": true,
    "allow_orders_for_out_of_stock_products__boolean": true
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"post\",\n        \"/admin/inventory_levels/connect.json\",\n        {\n          \"inventory_item_id\": 1234567890,\n          \"location_id\": 1234567890,\n          \"relocate_if_necessary\": false\n        }\n      ]\n    }\n  }\n{% else %}\n  {% for variant in product.variants %}\n    {% for location in shop.locations %}\n      {\n        \"action\": {\n          \"type\": \"shopify\",\n          \"options\": [\n            \"post\",\n            \"/admin/inventory_levels/connect.json\",\n            {\n              \"inventory_item_id\": {{ variant.inventory_item_id | json }},\n              \"location_id\": {{ location.id | json }},\n              \"relocate_if_necessary\": false\n            }\n          ]\n        }\n      }\n    {% endfor %}\n  {% endfor %}\n{% endif %}\n\n{% if event.preview or options.track_inventory_using_shopify__boolean or options.allow_orders_for_out_of_stock_products__boolean %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"update\",\n        [\n          \"product\",\n          {{ product.id | json }}\n        ],\n        {\n          \"variants\": [\n            {% for variant in product.variants %}\n              {\n                \"id\": {{ variant.id | json }},\n                \"inventory_management\": {% if options.track_inventory_using_shopify__boolean %}\"shopify\"{% else %}null{% endif %},\n                \"inventory_policy\": {% if options.allow_orders_for_out_of_stock_products__boolean %}\"continue\"{% else %}\"deny\"{% endif %}\n              }{% unless forloop.last %},{% endunless %}\n            {% endfor %}\n          ]\n        }\n      ]\n    }\n  }\n{% endif %}",
  "subscriptions": [
    "shopify/products/create"
  ],
  "subscriptions_template": "shopify/products/create",
  "tags": [
    "Inventory",
    "Multi-Location",
    "Products"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-connect new products to all locations". 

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
