# bulk-capture-by-order-number.json

## File Metadata

- **Path**: `tasks/bulk-capture-by-order-number.json`
- **Type**: JSON
- **Size**: 1238 bytes (19 lines, ~134 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "The merchant who created this task uses another app for validating orders in bulk, resulting in a list of order numbers that should be captured. This task prompts the merchant for a list of order numbers, which Mechanic then captures one by one.",
  "halt_action_run_sequence_on_error": false,
  "name": "Bulk capture orders by order number",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% capture newline %}\n{% endcapture %}\n\n{% assign order_numbers = event.data | split: newline %}\n\n{% for authorized_order in shop.orders.authorized %}\n  {% capture order_number_string %}{{ authorized_order.order_number }}{% endcapture %}\n  {% if order_numbers contains order_number_string %}\n    {\n      \"action\": {\n        \"type\": \"shopify\",\n        \"options\": [\n          \"post\",\n          \"/admin/orders/{{ authorized_order.id }}/transactions.json\",\n          { \"transaction\": { \"kind\": \"capture\" } }\n        ]\n      }\n    }\n  {% endif %}\n{% endfor %}",
  "subscriptions": [
    "mechanic/user/text"
  ],
  "subscriptions_template": "mechanic/user/text",
  "tags": [
    "Bulk",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Bulk capture orders by order number". 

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
