# auto-tag-orders-with-a-cart-attribute.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-with-a-cart-attribute.json`
- **Type**: JSON
- **Size**: 1729 bytes (23 lines, ~185 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task checks for incoming orders, watching for orders that have a specific cart attribute filled in. When present, the task then copies that attribute over to the order's tags.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders with a cart attribute",
  "online_store_javascript": null,
  "options": {
    "cart_attribute_to_monitor__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\",\n      \"tags\": \"\",\n      \"note_attributes\": {\n        {{ options.cart_attribute_to_monitor__required | json }}: \"Hello!\"\n      }\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% assign order_tags = order.tags | split: \", \" %}\n{% assign attribute_name = options.cart_attribute_to_monitor__required %}\n{% assign attribute_value = order.note_attributes[attribute_name] %}\n\n{% if attribute_value == blank %}\n  {% log \"Attribute is not present\" %}\n{% elsif order_tags contains attribute_value %}\n  {% log message: \"Order is already tagged\", tag: attribute_value %}\n{% else %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ attribute_value | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Cart",
    "Cart Attributes",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders with a cart attribute". 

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
