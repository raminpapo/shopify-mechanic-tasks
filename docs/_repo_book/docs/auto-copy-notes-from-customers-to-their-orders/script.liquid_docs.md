# script.liquid

## File Metadata

- **Path**: `docs/auto-copy-notes-from-customers-to-their-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 1563 bytes (64 lines, ~185 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture newline %}
{% endcapture %}

{% if event.preview %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "update",
        [
          "order",
          12345
        ],
        {
          "note": "(Note copied from customer)"
        }
      ]
    }
  }
{% elsif event.topic == "shopify/orders/create" %}
  {% if order.customer.note == blank %}
    {"log": "No note on file for this customer; skipping order update"}
  {% else %}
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
            "note": {{ order.note | append: newline | append: newline | append: order.customer.note | strip | json }}
          }
        ]
      }
    }
  {% endif %}
{% elsif event.topic == "mechanic/user/trigger" %}
  {% for order in shop.orders.open %}
    {% assign order_note_downcased = order.note | downcase %}
    {% assign customer_note_downcased = order.customer.note | downcase %}

    {% unless customer_note_downcased == blank or order_note_downcased contains customer_note_downcased %}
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
              "note": {{ order.note | append: newline | append: newline | append: order.customer.note | strip | json }}
            }
          ]
        }
      }
    {% endunless %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 64 lines of code.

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
