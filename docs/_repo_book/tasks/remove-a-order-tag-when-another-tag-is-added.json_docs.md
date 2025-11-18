# remove-a-order-tag-when-another-tag-is-added.json

## File Metadata

- **Path**: `tasks/remove-a-order-tag-when-another-tag-is-added.json`
- **Type**: JSON
- **Size**: 1797 bytes (25 lines, ~176 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Does exactly as it says. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Remove an order tag when another tag is added",
  "online_store_javascript": null,
  "options": {
    "order_tag_to_watch_for__required": "apple",
    "order_tag_to_remove__required": "butter",
    "ignore_tag_case__boolean": true
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "preview_event_definitions": [],
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"admin_graphql_api_id\"] = \"gid://shopify/Order/1234567890\" %}\n  {% assign order[\"tags\"] = options.order_tag_to_watch_for__required | append: \", \" | append: options.order_tag_to_remove__required %}\n{% endif %}\n\n{% assign order_tags = order.tags | split: \", \" %}\n{% assign tag_to_match = options.order_tag_to_watch_for__required %}\n{% assign tag_to_remove = options.order_tag_to_remove__required %}\n\n{% if options.ignore_tag_case__boolean %}\n  {% assign order_tags = order.tags | downcase | split: \", \" %}\n  {% assign tag_to_match = options.order_tag_to_watch_for__required | downcase %}\n  {% assign tag_to_remove = options.order_tag_to_remove__required | downcase %}\n{% endif %}\n\n{% if order_tags contains tag_to_match and order_tags contains tag_to_remove %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsRemove(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.order_tag_to_remove__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/updated"
  ],
  "subscriptions_template": "shopify/orders/updated",
  "tags": [
    "Orders",
    "Untag",
    "Watch"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 12 top-level keys. Name: "Remove an order tag when another tag is added". 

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
