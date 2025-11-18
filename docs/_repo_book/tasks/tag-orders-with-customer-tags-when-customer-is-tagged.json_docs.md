# tag-orders-with-customer-tags-when-customer-is-tagged.json

## File Metadata

- **Path**: `tasks/tag-orders-with-customer-tags-when-customer-is-tagged.json`
- **Type**: JSON
- **Size**: 1810 bytes (20 lines, ~217 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Activating this task will automatically keep the order tags up to date with the customer's tags.\r\n\r\nWhen a customer is updated, this task will go through each of that customer's past orders and add all of the customer's current tags as order tags (if any new tags are found).",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders with customer tags when new customer tags are added",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign customer_tags = customer.tags | split: \", \" %}\n\n{% if event.preview %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: \"gid://shopify/Order/123456\"\n        tags: [\"foo\"]\n      ) { \n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% else %}\n  {% for order in customer.orders.any %}\n    {% assign order_tags = order.tags | split: \", \" %}\n    {% assign tags_to_add = array %}\n\n    {% for tag in customer_tags %}\n      {% unless order_tags contains tag %}\n        {% assign tags_to_add[tags_to_add.size] = tag %}\n      {% endunless %}\n    {% endfor %}\n\n    {% if tags_to_add != empty %}\n      {% action \"shopify\" %}\n        mutation {\n          tagsAdd(\n            id: {{ order.admin_graphql_api_id | json }}\n            tags: {{ tags_to_add | json }}\n          ) { \n            userErrors {\n              field\n              message\n            }\n          }\n        }\n      {% endaction %}\n    {% endif %}\n  {% endfor %}\n{% endif %}",
  "subscriptions": [
    "shopify/customers/update"
  ],
  "subscriptions_template": "shopify/customers/update",
  "tags": [
    "Auto-Tag",
    "Customers",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders with customer tags when new customer tags are added". 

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
