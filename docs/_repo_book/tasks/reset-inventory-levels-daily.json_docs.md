# reset-inventory-levels-daily.json

## File Metadata

- **Path**: `tasks/reset-inventory-levels-daily.json`
- **Type**: JSON
- **Size**: 3203 bytes (22 lines, ~331 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to bring all of your inventory levels to the same place, every night.\n\nThis task resets your inventory levels every night, for a given collection ID.",
  "halt_action_run_sequence_on_error": false,
  "name": "Reset inventory levels daily",
  "online_store_javascript": null,
  "options": {
    "inventory_level_to_apply__number_required": null,
    "collection_id__number_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"post\",\n        \"/admin/inventory_levels/set.json\",\n        {\n          \"inventory_item_id\": 1234567890,\n          \"location_id\": {{ shop.primary_location_id | json }},\n          \"available\": {{ options.inventory_level_to_apply__number_required | round | json }}\n        }\n      ]\n    }\n  }\n{% else %}\n  {% assign collection_id = options.collection_id__number_required | round %}\n  {% assign collection = shop.collections[collection_id] %}\n\n  {% unless collection %}\n    {% capture message %}No collection found with ID #{{ collection_id | json }}.{% endcapture %}\n    {\"log\": {{ message | json }}}\n  {% endunless %}\n\n  {% if collection.products.count == 0 %}\n    {% capture message %}No products in collection #{{ collection_id | json }}.{% endcapture %}\n    {\"log\": {{ message | json }}}\n  {% endif %}\n\n  {% for product in collection.products %}\n    {% for variant in product.variants %}\n      {% if variant.inventory_management != \"shopify\" %}\n        {% capture message %}Inventory management policy is {{ variant.inventory_management | json }}, skipping inventory update for {{ variant.title }} on {{ product.title }}{% endcapture %}\n        {\"log\": {{ message | json }}}\n        {% continue %}\n      {% endif %}\n\n      {% for inventory_level in variant.inventory_levels %}\n        {% if inventory_level.location_id != shop.primary_location_id %}\n          {% continue %}\n        {% endif %}\n\n        {% if inventory_level.available == options.inventory_level_to_apply__number_required %}\n          {% capture message %}Inventory level is already {{ inventory_level.available | json }}, skipping inventory update for {{ variant.title }} on {{ product.title }}{% endcapture %}\n          {\"log\": {{ message | json }}}\n          {% continue %}\n        {% endif %}\n\n        {\n          \"action\": {\n            \"type\": \"shopify\",\n            \"options\": [\n              \"post\",\n              \"/admin/inventory_levels/set.json\",\n              {\n                \"inventory_item_id\": {{ inventory_level.inventory_item_id | json }},\n                \"location_id\": {{ inventory_level.location_id | json }},\n                \"available\": {{ options.inventory_level_to_apply__number_required | round | json }}\n              }\n            ]\n          }\n        }\n      {% endfor %}\n    {% endfor %}\n  {% endfor %}\n{% endif %}\n",
  "subscriptions": [
    "mechanic/scheduler/daily"
  ],
  "subscriptions_template": "mechanic/scheduler/daily",
  "tags": [
    "Inventory",
    "Schedule"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Reset inventory levels daily". 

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
