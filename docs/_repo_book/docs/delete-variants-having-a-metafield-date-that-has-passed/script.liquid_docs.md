# script.liquid

## File Metadata

- **Path**: `docs/delete-variants-having-a-metafield-date-that-has-passed/script.liquid`
- **Type**: Liquid Template
- **Size**: 911 bytes (35 lines, ~107 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "delete",
        ["variant", {{ variant.id | json }}]
      ]
    }
  }
{% else %}
  {% assign today = "now" | date: "%Y-%m-%d" %}

  {% for product in shop.products.published %}
    {% if product.variants.size == 1 and product.variants[0].title == "Default Title" %}
      {% continue %}
    {% endif %}

    {% for variant in product.variants %}
      {% assign expiration_date = variant.metafields[options.date_metafield_namespace__required][options.date_metafield_key__required] %}
      {% if expiration_date != blank and expiration_date < today %}
        {
          "action": {
            "type": "shopify",
            "options": [
              "delete",
              ["variant", {{ variant.id | json }}]
            ]
          }
        }
      {% endif %}
    {% endfor %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 35 lines of code.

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
