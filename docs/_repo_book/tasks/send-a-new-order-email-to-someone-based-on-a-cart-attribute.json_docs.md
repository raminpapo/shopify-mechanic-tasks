# send-a-new-order-email-to-someone-based-on-a-cart-attribute.json

## File Metadata

- **Path**: `tasks/send-a-new-order-email-to-someone-based-on-a-cart-attribute.json`
- **Type**: JSON
- **Size**: 2847 bytes (29 lines, ~303 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task sends a new-order email alert to somebody specific, based on the contents of a cart attribute. Useful for allowing customers to select their salesperson, alerting the appropriate salesperson when the order is placed.\n\nThis task sends a new-order email alert to somebody specific, based on the contents of a cart attribute. If a matching email address is not found in the task's configuration, no email will be sent.",
  "halt_action_run_sequence_on_error": false,
  "name": "Send a new-order email to someone based on a cart attribute",
  "online_store_javascript": null,
  "options": {
    "cart_attribute_name__required": "Salesperson",
    "cart_attribute_values_and_email_addresses__keyval_email_required": {
      "Jenny ": "jenny@example.com",
      "Zhang Wei": "zhangwei@example.com"
    },
    "email_subject__required": "You've got an order! {{ order.name }}",
    "email_body__multiline_required": "Hello,\n\nAn order has arrived, and it's assigned to you.\n\nhttps://{{ shop.domain }}/admin/orders/{{ order.id }}\n\nThanks,\n{{ shop.name }}",
    "only_send_for_paid_orders__boolean": false
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = order | json | parse_json %}\n  {% assign order[\"note_attributes\"][0] = hash %}\n  {% assign order[\"note_attributes\"][0][\"name\"] = options.cart_attribute_name__required %}\n  {% assign order[\"note_attributes\"][0][\"value\"] = options.cart_attribute_values_and_email_addresses__keyval_email_required.first.first %}\n{% endif %}\n\n{% assign attribute = order.note_attributes | where: \"name\", options.cart_attribute_name__required | first %}\n{% assign attribute_value = attribute.value %}\n{% assign email = options.cart_attribute_values_and_email_addresses__keyval_email_required[attribute_value] %}\n\n{% if attribute == nil %}\n  {\"log\": {{ options.cart_attribute_name__required | json | prepend: \"This order did not contain the attribute \" |  json }}}\n{% elsif email == blank %}\n  {\"log\": {{ attribute_value | json | prepend: \"There is no configured email corresponding with \" |  json }}}\n{% else %}\n  {% action \"email\" %}\n    {\n      \"to\": {{ email | json }},\n      \"subject\": {{ options.email_subject__required | json }},\n      \"body\": {{ options.email_body__multiline_required | strip | newline_to_br | json }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "{% if options.only_send_for_paid_orders__boolean %}\n  shopify/orders/paid\n{% else %}\n  shopify/orders/create\n{% endif %}",
  "tags": [
    "Cart Attributes",
    "Email",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Send a new-order email to someone based on a cart attribute". 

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
