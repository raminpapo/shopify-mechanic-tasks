# set-a-default-tracking-number-for-new-fulfillments.json

## File Metadata

- **Path**: `tasks/set-a-default-tracking-number-for-new-fulfillments.json`
- **Type**: JSON
- **Size**: 1173 bytes (22 lines, ~118 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task is here to illustrate managing tracking numbers. If a default tracking number is right for your orders, you can use this task to make sure that one is added the instant a fulfillment is created.",
  "halt_action_run_sequence_on_error": false,
  "name": "Set a default tracking number for new fulfillments",
  "online_store_javascript": null,
  "options": {
    "default_tracking_number__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview or fulfillment.tracking_number == blank %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"update\",\n        [\n          \"order\",\n          {{ fulfillment.order_id | json }},\n          \"fulfillment\",\n          {{ fulfillment.id | json }}\n        ],\n        {\n          \"tracking_number\": {{ options.default_tracking_number__required | json }}\n        }\n      ]\n    }\n  }\n{% endif %}",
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

This JSON file contains configuration data with 11 top-level keys. Name: "Set a default tracking number for new fulfillments". 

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
