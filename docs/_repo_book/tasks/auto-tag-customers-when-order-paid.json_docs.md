# auto-tag-customers-when-order-paid.json

## File Metadata

- **Path**: `tasks/auto-tag-customers-when-order-paid.json`
- **Type**: JSON
- **Size**: 917 bytes (23 lines, ~98 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Configure this task with a customer tag, and Mechanic will take care of applying it to your customers as soon as their order payment goes through. Easy as that. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag customers when their order is paid",
  "online_store_javascript": null,
  "options": {
    "customer_tag__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% action \"shopify\" %}\n  mutation {\n    tagsAdd(\n      id: {{ order.customer.admin_graphql_api_id | json }}\n      tags: {{ options.customer_tag__required | json }}\n    ) {\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/orders/paid"
  ],
  "subscriptions_template": "shopify/orders/paid",
  "tags": [
    "Auto-Tag",
    "Customers",
    "Orders",
    "Payment"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag customers when their order is paid". 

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
