# script.liquid

## File Metadata

- **Path**: `docs/keep-skus-up-to-date-with-barcodes/script.liquid`
- **Type**: Liquid Template
- **Size**: 867 bytes (40 lines, ~96 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture product_json %}
    {
      "variants": [
        {
          "admin_graphql_api_id": "gid://shopify/ProductVariant/1234567890",
          "barcode": "ABC123",
          "sku": ""
        }
      ]
    }
  {% endcapture %}

  {% assign product = product_json | parse_json %}
{% endif %}

{% for variant in product.variants %}
  {% if variant.barcode != blank and variant.sku != variant.barcode %}
    {% action "shopify" %}
      mutation {
        productVariantUpdate(
          input: {
            id: {{ variant.admin_graphql_api_id | json }}
            sku: {{ variant.barcode | json }}
          }
        ) {
          productVariant {
            barcode
            sku
          }
          userErrors {
            field
            message
          }
        }
      }
    {% endaction %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 40 lines of code.

## Detailed Analysis

Detailed analysis varies by file type. See source code above for full content.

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
