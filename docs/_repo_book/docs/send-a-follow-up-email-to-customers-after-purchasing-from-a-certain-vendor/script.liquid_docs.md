# script.liquid

## File Metadata

- **Path**: `docs/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor/script.liquid`
- **Type**: Liquid Template
- **Size**: 810 bytes (27 lines, ~114 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign order_qualifies = true %}

{% assign order_vendors = order.line_items | map: "vendor" | uniq %}
{% unless order_vendors contains options.product_vendor__required %}
  {% assign order_qualifies = false %}
{% endunless %}

{% if order.email == blank %}
  {% assign order_qualifies = false %}
{% endif %}

{% if order.reload.cancelled_at != blank %}
  {% assign order_qualifies = false %}
{% endif %}

{% if event.preview or order_qualifies %}
  {% action "email" %}
    {
      "to": {{ order.email | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__required_multiline | strip | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 27 lines of code.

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
