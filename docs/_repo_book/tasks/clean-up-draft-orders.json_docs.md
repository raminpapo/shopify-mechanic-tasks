# clean-up-draft-orders.json

## File Metadata

- **Path**: `tasks/clean-up-draft-orders.json`
- **Type**: JSON
- **Size**: 2931 bytes (25 lines, ~286 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to quickly delete draft orders from your account, optionally filtering by status, or by draft order age. Useful for keeping things tidy. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Clean up draft orders",
  "online_store_javascript": null,
  "options": {
    "delete_open_draft_orders__boolean": null,
    "delete_draft_orders_that_have_invoices_sent__boolean": null,
    "delete_completed_draft_orders__boolean": null,
    "minimum_draft_order_age_in_days__number": null,
    "run_daily_at_midnight__boolean": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% if options.delete_open_draft_orders__boolean or options.delete_draft_orders_that_have_invoices_sent__boolean or options.delete_completed_draft_orders__boolean %}\n    {\n      \"action\": {\n        \"type\": \"shopify\",\n        \"options\": [\n          \"delete\",\n          [\n            \"draft_order\",\n            1234567890\n          ]\n        ]\n      }\n    }\n  {% else %}\n    {\"error\": \"Please choose at least one draft order status to delete. :)\"}\n  {% endif %}\n{% else %}\n  {% assign maximum_created_at_s = nil %}\n  {% if options.minimum_draft_order_age_in_days__number != blank %}\n    {% assign minimum_draft_order_age_s = options.minimum_draft_order_age_in_days__number | times: 24 | times: 60 | times: 60 %}\n    {% assign maximum_created_at_s = \"now\" | date: \"%s\" | minus: minimum_draft_order_age_s %}\n  {% endif %}\n\n  {% assign statuses = \"open,invoice_sent,completed\" | split: \",\" %}\n\n  {% for status in statuses %}\n    {% if status == \"open\" and options.delete_open_draft_orders__boolean != true %}\n      {% continue %}\n    {% elsif status == \"invoice_sent\" and options.delete_draft_orders_that_have_invoices_sent__boolean != true %}\n      {% continue %}\n    {% elsif status == \"completed\" and options.delete_completed_draft_orders__boolean != true %}\n      {% continue %}\n    {% endif %}\n\n    {% for draft_order in shop.draft_orders[status] %}\n      {% if maximum_created_at_s != nil %}\n        {% assign draft_order_created_at_s = draft_order.created_at | date: \"%s\" | times: 1 %}\n        {% if draft_order_created_at_s > maximum_created_at_s %}\n          {% continue %}\n        {% endif %}\n      {% endif %}\n\n      {\n        \"action\": {\n          \"type\": \"shopify\",\n          \"options\": [\n            \"delete\",\n            [\n              \"draft_order\",\n              {{ draft_order.id | json }}\n            ]\n          ]\n        }\n      }\n    {% endfor %}\n  {% endfor %}\n{% endif %}",
  "subscriptions": [
    "mechanic/user/trigger"
  ],
  "subscriptions_template": "mechanic/user/trigger\r\n{% if options.run_daily_at_midnight__boolean %}\r\n  mechanic/scheduler/daily\r\n{% endif %}",
  "tags": [
    "Draft Orders",
    "Orders"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Clean up draft orders". 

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
