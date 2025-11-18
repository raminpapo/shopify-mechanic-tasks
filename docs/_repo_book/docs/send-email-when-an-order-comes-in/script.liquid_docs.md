# script.liquid

## File Metadata

- **Path**: `docs/send-email-when-an-order-comes-in/script.liquid`
- **Type**: Liquid Template
- **Size**: 906 bytes (25 lines, ~118 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign order_qualifies = false %}
{% if options.only_for_orders_including_this_product_tag == blank %}
  {% assign order_qualifies = true %}
{% else %}
  {% assign order_product_tags = order.line_items | map: "product" | map: "tags" | join: ", " | split: ", " | sort | uniq %}
  {% if order_product_tags contains options.only_for_orders_including_this_product_tag %}
    {% assign order_qualifies = true %}
  {% endif %}
{% endif %}

{% if event.preview or order_qualifies %}
  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ options.email_recipients__required | json }},
        "subject": {{ options.email_subject__required | strip | json }},
        "body": {{ options.email_body__required_multiline | newline_to_br | strip | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }}
      }
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 25 lines of code.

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
