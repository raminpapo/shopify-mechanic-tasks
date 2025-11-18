# delete-variants-having-a-metafield-date-that-has-passed.json

## File Metadata

- **Path**: `tasks/delete-variants-having-a-metafield-date-that-has-passed.json`
- **Type**: JSON
- **Size**: 1983 bytes (24 lines, ~216 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Do you sell tickets to recurring events? Do you use a new product variant for each one? Use this task to regularly scan your catalog for product variants that have a date metafield, and to delete variants when their date has passed.\n\nRun this task manually to immediately scan your product catalog for outdated variants, and delete them. This task will also run nightly, at midnight in your store's timezone.",
  "halt_action_run_sequence_on_error": false,
  "name": "Delete variants having a metafield date that has passed",
  "online_store_javascript": null,
  "options": {
    "date_metafield_namespace__required": null,
    "date_metafield_key__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"delete\",\n        [\"variant\", {{ variant.id | json }}]\n      ]\n    }\n  }\n{% else %}\n  {% assign today = \"now\" | date: \"%Y-%m-%d\" %}\n\n  {% for product in shop.products.published %}\n    {% if product.variants.size == 1 and product.variants[0].title == \"Default Title\" %}\n      {% continue %}\n    {% endif %}\n\n    {% for variant in product.variants %}\n      {% assign expiration_date = variant.metafields[options.date_metafield_namespace__required][options.date_metafield_key__required] %}\n      {% if expiration_date != blank and expiration_date < today %}\n        {\n          \"action\": {\n            \"type\": \"shopify\",\n            \"options\": [\n              \"delete\",\n              [\"variant\", {{ variant.id | json }}]\n            ]\n          }\n        }\n      {% endif %}\n    {% endfor %}\n  {% endfor %}\n{% endif %}",
  "subscriptions": [
    "mechanic/user/trigger",
    "mechanic/scheduler/daily"
  ],
  "subscriptions_template": "mechanic/user/trigger\nmechanic/scheduler/daily",
  "tags": [
    "Delete",
    "Metafields",
    "Schedule"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Delete variants having a metafield date that has passed". 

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
