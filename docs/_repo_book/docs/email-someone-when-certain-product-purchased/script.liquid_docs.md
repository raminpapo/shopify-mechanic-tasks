# script.liquid

## File Metadata

- **Path**: `docs/email-someone-when-certain-product-purchased/script.liquid`
- **Type**: Liquid Template
- **Size**: 833 bytes (29 lines, ~113 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% unless event.preview %}
  {% assign order = order.reload %}
{% endunless %}

{% assign order_qualifies = false %}

{% for line_item in order.line_items %}
  {% if line_item.product.title == options.product_title__required %}
    {% assign order_qualifies = true %}
    {% break %}
  {% endif %}
{% endfor %}

{% if order.cancelled_at != blank %}
  {% assign order_qualifies = false %}
{% endif %}

{% if event.preview or order_qualifies %}
  {% action "email" %}
    {
      "to": {{ options.email_address__required | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
      "reply_to": {{ options.reply_to_email_address | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 29 lines of code.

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
