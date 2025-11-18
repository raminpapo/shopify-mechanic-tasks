# email-a-csv-export-of-products.json

## File Metadata

- **Path**: `tasks/email-a-csv-export-of-products.json`
- **Type**: JSON
- **Size**: 1817 bytes (23 lines, ~230 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task demonstrates Mechanic's ability to compile a CSV export, and send it as an email attachment. In this example, we bundle up a simple export of product titles and IDs, and email it as a CSV attachment.",
  "halt_action_run_sequence_on_error": false,
  "name": "Email a CSV export of products",
  "online_store_javascript": null,
  "options": {
    "email_recipient__email_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture shop_json %}\n    {\n      \"products\": [\n        {\n          \"id\": 1234567890,\n          \"title\": \"Short sleeve t-shirt\"\n        }\n      ]\n    }\n  {% endcapture %}\n\n  {% assign shop = shop_json | parse_json %}\n{% endif %}\n\n{% assign rows = array %}\n\n{% assign header = array %}\n{% assign header[0] = \"Product ID\" %}\n{% assign header[1] = \"Product Title\" %}\n\n{% assign rows[0] = header %}\n\n{% for product in shop.products %}\n  {% assign row = array %}\n  {% assign row[0] = product.id %}\n  {% assign row[1] = product.title %}\n\n  {% assign rows[rows.size] = row %}\n{% endfor %}\n\n{% assign csv = rows | csv %}\n\n{% action \"email\" %}\n  {\n    \"to\": {{ options.email_recipient__email_required | json }},\n    \"subject\": {{ \"Product ID export for \" | append: shop.name | json }},\n    \"body\": \"Please see attached. :)\",\n    \"reply_to\": {{ shop.customer_email | json }},\n    \"from_display_name\": {{ shop.name | json }},\n    \"attachments\": {\n      \"export.csv\": {{ csv | json }}\n    }\n  }\n{% endaction %}\n\n{% action \"echo\" csv %}",
  "subscriptions": [
    "mechanic/user/trigger"
  ],
  "subscriptions_template": "mechanic/user/trigger",
  "tags": [
    "CSV",
    "Email",
    "Export",
    "Products"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Email a CSV export of products". 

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
