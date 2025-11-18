# script.liquid

## File Metadata

- **Path**: `docs/auto-copy-order-notes-to-the-customers-note/script.liquid`
- **Type**: Liquid Template
- **Size**: 1467 bytes (49 lines, ~195 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign order_qualifies = false %}

{% if order.note != blank %}
  {% unless order.customer.note contains order.note %}
    {% assign order_qualifies = true %}
  {% endunless %}
{% endif %}

{% if event.preview or order_qualifies %}
  {% assign new_order_note = order.customer.note | append: newline | append: newline | append: options.note_prefix | append: order.note | strip %}

  {% if event.preview or new_order_note.size <= 5000 %}
    {% action "shopify" %}
      [
        "update",
        [
          "customer",
          {{ order.customer.id | json }}
        ],
        {
          "note": {{ new_order_note | json }}
        }
      ]
    {% endaction %}
  {% else %}
    {% capture error_body %}
      Hello,
          
      Mechanic was unable to add to the customer note for the following customer, for the following related order:

      Customer: https://{{ shop.domain }}/admin/customers/{{ order.customer.id }}
      Order: https://{{ shop.domain }}/admin/orders/{{ order.id }}

      Thanks,
      Mechanic
    {% endcapture %}

    {% action "email" %}
      {
        "to": {{ shop.email | json }},
        "subject": {{ "Mechanic error: customer note too long for order " | append: order.name | json }},
        "body": {{ error_body | unindent | strip | newline_to_br | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }}
      }
    {% endaction %}
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 49 lines of code.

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
