# auto-add-order-note-for-new-tagged-orders.json

## File Metadata

- **Path**: `tasks/auto-add-order-note-for-new-tagged-orders.json`
- **Type**: JSON
- **Size**: 1855 bytes (23 lines, ~202 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task monitors newly-created orders, and appends an order note if that order was created with a certain tag.\n\nNote: this task does not monitor order updates, and so tags added later will not add an order note.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-add a note for new orders having a certain tag",
  "online_store_javascript": null,
  "options": {
    "required_order_tag__required": "foo",
    "order_note_to_add__required_multiline": "bar"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "preview_event_definitions": [],
  "script": "{% assign required_tag_downcased = options.required_order_tag__required | downcase %}\n\n{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"note\": \"An existing order note\",\n      \"name\": \"#9999\",\n      \"admin_graphql_api_id\": \"gid:\\/\\/shopify\\/Order\\/1234567890\",\n      \"tags\": {{ options.required_order_tag__required | json }}\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% assign tags_downcased = order.tags | downcase | split: \", \" %}\n\n{% if tags_downcased contains required_tag_downcased %}\n  {% assign note = order.note | append: newline | append: newline | append: options.order_note_to_add__required_multiline | strip %}\n\n  {% action \"shopify\" %}\n    mutation {\n      orderUpdate(\n        input: {\n          id: {{ order.admin_graphql_api_id | json }}\n          note: {{ note | json }}\n        }\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% else %}\n  {% log order_tags: order.tags %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Order Note",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 12 top-level keys. Name: "Auto-add a note for new orders having a certain tag". 

## Detailed Analysis

**JSON Structure:**

- `docs`: string
- `halt_action_run_sequence_on_error`: boolean
- `name`: string
- `online_store_javascript`: object
- `options`: object
- `order_status_javascript`: object
- `perform_action_runs_in_sequence`: boolean
- `preview_event_definitions`: Array
- `script`: string
- `subscriptions`: Array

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
