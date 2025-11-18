# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-that-contain-bundles/script.liquid`
- **Type**: Liquid Template
- **Size**: 926 bytes (37 lines, ~132 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign tags_to_save = order.tags %}
{% assign order_skus = order.line_items | map: "sku" | uniq %}

{% for pair in options.tags_and_required_skus__keyval_required %}
  {% assign tag = pair[0] %}
  {% assign required_skus = pair[1] | split: "," %}

  {% assign matched_sku_count = 0 %}
  {% for order_sku in order_skus %}
    {% if required_skus contains order_sku %}
      {% assign matched_sku_count = matched_sku_count | plus: 1 %}
    {% endif %}
  {% endfor %}

  {% if event.preview or matched_sku_count == required_skus.size %}
    {% assign tags_to_save = tags_to_save | add_tag: tag %}
  {% endif %}
{% endfor %}

{% if event.preview or tags_to_save != order.tags %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "update",
        [
          "order",
          {{ order.id | json }}
        ],
        {
          "tags": {{ tags_to_save | json }}
        }
      ]
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 37 lines of code.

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
