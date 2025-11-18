# auto-delete-customers-that-are-created-without-orders.json

## File Metadata

- **Path**: `tasks/auto-delete-customers-that-are-created-without-orders.json`
- **Type**: JSON
- **Size**: 1487 bytes (22 lines, ~176 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Useful for stores that are subjected to bot abuse, this task watches for newly-created customers, and deletes any that don't come with an associated order. Optionally, choose to ignore any customers that are created with a certain tag – helpful if you create customers yourself, via the Shopify admin.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-delete customers that are created without orders",
  "online_store_javascript": null,
  "options": {
    "ignore_customers_having_this_tag": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign delete_customer = false %}\n\n{% if customer.orders.first == nil %}\n  {% log \"Customer has no orders\" %}\n  {% assign delete_customer = true %}\n{% endif %}\n\n{% if options.ignore_customers_having_this_tag != blank %}\n  {% assign customer_tags = customer.tags | split: \", \" %}\n  {% if customer_tags contains options.ignore_customers_having_this_tag %}\n    {% log \"Customer had a whitelisted tag; ignoring\" %}\n    {% assign delete_customer = false %}\n  {% endif %}\n{% endif %}\n\n{% if event.preview or delete_customer %}\n  {% action \"shopify\" %}\n    [\n      \"delete\",\n      [\"customer\", {{ customer.id | json }}]\n    ]\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/customers/create"
  ],
  "subscriptions_template": "shopify/customers/create",
  "tags": [
    "Customers",
    "Delete",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-delete customers that are created without orders". 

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
