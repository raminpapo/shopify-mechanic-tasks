# script.liquid

## File Metadata

- **Path**: `docs/delete-cancelled-orders-after-48-hours/script.liquid`
- **Type**: Liquid Template
- **Size**: 1217 bytes (51 lines, ~146 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.topic == "shopify/orders/updated" %}
  {% assign cache_key = "order-delete-scheduled-" | append: order.id %}
  {% assign order_qualifies = false %}
  {% if order.cancelled_at != blank and cache[cache_key] == blank %}
    {% assign order_qualifies = true %}
  {% endif %}

  {% if event.preview or order_qualifies %}
    {
      "action": {
        "type": "event",
        "options": {
          "topic": "user/orders/delete_cancelled",
          "data": {
            "order_id": {{ order.id | json }}
          }
        }
      }
    }

    {
      "action": {
        "type": "cache",
        "options": {
          "setex": {
            "key": {{ cache_key | json }},
            "value": true,
            "ttl": {{ 60 | times: 60 | times: 48 }}
          }
        }
      }
    }
  {% endif %}
{% elsif event.topic == "user/orders/delete_cancelled" %}
  {% assign order = shop.orders[event.data.order_id] %}
  {% if order.cancelled_at != blank or event.preview %}
    {
      "action": {
        "type": "shopify",
        "options": [
          "delete",
          [
            "order",
            {{ event.data.order_id | json }}
          ]
        ]
      }
    }
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 51 lines of code.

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
