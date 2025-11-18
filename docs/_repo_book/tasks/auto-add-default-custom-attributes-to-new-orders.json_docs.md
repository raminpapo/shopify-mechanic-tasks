# auto-add-default-custom-attributes-to-new-orders.json

## File Metadata

- **Path**: `tasks/auto-add-default-custom-attributes-to-new-orders.json`
- **Type**: JSON
- **Size**: 2308 bytes (23 lines, ~259 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Shopify allows orders to have custom attributes associated with them – and these attributes can be edited from within Shopify. Use this task to configure default attributes to be added to all new orders, providing an attribute name and (optionally) a value. Feel free to leave the value blank if you know you'll want to add your own values later, within Shopify.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-add default custom attributes to new orders",
  "online_store_javascript": null,
  "options": {
    "default_order_attributes_to_add__keyval_required": {
      "Assigned CSM": ""
    }
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"admin_graphql_api_id\"] = \"gid://shopify/Order/1234567890\" %}\n  {% assign order[\"note_attributes\"] = array %}\n  {% assign order[\"note_attributes\"][0] = hash %}\n  {% assign order[\"note_attributes\"][0][\"name\"] = \"Existing attribute name\" %}\n  {% assign order[\"note_attributes\"][0][\"value\"] = \"Existing attribute value\" %}\n{% endif %}\n\n{% assign attributes = array %}\n\n{% for pair in options.default_order_attributes_to_add__keyval_required %}\n  {% assign attribute = hash %}\n  {% assign attribute[\"key\"] = pair[0] %}\n  {% assign attribute[\"value\"] = \"\" | append: pair[1] %}\n  {% assign attributes[attributes.size] = attribute %}\n{% endfor %}\n\n{% for note_attribute in order.note_attributes %}\n  {% assign attribute = hash %}\n  {% assign attribute[\"key\"] = note_attribute.name %}\n  {% assign attribute[\"value\"] = note_attribute.value %}\n  {% assign attributes[attributes.size] = attribute %}\n{% endfor %}\n\n{% action \"shopify\" %}\n  mutation {\n    orderUpdate(\n      input: {\n        id: {{ order.admin_graphql_api_id | json }}\n        customAttributes: {{ attributes | graphql_arguments }}\n      }\n    ) {\n      order {\n        customAttributes {\n          key\n          value\n        }\n      }\n      userErrors {\n        field\n        message\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Order Attributes",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-add default custom attributes to new orders". 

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
