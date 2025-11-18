# send-new-customer-signups-to-ifttt.json

## File Metadata

- **Path**: `tasks/send-new-customer-signups-to-ifttt.json`
- **Type**: JSON
- **Size**: 1664 bytes (25 lines, ~178 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Send yourself a text message, or blink your lights, or do whatever you like! This task is an example, more than anything, of what you can do by connecting Mechanic and IFTTT. Follow our guide (in the task documentation) to learn how to set up text message alerts for customer signups, and then customize any and every part of this task to your liking.\n\nTo get started with this task, follow our complete guide: [Triggering IFTTT applets](https://help.usemechanic.com/tutorials/triggering-ifttt-applets).\r\n\r\nIf you want to get started more directly, just fill in your IFTTT key, available in your [IFTTT Maker webhook settings](https://ifttt.com/services/maker_webhooks/settings).",
  "halt_action_run_sequence_on_error": false,
  "name": "Send new customer signups to IFTTT",
  "online_store_javascript": null,
  "options": {
    "ifttt_event__required": "shopify_customer_created",
    "value1__required": "{{ customer.email }}",
    "ifttt_key__required": null,
    "value2": null,
    "value3": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% action \"http\" %}\n  {\n    \"method\": \"post\",\n    \"url\": \"https://maker.ifttt.com/trigger/{{ options.ifttt_event__required }}/with/key/{{ options.ifttt_key__required }}\",\n    \"body\": {\n      \"value1\": {{ options.value1__required | json }},\n      \"value2\": {{ options.value2 | json }},\n      \"value3\": {{ options.value3 | json }}\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/customers/create"
  ],
  "subscriptions_template": "shopify/customers/create",
  "tags": [
    "Customers",
    "IFTTT"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Send new customer signups to IFTTT". 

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
