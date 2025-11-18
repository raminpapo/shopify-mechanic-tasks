# auto-tag-new-orders-based-on-payment-method.json

## File Metadata

- **Path**: `tasks/auto-tag-new-orders-based-on-payment-method.json`
- **Type**: JSON
- **Size**: 1509 bytes (23 lines, ~148 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task checks the payment method for new orders immediately upon order creation, and tags the order accordingly.\r\n\r\nTip: to tag orders paid with a gift card, fill in \"Payment gateway name\" with \"gift_card\".",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new orders based on payment method",
  "online_store_javascript": null,
  "options": {
    "payment_gateway_name__required": null,
    "order_tag_to_add__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\",\n      \"payment_gateway_names\": {{ options.payment_gateway_name__required | json }}\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% if order.payment_gateway_names contains options.payment_gateway_name__required %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.order_tag_to_add__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% else %}\n  {% log order_payment_gateway_names: order.payment_gateway_names %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Orders",
    "Payment"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new orders based on payment method". 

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
