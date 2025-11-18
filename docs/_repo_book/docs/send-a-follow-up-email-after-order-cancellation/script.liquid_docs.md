# script.liquid

## File Metadata

- **Path**: `docs/send-a-follow-up-email-after-order-cancellation/script.liquid`
- **Type**: Liquid Template
- **Size**: 979 bytes (33 lines, ~117 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  Preferred option order:

  {{ options.only_send_for_first_time_customers__boolean }}
  {{ options.hours_to_wait_after_cancellation__number }}
  {{ options.email_subject__required }}
  {{ options.email_body__multiline_required }}
{% endcomment %}

{% assign order_qualifies = false %}

{% if order.email != blank %}
  {% if options.only_send_for_first_time_customers__boolean %}
    {% if order.customer.reload.orders_count == 1 %}
      {% assign order_qualifies = true %}
    {% endif %}
  {% else %}
    {% assign order_qualifies = true %}
  {% endif %}
{% endif %}

{% if event.preview or order_qualifies %}
  {% action "email" %}
    {
      "to": {{ order.email | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__multiline_required | newline_to_br | json  }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 33 lines of code.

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
