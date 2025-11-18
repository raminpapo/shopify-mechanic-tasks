# auto-tag-orders-by-shipping-address-city.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-by-shipping-address-city.json`
- **Type**: JSON
- **Size**: 1432 bytes (23 lines, ~143 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task automatically tags orders based on the city in the shipping address. Within this key you define the city and the tag on the order.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders by shipping address city",
  "online_store_javascript": null,
  "options": {
    "city__required": null,
    "tag_to_apply__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = '{\"admin_graphql_api_id\": \"gid://shopify/Order/1234567890\"}' | parse_json %}\n  {% assign order['shipping_address'] = hash %}\n  {% assign order['shipping_address']['city'] = options.city__required %}\n{% endif %}\n\n{% assign order_address_city_downcased = order.shipping_address.city | downcase %}\n{% assign required_city_downcased = options.city__required | downcase %}\n\n{% if order_address_city_downcased == required_city_downcased %}\n\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.tag_to_apply__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Orders",
    "Shipping"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders by shipping address city". 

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
