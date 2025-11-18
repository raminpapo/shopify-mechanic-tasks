# send-email-when-an-order-comes-in.json

## File Metadata

- **Path**: `tasks/send-email-when-an-order-comes-in.json`
- **Type**: JSON
- **Size**: 2173 bytes (26 lines, ~229 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to notify staff (or suppliers, or anyone!) of incoming orders. Optionally, choose to only be notified when orders are paid, or only for orders that contain at least one product with a certain tag.",
  "halt_action_run_sequence_on_error": false,
  "name": "Send email when an order comes in",
  "online_store_javascript": null,
  "options": {
    "only_for_paid_orders__boolean": false,
    "only_for_orders_including_this_product_tag": null,
    "email_recipients__required": "sales@example.com, production@example.com",
    "email_subject__required": "New {{ order.financial_status }} order: {{ order.name }}",
    "email_body__required_multiline": "Hi team,\n\nPlease see details for order {{ order.name }}:\n\nhttps://{{ shop.myshopify_domain }}/admin/orders/{{ order.id }}\n\nThanks,\n- Mechanic, for {{ shop.name }}"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign order_qualifies = false %}\n{% if options.only_for_orders_including_this_product_tag == blank %}\n  {% assign order_qualifies = true %}\n{% else %}\n  {% assign order_product_tags = order.line_items | map: \"product\" | map: \"tags\" | join: \", \" | split: \", \" | sort | uniq %}\n  {% if order_product_tags contains options.only_for_orders_including_this_product_tag %}\n    {% assign order_qualifies = true %}\n  {% endif %}\n{% endif %}\n\n{% if event.preview or order_qualifies %}\n  {\n    \"action\": {\n      \"type\": \"email\",\n      \"options\": {\n        \"to\": {{ options.email_recipients__required | json }},\n        \"subject\": {{ options.email_subject__required | strip | json }},\n        \"body\": {{ options.email_body__required_multiline | newline_to_br | strip | json }},\n        \"reply_to\": {{ shop.customer_email | json }},\n        \"from_display_name\": {{ shop.name | json }}\n      }\n    }\n  }\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "{% if options.only_for_paid_orders__boolean %}\r\n  shopify/orders/paid\r\n{% else %}\r\n  shopify/orders/create\r\n{% endif %}",
  "tags": [
    "Alert",
    "Email",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Send email when an order comes in". 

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
