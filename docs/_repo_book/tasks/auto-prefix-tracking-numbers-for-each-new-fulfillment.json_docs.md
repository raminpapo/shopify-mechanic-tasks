# auto-prefix-tracking-numbers-for-each-new-fulfillment.json

## File Metadata

- **Path**: `tasks/auto-prefix-tracking-numbers-for-each-new-fulfillment.json`
- **Type**: JSON
- **Size**: 1726 bytes (23 lines, ~160 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task runs immediately after each new fulfillment is created, and adds a prefix to its tracking number, if a tracking number is present.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-prefix tracking numbers for each new fulfillment",
  "online_store_javascript": null,
  "options": {
    "tracking_number_prefix_to_add__required": null,
    "notify_customer__boolean": false
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign fulfillment = hash %}\n  {% assign fulfillment[\"tracking_number\"] = \"1234567890\" %}\n  {% assign fulfillment[\"admin_graphql_api_id\"] = \"gid://shopify/Fulfillment/1234567890\" %}\n{% endif %}\n\n{% if fulfillment.tracking_number == blank %}\n  {\"log\": \"This fullfilment has no tracking number; can't add a prefix\"}\n{% else %}\n  {% action \"shopify\" %}\n    mutation {\n      fulfillmentTrackingInfoUpdate(\n        fulfillmentId: {{ fulfillment.admin_graphql_api_id | json }}\n        trackingInfoUpdateInput: {\n          trackingDetails: {\n            number: {{ fulfillment.tracking_number | prepend: options.tracking_number_prefix_to_add__required | json }}\n          }\n          notifyCustomer: {{ options.notify_customer__boolean | json }}\n        }\n      ) {\n        fulfillment {\n          trackingInfo {\n            number\n          }\n        }\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/fulfillments/create"
  ],
  "subscriptions_template": "shopify/fulfillments/create",
  "tags": [
    "Fulfillment",
    "Shipping",
    "Tracking"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-prefix tracking numbers for each new fulfillment". 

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
