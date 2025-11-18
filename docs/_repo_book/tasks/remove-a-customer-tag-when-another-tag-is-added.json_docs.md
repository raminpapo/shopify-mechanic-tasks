# remove-a-customer-tag-when-another-tag-is-added.json

## File Metadata

- **Path**: `tasks/remove-a-customer-tag-when-another-tag-is-added.json`
- **Type**: JSON
- **Size**: 1824 bytes (24 lines, ~174 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Does exactly as it says. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Remove a customer tag when another tag is added",
  "online_store_javascript": null,
  "options": {
    "customer_tag_to_watch_for__required": null,
    "customer_tag_to_remove__required": null,
    "ignore_tag_case__boolean": true
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign customer = hash %}\n  {% assign customer[\"admin_graphql_api_id\"] = \"gid://shopify/Customer/1234567890\" %}\n  {% assign customer[\"tags\"] = options.customer_tag_to_watch_for__required | append: \", \" | append: options.customer_tag_to_remove__required %}\n{% endif %}\n\n{% assign customer_tags = customer.tags | split: \", \" %}\n{% assign tag_to_match = options.customer_tag_to_watch_for__required %}\n{% assign tag_to_remove = options.customer_tag_to_remove__required %}\n\n{% if options.ignore_tag_case__boolean %}\n  {% assign customer_tags = customer.tags | downcase | split: \", \" %}\n  {% assign tag_to_match = options.customer_tag_to_watch_for__required | downcase %}\n  {% assign tag_to_remove = options.customer_tag_to_remove__required | downcase %}\n{% endif %}\n\n{% if customer_tags contains tag_to_match and customer_tags contains tag_to_remove %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsRemove(\n        id: {{ customer.admin_graphql_api_id | json }}\n        tags: {{ options.customer_tag_to_remove__required | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/customers/update"
  ],
  "subscriptions_template": "shopify/customers/update",
  "tags": [
    "Customers",
    "Untag",
    "Watch"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Remove a customer tag when another tag is added". 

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
