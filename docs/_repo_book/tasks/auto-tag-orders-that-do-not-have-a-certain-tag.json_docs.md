# auto-tag-orders-that-do-not-have-a-certain-tag.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-that-do-not-have-a-certain-tag.json`
- **Type**: JSON
- **Size**: 1742 bytes (23 lines, ~204 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task monitors for new and updated orders, adding a tag if a certain other tag is found missing. If and when the order does receive that certain other tag, the task's tag will be removed.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders that do not have a certain tag",
  "online_store_javascript": null,
  "options": {
    "order_tag_to_watch_for__required": null,
    "order_tag_to_add__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"admin_graphql_api_id\"] = \"gid://shopify/Order/1234567890\" %}\n  {% assign order[\"tags\"] = \"\" %}\n{% endif %}\n\n{% assign order_tags = order.tags | split: \", \" %}\n{% assign add_tag = false %}\n{% assign remove_tag = false %}\n\n{% if order_tags contains options.order_tag_to_watch_for__required %}\n  {% if order_tags contains options.order_tag_to_add__required %}\n    {% assign remove_tag = true %}\n  {% endif %}\n{% else %}\n  {% unless order_tags contains options.order_tag_to_add__required %}\n    {% assign add_tag = true %}\n  {% endunless %}\n{% endif %}\n\n{% if add_tag or remove_tag %}\n  {% action \"shopify\" %}\n    mutation {\n      tags{% if add_tag %}Add{% else %}Remove{% endif %}(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ options.order_tag_to_add__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/updated"
  ],
  "subscriptions_template": "shopify/orders/updated",
  "tags": [
    "Auto-Tag",
    "Orders",
    "Tag"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders that do not have a certain tag". 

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
