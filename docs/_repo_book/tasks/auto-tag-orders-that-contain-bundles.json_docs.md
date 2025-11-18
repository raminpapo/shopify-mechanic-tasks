# auto-tag-orders-that-contain-bundles.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-that-contain-bundles.json`
- **Type**: JSON
- **Size**: 1858 bytes (24 lines, ~225 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to automatically detect and tag orders that contain a complete bundle of products. Configure this task with as many bundles as you like, specifying a tag to add and a list of required SKUs.\n\nFill in \"Tags and required SKUs\" option with tags on the left, and a comma-delimited lists of SKUs on the right.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders that contain bundles",
  "online_store_javascript": null,
  "options": {
    "tags_and_required_skus__keyval_required": {
      "Summer bundle": "SUN01,SUN02,SUN03",
      "Winter bundle": "SNOW01,SNOW02,SNOW03"
    }
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign tags_to_save = order.tags %}\n{% assign order_skus = order.line_items | map: \"sku\" | uniq %}\n\n{% for pair in options.tags_and_required_skus__keyval_required %}\n  {% assign tag = pair[0] %}\n  {% assign required_skus = pair[1] | split: \",\" %}\n\n  {% assign matched_sku_count = 0 %}\n  {% for order_sku in order_skus %}\n    {% if required_skus contains order_sku %}\n      {% assign matched_sku_count = matched_sku_count | plus: 1 %}\n    {% endif %}\n  {% endfor %}\n\n  {% if event.preview or matched_sku_count == required_skus.size %}\n    {% assign tags_to_save = tags_to_save | add_tag: tag %}\n  {% endif %}\n{% endfor %}\n\n{% if event.preview or tags_to_save != order.tags %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"update\",\n        [\n          \"order\",\n          {{ order.id | json }}\n        ],\n        {\n          \"tags\": {{ tags_to_save | json }}\n        }\n      ]\n    }\n  }\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Bundle",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders that contain bundles". 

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
