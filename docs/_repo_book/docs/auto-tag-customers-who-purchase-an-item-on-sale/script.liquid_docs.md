# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-customers-who-purchase-an-item-on-sale/script.liquid`
- **Type**: Liquid Template
- **Size**: 2277 bytes (88 lines, ~245 words)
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
          "customer",
          1234567890
        ],
        {
          "tags": {{ options.tag_to_add__required | json }}
        }
      ]
    }
  }
{% elsif event.topic contains "shopify/orders/" %}
  {% assign customer = order.customer.reload %}

  {% assign purchase_includes_compare_at_pricing = false %}

  {% for line_item in order.line_items %}
    {% if line_item.variant.compare_at_price != blank %}
      {% assign purchase_includes_compare_at_pricing = true %}
      {% break %}
    {% endif %}
  {% endfor %}

  {% if purchase_includes_compare_at_pricing %}
    {% assign customer_tags_to_save = customer.tags | add_tag: options.tag_to_add__required %}

    {% if customer.tags != customer_tags_to_save %}
      {
        "action": {
          "type": "shopify",
          "options": [
            "update",
            [
              "customer",
              {{ customer.id | json }}
            ],
            {
              "tags": {{ customer_tags_to_save | json }}
            }
          ]
        }
      }
    {% endif %}
  {% endif %}
{% elsif event.topic == "mechanic/user/trigger" %}
  {% for customer in shop.customers %}
    {% assign customer_tags_to_save = customer.tags %}
    {% assign purchase_includes_compare_at_pricing = false %}

    {% for order in customer.orders.any %}
      {% for line_item in order.line_items %}
        {% if line_item.variant.compare_at_price != blank %}
          {% assign purchase_includes_compare_at_pricing = true %}
          {% break %}
        {% endif %}
      {% endfor %}

      {% if purchase_includes_compare_at_pricing %}
        {% assign customer_tags_to_save = customer.tags | add_tag: options.tag_to_add__required %}
        {% break %}
      {% endif %}
    {% endfor %}

    {% if customer_tags_to_save != customer.tags %}
      {
        "action": {
          "type": "shopify",
          "options": [
            "update",
            [
              "customer",
              {{ customer.id | json }}
            ],
            {
              "tags": {{ customer_tags_to_save | json }}
            }
          ]
        }
      }
    {% endif %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 88 lines of code.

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
