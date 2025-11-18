# auto-complete-new-draft-orders.json

## File Metadata

- **Path**: `tasks/auto-complete-new-draft-orders.json`
- **Type**: JSON
- **Size**: 1133 bytes (21 lines, ~109 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task monitors for newly-created draft orders, and converts each one into a completed order. Nothing more, nothing less. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-complete new draft orders",
  "online_store_javascript": null,
  "options": {
    "mark_new_orders_as_fully_paid__boolean": true
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign payment_pending = true %}\n{% if options.mark_new_orders_as_fully_paid__boolean %}\n  {% assign payment_pending = false %}\n{% endif %}\n\n{% action \"shopify\" %}\n  mutation {\n    draftOrderComplete(\n      id: {{ draft_order.admin_graphql_api_id | json }}\n      paymentPending: {{ payment_pending | json }}\n    ) {\n      draftOrder {\n        order {\n          id\n          name\n          fullyPaid\n        }\n      }\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/draft_orders/create"
  ],
  "subscriptions_template": "shopify/draft_orders/create",
  "tags": [
    "Draft Orders",
    "Payment"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-complete new draft orders". 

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
