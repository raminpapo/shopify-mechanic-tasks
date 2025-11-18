# auto-tag-new-orders-using-liquid.json

## File Metadata

- **Path**: `tasks/auto-tag-new-orders-using-liquid.json`
- **Type**: JSON
- **Size**: 1639 bytes (21 lines, ~191 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task offers an introduction to using Liquid to dynamically update your orders. This task comes with example Liquid code, showing you how to tag an order as \"even\" or \"odd\", based on whether the order number is even or odd; replace this Liquid with whatever suits your purposes. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new orders using Liquid",
  "online_store_javascript": null,
  "options": {
    "order_tag_value__code_multiline_required": "{% comment %}\n  This is an example! It calculates whether or not the order number\n  is even, and tags the order accordingly.\n{% endcomment %}\n\n{% assign mod = order.number | modulo: 2 %}\n\n{% if mod == 0 %}\n  even\n{% else %}\n  odd\n{% endif %}"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"admin_graphql_api_id\"] = \"gid://shopify/Order/1234567809\" %}\n{% endif %}\n\n{% unless options.order_tag_value__code_multiline_required == blank %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.order_tag_value__code_multiline_required | strip | json }}\n      ) {\n        node {\n          ... on Order{\n            tags\n          }\n        }\n        userErrors{\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endunless %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new orders using Liquid". 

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
