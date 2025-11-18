# auto-publish-products-tagged-with-the-current-day.json

## File Metadata

- **Path**: `tasks/auto-publish-products-tagged-with-the-current-day.json`
- **Type**: JSON
- **Size**: 2069 bytes (22 lines, ~237 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to automatically roll out your products on specific days of the week. This task runs every midnight, in your shop's local timezone, and it scans your catalog for unpublished products tagged with the current day of the week (e.g. \"Monday\", \"tuesday\", etc).\n\nThis task runs every midnight, in your shop's local timezone, and it scans your catalog for unpublished products tagged with the current day of the week (e.g. \"Monday\", \"tuesday\", etc).\r\n\r\nYou can also run this task manually, to publish any unpublished products tagged with the current day of the week.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-publish products tagged with the current day",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"update\",\n        [\n          \"product\",\n          1234567890\n        ],\n        {\n          \"published\": true\n        }\n      ]\n    }\n  }\n{% else %}\n  {% assign dow_tag = \"now\" | date: \"%A\" | downcase %}\n  {\"log\": {{ \"Publishing unpublished products tagged with '\" | append: dow_tag | append: \"'\" | json }}}\n\n  {% for product in shop.products.unpublished %}\n    {% assign product_tags = product.tags | downcase | split: \", \" %}\n    {% if product_tags contains dow_tag %}\n      {\n        \"action\": {\n          \"type\": \"shopify\",\n          \"options\": [\n            \"update\",\n            [\n              \"product\",\n              {{ product.id | json }}\n            ],\n            {\n              \"published\": true\n            }\n          ]\n        }\n      }\n    {% endif %}\n  {% endfor %}\n{% endif %}",
  "subscriptions": [
    "mechanic/scheduler/daily",
    "mechanic/user/trigger"
  ],
  "subscriptions_template": "mechanic/scheduler/daily\nmechanic/user/trigger",
  "tags": [
    "Products",
    "Publish",
    "Tag",
    "Watch"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-publish products tagged with the current day". 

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
