# auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated.json

## File Metadata

- **Path**: `tasks/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated.json`
- **Type**: JSON
- **Size**: 1345 bytes (19 lines, ~165 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "When a customer update occurs, if the customer has a phone number on file, this task will look for unshipped or partially shipped orders that don't yet have a phone number on file, and will add the customer's phone number to those orders.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-add phone numbers to unfulfilled orders, when the customer is updated",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% action \"shopify\" %}\n    [\n      \"update\",\n      [\"order\", {{ order.id | json }}],\n      {\"phone\": {{ customer.phone | json }}}\n    ]\n  {% endaction %}\n{% elsif customer.phone != blank %}\n  {% assign orders = customer.orders.any.unshipped | concat: customer.orders.any.partial %}\n\n  {% for order in orders %}\n    {% if order.phone != blank %}\n      {% continue %}\n    {% endif %}\n\n    {% action \"shopify\" %}\n      [\n        \"update\",\n        [\"order\", {{ order.id | json }}],\n        {\"phone\": {{ customer.phone | json }}}\n      ]\n    {% endaction %}\n  {% endfor %}\n{% endif %}",
  "subscriptions": [
    "shopify/customers/update"
  ],
  "subscriptions_template": "shopify/customers/update",
  "tags": [
    "Customers",
    "Fulfillment"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-add phone numbers to unfulfilled orders, when the customer is updated". 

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
