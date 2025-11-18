# script.liquid

## File Metadata

- **Path**: `docs/bulk-capture-by-order-number/script.liquid`
- **Type**: Liquid Template
- **Size**: 555 bytes (21 lines, ~63 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture newline %}
{% endcapture %}

{% assign order_numbers = event.data | split: newline %}

{% for authorized_order in shop.orders.authorized %}
  {% capture order_number_string %}{{ authorized_order.order_number }}{% endcapture %}
  {% if order_numbers contains order_number_string %}
    {
      "action": {
        "type": "shopify",
        "options": [
          "post",
          "/admin/orders/{{ authorized_order.id }}/transactions.json",
          { "transaction": { "kind": "capture" } }
        ]
      }
    }
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 21 lines of code.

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
