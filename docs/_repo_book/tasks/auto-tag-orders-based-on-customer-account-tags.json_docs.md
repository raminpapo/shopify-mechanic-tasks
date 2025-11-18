# auto-tag-orders-based-on-customer-account-tags.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-based-on-customer-account-tags.json`
- **Type**: JSON
- **Size**: 1746 bytes (24 lines, ~189 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to apply certain tags to newly-created orders, based on what tags are on the associated customer. Configure this task with one-to-one mappings of customer tags to look for, connected to order tags to add.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders based on customer account tags",
  "online_store_javascript": null,
  "options": {
    "customer_tags_to_look_for_and_order_tags_to_add__keyval": {
      "wholesale-customer": "wholesale-order"
    }
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"admin_graphql_api_id\"] = \"gid://shopify/Order/123456780\" %}\n  {% assign order[\"customer\"] = hash %}\n  {% assign order[\"customer\"][\"tags\"] = options.customer_tags_to_look_for_and_order_tags_to_add__keyval.first.first %}\n{% endif %}\n\n{% assign customer_tags = order.customer.tags | split: \", \" %}\n{% assign tags_to_add = array %}\n{% assign tag_pairs = options.customer_tags_to_look_for_and_order_tags_to_add__keyval %}\n\n{% for pair in tag_pairs %}\n  {% if customer_tags contains pair.first %}\n    {% assign tags_to_add = tags_to_add | add_tag: pair.last %}\n  {% endif %}\n{% endfor %}\n\n{% if tags_to_add != empty %}\n {% action \"shopify\" %}\n  mutation {\n    tagsAdd(\n      id: {{ order.admin_graphql_api_id | json }}\n      tags: {{ tags_to_add | json }}\n    ) {\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Customers",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders based on customer account tags". 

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
