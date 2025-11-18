# auto-tag-new-customers.json

## File Metadata

- **Path**: `tasks/auto-tag-new-customers.json`
- **Type**: JSON
- **Size**: 1189 bytes (21 lines, ~140 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task tags every new customer, with the same configurable tag. :)\n\nThis task tags new customers, as their accounts are created.\r\n\r\nTo tag all of your existing customers at once, open the \"Customers\" section of your store, then click the checkbox in the upper-right corner of the list. You'll then see an option to \"Select all 50+ customers in your store\". Click it, then use the \"Actions\" -> \"Add tags\" menu item to tag all customers.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag new customers",
  "online_store_javascript": null,
  "options": {
    "tag__required": ""
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% action \"shopify\" %}\n  mutation {\n    tagsAdd(\n      id: {{ customer.admin_graphql_api_id | default: \"gid://shopify/Customer/1234567890\" | json }}\n      tags: {{ options.tag__required | json }}\n    ) {\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/customers/create"
  ],
  "subscriptions_template": "shopify/customers/create",
  "tags": [
    "Auto-Tag",
    "Customers"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag new customers". 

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
