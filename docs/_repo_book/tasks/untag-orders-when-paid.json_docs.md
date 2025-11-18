# untag-orders-when-paid.json

## File Metadata

- **Path**: `tasks/untag-orders-when-paid.json`
- **Type**: JSON
- **Size**: 1006 bytes (22 lines, ~99 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task automatically removes specific order tag(s) when orders are paid.",
  "halt_action_run_sequence_on_error": false,
  "name": "Untag orders when paid",
  "online_store_javascript": null,
  "options": {
    "order_tags_to_remove__array": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\"\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% action \"shopify\" %}\n  mutation {\n    tagsRemove(\n      id: {{ order.admin_graphql_api_id | json }}\n      tags: {{ options.order_tags_to_remove__array | json }}\n    ) {\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/orders/paid"
  ],
  "subscriptions_template": "shopify/orders/paid",
  "tags": [
    "Orders",
    "Payment",
    "Untag"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Untag orders when paid". 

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
