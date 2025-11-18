# generate-a-simple-product-catalog-pdf.json

## File Metadata

- **Path**: `tasks/generate-a-simple-product-catalog-pdf.json`
- **Type**: JSON
- **Size**: 1237 bytes (21 lines, ~149 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task is a simple demonstration of pulling product titles and images into a PDF, resulting in a simple catalog of the products available in your store. Use it as a starting point for building something more complex.\r\n\r\nRun this task manually to generate the PDF.",
  "halt_action_run_sequence_on_error": false,
  "name": "Generate a simple product catalog PDF",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% capture html %}\n  <h1>Product catalog</h1>\n  <ul>\n  {% for product in shop.products %}\n    {% assign image = product | img_url: \"300x300\", crop: \"center\" %}\n    <li>\n      <b>{{ product.title }}</b>\n      <br>\n      {% if image %}\n        <img src=\"{{ image }}\"/>\n      {% else %}\n        (no image)\n      {% endif %}\n    </li>\n  {% endfor %}\n{% endcapture %}\n\n{% action \"files\" %}\n  {\n    \"catalog.pdf\": {\n      \"pdf\": {\n        \"html\": {{ html | json }}\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "mechanic/user/trigger"
  ],
  "subscriptions_template": "mechanic/user/trigger",
  "tags": [
    "Catalog",
    "Email",
    "Files",
    "PDF"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Generate a simple product catalog PDF". 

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
