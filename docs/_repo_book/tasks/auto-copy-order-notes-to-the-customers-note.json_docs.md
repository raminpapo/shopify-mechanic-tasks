# auto-copy-order-notes-to-the-customers-note.json

## File Metadata

- **Path**: `tasks/auto-copy-order-notes-to-the-customers-note.json`
- **Type**: JSON
- **Size**: 2123 bytes (22 lines, ~250 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task appends order notes to the related customer's note, whenever the order note changes.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-copy order notes to the customer's note",
  "online_store_javascript": null,
  "options": {
    "note_prefix": "Order {{ order.name }}: "
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign order_qualifies = false %}\n\n{% if order.note != blank %}\n  {% unless order.customer.note contains order.note %}\n    {% assign order_qualifies = true %}\n  {% endunless %}\n{% endif %}\n\n{% if event.preview or order_qualifies %}\n  {% assign new_order_note = order.customer.note | append: newline | append: newline | append: options.note_prefix | append: order.note | strip %}\n\n  {% if event.preview or new_order_note.size <= 5000 %}\n    {% action \"shopify\" %}\n      [\n        \"update\",\n        [\n          \"customer\",\n          {{ order.customer.id | json }}\n        ],\n        {\n          \"note\": {{ new_order_note | json }}\n        }\n      ]\n    {% endaction %}\n  {% else %}\n    {% capture error_body %}\n      Hello,\n          \n      Mechanic was unable to add to the customer note for the following customer, for the following related order:\n\n      Customer: https://{{ shop.domain }}/admin/customers/{{ order.customer.id }}\n      Order: https://{{ shop.domain }}/admin/orders/{{ order.id }}\n\n      Thanks,\n      Mechanic\n    {% endcapture %}\n\n    {% action \"email\" %}\n      {\n        \"to\": {{ shop.email | json }},\n        \"subject\": {{ \"Mechanic error: customer note too long for order \" | append: order.name | json }},\n        \"body\": {{ error_body | unindent | strip | newline_to_br | json }},\n        \"reply_to\": {{ shop.customer_email | json }},\n        \"from_display_name\": {{ shop.name | json }}\n      }\n    {% endaction %}\n  {% endif %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/updated"
  ],
  "subscriptions_template": "shopify/orders/updated",
  "tags": [
    "Customer Notes",
    "Order Note",
    "Sync"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-copy order notes to the customer's note". 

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
