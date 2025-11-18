# script.liquid

## File Metadata

- **Path**: `docs/auto-update-inventory-policy-based-on-a-preorder-tag/script.liquid`
- **Type**: Liquid Template
- **Size**: 3929 bytes (130 lines, ~485 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "update",
        [
          "variant",
          12345
        ],
        {
          "inventory_policy": "continue"
        }
      ]
    }
  }
{% elsif event.topic == "shopify/products/create" or event.topic == "shopify/products/update" %}
  {% if product.published_at == blank %}
    {"log": "Product is not published; skipping scan"}
  {% else %}
    {% assign updated_variants_count = 0 %}
    {% assign product_updated = false %}

    {% assign product_tags = product.tags | split: ", " %}
    {% assign allow_preorders = false %}
    {% for tag in product_tags %}
      {% assign tag_parts = tag | split: "_" %}
      {% if tag_parts[0] == "preorder" %}
        {% assign allow_preorders = true %}
        {% break %}
      {% endif %}
    {% endfor %}

    {% assign inventory_policy_update = nil %}

    {% for variant in product.variants %}
      {% if allow_preorders and variant.inventory_policy == "deny" %}
        {% assign inventory_policy_update = "continue" %}
      {% elsif allow_preorders == false and variant.inventory_policy == "continue" %}
        {% assign inventory_policy_update = "deny" %}
      {% endif %}

      {% if inventory_policy_update %}
        {% assign product_updated = true %}
        {% assign updated_variants_count = updated_variants_count | plus: 1 %}
        {
          "action": {
            "type": "shopify",
            "options": [
              "update",
              [
                "variant",
                {{ variant.id | json }}
              ],
              {
                "inventory_policy": {{ inventory_policy_update | json }}
              }
            ]
          }
        }
      {% endif %}
    {% endfor %}

    {% capture log_message %}
      {{ product.variants.size }} variants scanned, {{ updated_variants_count }} variants required an update
    {% endcapture %}

    {"log": {{ log_message | strip | json }}}
  {% endif %}
{% else %}
  {% assign products_count = 0 %}
  {% assign updated_products_count = 0 %}
  {% assign updated_variants_count = 0 %}

  {% for product in shop.products.published %}
    {% assign product_updated = false %}

    {% assign product_tags = product.tags | split: ", " %}
    {% assign allow_preorders = false %}
    {% for tag in product_tags %}
      {% assign tag_parts = tag | split: "_" %}
      {% if tag_parts[0] == "preorder" %}
        {% assign allow_preorders = true %}
        {% break %}
      {% endif %}
    {% endfor %}

    {% assign inventory_policy_update = nil %}

    {% for variant in product.variants %}
      {% if allow_preorders and variant.inventory_policy == "deny" %}
        {% assign inventory_policy_update = "continue" %}
      {% elsif allow_preorders == false and variant.inventory_policy == "continue" %}
        {% assign inventory_policy_update = "deny" %}
      {% endif %}

      {% if inventory_policy_update %}
        {% assign product_updated = true %}
        {% assign updated_variants_count = updated_variants_count | plus: 1 %}
        {
          "action": {
            "type": "shopify",
            "options": [
              "update",
              [
                "variant",
                {{ variant.id | json }}
              ],
              {
                "inventory_policy": {{ inventory_policy_update | json }}
              }
            ]
          }
        }
      {% endif %}
    {% endfor %}

    {% assign products_count = products_count | plus: 1 %}
    {% if product_updated %}
      {% assign updated_products_count = updated_products_count | plus: 1 %}
    {% endif %}
  {% endfor %}

  {% capture log_message %}
    {{ products_count }} published products scanned, {{ updated_products_count }} products ({{ updated_variants_count }} variants) required an update
  {% endcapture %}

  {"log": {{ log_message | strip | json }}}
{% endif %}

```

## High-Level Overview

Source file containing 130 lines of code.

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
