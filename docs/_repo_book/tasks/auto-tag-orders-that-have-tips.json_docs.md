# auto-tag-orders-that-have-tips.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-that-have-tips.json`
- **Type**: JSON
- **Size**: 1515 bytes (18 lines, ~144 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task watches for newly-paid orders, and tags any that include a customer tip, using the tag of your choice. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new orders that have tips",
  "online_store_javascript": null,
  "options": {
    "tag_for_orders_that_have_a_tip__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\",\n      \"tags\": \"\",\n      \"line_items\": [\n        {\n          \"id\": 2345678901,\n          \"requires_shipping\": false,\n          \"fulfillment_status\": null,\n          \"tip\": {\n            \"payment_method\": \"shopify_payments\",\n            \"payment_gateway\": \"shopify_payments\"\n          }\n        }\n      ]\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% assign tip_line_items = order.line_items | where: \"tip\" %}\n\n{% if tip_line_items != empty %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.tag_for_orders_that_have_a_tip__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/paid"
  ],
  "subscriptions_template": "shopify/orders/paid",
  "tags": []
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new orders that have tips". 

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
