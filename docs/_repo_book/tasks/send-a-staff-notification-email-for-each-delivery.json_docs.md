# send-a-staff-notification-email-for-each-delivery.json

## File Metadata

- **Path**: `tasks/send-a-staff-notification-email-for-each-delivery.json`
- **Type**: JSON
- **Size**: 1741 bytes (25 lines, ~160 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to send a staff email, the moment Shopify registers a successful delivery.",
  "halt_action_run_sequence_on_error": false,
  "name": "Send a staff notification email for each delivery",
  "online_store_javascript": null,
  "options": {
    "email_recipient__email_required": null,
    "email_subject__required": "Fulfillment {{ fulfillment_event.fulfillment.name | default: \"#1234.1\" }} has been delivered!",
    "email_body__multiline_required": "For more details, see order {{ fulfillment_event.order.name | default: \"#1234\" }} in Shopify:\n\nhttps://{{ shop.domain }}/admin/orders/{{ fulfillment_event.order_id }}\n\nThanks,\nMechanic"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign fulfillment_event = hash %}\n  {% assign fulfillment_event[\"status\"] = \"delivered\" %}\n{% endif %}\n\n{% if fulfillment_event.status == \"delivered\" %}\n  {% action \"email\" %}\n    {\n      \"to\": {{ options.email_recipient__email_required | json }},\n      \"subject\": {{ options.email_subject__required | json }},\n      \"body\": {{ options.email_body__multiline_required | newline_to_br | json }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% else %}\n  {% log fulfillment_event_status: fulfillment_event.status, fulfillment_name: fulfillment_event.fulfillment.name, order_name: fulfillment_event.order.name %}\n{% endif %}",
  "subscriptions": [
    "shopify/fulfillment_events/create"
  ],
  "subscriptions_template": "shopify/fulfillment_events/create",
  "tags": [
    "Alert",
    "Delivery",
    "Email",
    "Shipping"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Send a staff notification email for each delivery". 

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
