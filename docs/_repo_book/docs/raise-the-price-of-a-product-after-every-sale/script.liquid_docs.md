# script.liquid

## File Metadata

- **Path**: `docs/raise-the-price-of-a-product-after-every-sale/script.liquid`
- **Type**: Liquid Template
- **Size**: 841 bytes (30 lines, ~95 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign purchased_variant = nil %}
{% for line_item in order.line_items %}
  {% if line_item.product_id == options.product_id__required_number %}
    {% assign purchased_variant = line_item.variant %}
    {% break %}
  {% endif %}
{% endfor %}

{% if event.preview or purchased_variant %}
  {% assign next_price = purchased_variant.price | plus: options.increase_price_by_this_much__number_required %}

  {% unless event.preview != true and options.maximum_price__number != blank and next_price > options.maximum_price__number %}
    {
      "action": {
        "type": "shopify",
        "options": [
          "update",
          [
            "variant",
            {{ purchased_variant.id | json }}
          ],
          {
            "price": {{ next_price | json }}
          }
        ]
      }
    }
  {% endunless %}
{% endif %}

```

## High-Level Overview

Source file containing 30 lines of code.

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
