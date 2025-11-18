# keep-skus-up-to-date-with-barcodes.json

## File Metadata

- **Path**: `tasks/keep-skus-up-to-date-with-barcodes.json`
- **Type**: JSON
- **Size**: 1786 bytes (20 lines, ~196 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Included as a good example of keeping one attribute synced up with another, this task copies new barcode values over to the variant SKU, whenever a barcode is found and the SKU is out of date.\n\nThis task watches for new and updated products, copying variant barcodes over to the variant SKU. This occurs whenever a barcode is found, and the related variant's SKU does not already have that value.",
  "halt_action_run_sequence_on_error": false,
  "name": "Keep SKUs up to date with barcodes",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture product_json %}\n    {\n      \"variants\": [\n        {\n          \"admin_graphql_api_id\": \"gid://shopify/ProductVariant/1234567890\",\n          \"barcode\": \"ABC123\",\n          \"sku\": \"\"\n        }\n      ]\n    }\n  {% endcapture %}\n\n  {% assign product = product_json | parse_json %}\n{% endif %}\n\n{% for variant in product.variants %}\n  {% if variant.barcode != blank and variant.sku != variant.barcode %}\n    {% action \"shopify\" %}\n      mutation {\n        productVariantUpdate(\n          input: {\n            id: {{ variant.admin_graphql_api_id | json }}\n            sku: {{ variant.barcode | json }}\n          }\n        ) {\n          productVariant {\n            barcode\n            sku\n          }\n          userErrors {\n            field\n            message\n          }\n        }\n      }\n    {% endaction %}\n  {% endif %}\n{% endfor %}",
  "subscriptions": [
    "shopify/products/create",
    "shopify/products/update"
  ],
  "subscriptions_template": "shopify/products/create\nshopify/products/update",
  "tags": [
    "Barcodes",
    "SKU"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Keep SKUs up to date with barcodes". 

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
