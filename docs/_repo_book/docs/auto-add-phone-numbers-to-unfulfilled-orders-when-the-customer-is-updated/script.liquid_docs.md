# script.liquid

## File Metadata

- **Path**: `docs/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated/script.liquid`
- **Type**: Liquid Template
- **Size**: 605 bytes (26 lines, ~87 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% action "shopify" %}
    [
      "update",
      ["order", {{ order.id | json }}],
      {"phone": {{ customer.phone | json }}}
    ]
  {% endaction %}
{% elsif customer.phone != blank %}
  {% assign orders = customer.orders.any.unshipped | concat: customer.orders.any.partial %}

  {% for order in orders %}
    {% if order.phone != blank %}
      {% continue %}
    {% endif %}

    {% action "shopify" %}
      [
        "update",
        ["order", {{ order.id | json }}],
        {"phone": {{ customer.phone | json }}}
      ]
    {% endaction %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 26 lines of code.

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
