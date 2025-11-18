# auto-tag-new-orders-with-a-value-from-the-customer-note.json

## File Metadata

- **Path**: `tasks/auto-tag-new-orders-with-a-value-from-the-customer-note.json`
- **Type**: JSON
- **Size**: 2360 bytes (23 lines, ~293 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task watches incoming orders, and tags each order with a certain value from the customer's note, as identified by a configurable prefix. For example, if your customers have notes resembling \"Username: xyz\", configure this task with the prefix \"Username: \" to have it tag incoming orders as \"xyz\". Useful with apps like inkFrog, which add eBay usernames to customer notes, using a prefix.\n\nThis task watches incoming orders, and tags each order with a certain value from the customer's note, as identified by a configurable prefix. For example, if your customers have notes resembling \"Username: xyz\", configure this task with the prefix \"Username: \" to have it tag incoming orders as \"xyz\".",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new orders with a value from the customer note",
  "online_store_javascript": null,
  "options": {
    "tag_prefix_in_customer_note__required": "eBay User:"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture order_json %}\n    {\n      \"admin_graphql_api_id\": \"gid://shopify/Order/12345\",\n      \"customer\": {\n        \"note\": {{ options.tag_prefix_in_customer_note__required | append: \"abc123\" | json }}\n      }\n    }\n  {% endcapture %}\n\n  {% assign order = order_json | parse_json %}\n{% endif %}\n\n{% assign note_lines = order.customer.note | split: newline %}\n{% assign desired_prefix = options.tag_prefix_in_customer_note__required %}\n{% assign tag = nil %}\n\n{% for line in note_lines %}\n  {% assign line_prefix = line | slice: 0, desired_prefix.size %}\n  {% if line_prefix == desired_prefix %}\n    {% assign tag = line | replace: line_prefix, \"\" %}\n  {% endif %}\n{% endfor %}\n\n{% if tag != blank %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ order.admin_graphql_api_id | json }}\n        tags: {{ tag | json }}\n      ) {\n        node {\n          ... on Order {\n            tags\n          }\n        }\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Customer Notes",
    "Customers",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new orders with a value from the customer note". 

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
