# auto-tag-new-draft-orders.json

## File Metadata

- **Path**: `tasks/auto-tag-new-draft-orders.json`
- **Type**: JSON
- **Size**: 1015 bytes (21 lines, ~98 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Immediately upon the creation of a draft order, add one or more tags. Simple as that. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new draft orders",
  "online_store_javascript": null,
  "options": {
    "draft_order_tags_to_add__array_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign draft_order = hash %}\n  {% assign draft_order[\"admin_graphql_api_id\"] = \"gid://shopify/DraftOrder/1234567890\" %}\n{% endif %}\n\n{% action \"shopify\" %}\n  mutation {\n    tagsAdd(\n      id: {{ draft_order.admin_graphql_api_id | json }}\n      tags: {{ options.draft_order_tags_to_add__array_required | json }}\n    ) {\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/draft_orders/create"
  ],
  "subscriptions_template": "shopify/draft_orders/create",
  "tags": [
    "Auto-Tag",
    "Draft Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new draft orders". 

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
