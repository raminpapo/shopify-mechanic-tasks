# catalog-update-email.json

## File Metadata

- **Path**: `tasks/catalog-update-email.json`
- **Type**: JSON
- **Size**: 1382 bytes (24 lines, ~149 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Get an email alert whenever a product is created, updated, or deleted. This makes it easy to keep tabs on updates to your catalog – useful if you need a precise audit trail.",
  "halt_action_run_sequence_on_error": false,
  "name": "Catalog update email",
  "online_store_javascript": null,
  "options": {
    "recipient_email__required_email": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign verb = event.topic | split: \"/\" | last %}\n\n{% capture email_subject %}Product {{ product.id }} {{ verb }}d{% endcapture %}\n\n{% capture email_body %}\nHello,\n\nA product was just {{ verb }}d. Here's what we know:\n\n{{ product | json }}\n\nThanks,\n\n-Mechanic (for {{ shop.name }})\n{% endcapture %}\n\n{\n  \"action\": {\n    \"type\": \"email\",\n    \"options\": {\n      \"to\": {{ options.recipient_email__required_email | json }},\n      \"subject\": {{ email_subject | json }},\n      \"body\": {{ email_body | strip | newline_to_br | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  }\n}",
  "subscriptions": [
    "shopify/products/create",
    "shopify/products/delete",
    "shopify/products/update"
  ],
  "subscriptions_template": "shopify/products/create\nshopify/products/delete\nshopify/products/update",
  "tags": [
    "Alert",
    "Email",
    "Products"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Catalog update email". 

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
