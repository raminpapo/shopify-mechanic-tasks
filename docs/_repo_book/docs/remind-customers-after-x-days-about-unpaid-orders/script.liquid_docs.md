# script.liquid

## File Metadata

- **Path**: `docs/remind-customers-after-x-days-about-unpaid-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 1087 bytes (37 lines, ~137 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% unless event.preview %}
  {% assign order = order.reload %}
{% endunless %}

{% assign order_qualifies = false %}
{% if order.financial_status == "pending" and order.cancelled_at == blank %}
  {% assign order_qualifies = true %}
{% endif %}

{% if event.preview or order_qualifies %}
  {% action "email" %}
    {
      "to": {{ order.email | json }},
      "reply_to": {{ shop.customer_email | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}

  {% if options.tag_to_add_to_the_order != blank %}
    {% action "shopify" %}
      mutation {
        tagsAdd(
          id: {% if event.preview %}"gid://shopify/Order/1234567890"{% else %}{{ order.admin_graphql_api_id | json }}{% endif %}
          tags: {{ options.tag_to_add_to_the_order | json }}
        ) {
          userErrors {
            field
            message
          }
        }
      }
    {% endaction %}
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 37 lines of code.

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
