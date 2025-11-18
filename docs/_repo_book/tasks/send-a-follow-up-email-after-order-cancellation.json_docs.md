# send-a-follow-up-email-after-order-cancellation.json

## File Metadata

- **Path**: `tasks/send-a-follow-up-email-after-order-cancellation.json`
- **Type**: JSON
- **Size**: 2117 bytes (25 lines, ~215 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to easily check in on customers, after an order of theirs is cancelled. Optionally, queue up the email for a certain number of hours from the time of cancellation.",
  "halt_action_run_sequence_on_error": false,
  "name": "Send a follow-up email after order cancellation",
  "online_store_javascript": null,
  "options": {
    "only_send_for_first_time_customers__boolean": false,
    "hours_to_wait_after_cancellation__number": null,
    "email_subject__required": "Following up on order {{ order.name }}",
    "email_body__multiline_required": "Hello,\n\nWe received your cancellation. Is there anything else we can do for you?\n\nThanks,\n{{ shop.name  }}"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% comment %}\n  Preferred option order:\n\n  {{ options.only_send_for_first_time_customers__boolean }}\n  {{ options.hours_to_wait_after_cancellation__number }}\n  {{ options.email_subject__required }}\n  {{ options.email_body__multiline_required }}\n{% endcomment %}\n\n{% assign order_qualifies = false %}\n\n{% if order.email != blank %}\n  {% if options.only_send_for_first_time_customers__boolean %}\n    {% if order.customer.reload.orders_count == 1 %}\n      {% assign order_qualifies = true %}\n    {% endif %}\n  {% else %}\n    {% assign order_qualifies = true %}\n  {% endif %}\n{% endif %}\n\n{% if event.preview or order_qualifies %}\n  {% action \"email\" %}\n    {\n      \"to\": {{ order.email | json }},\n      \"subject\": {{ options.email_subject__required | json }},\n      \"body\": {{ options.email_body__multiline_required | newline_to_br | json  }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/cancelled"
  ],
  "subscriptions_template": "shopify/orders/cancelled{% if options.hours_to_wait_after_cancellation__number != blank %}+{{ options.hours_to_wait_after_cancellation__number }}.hours{% endif %}",
  "tags": [
    "Cancel",
    "Email",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Send a follow-up email after order cancellation". 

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
