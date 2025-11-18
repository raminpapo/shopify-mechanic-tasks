# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-orders-based-on-payment-method/script.liquid`
- **Type**: Liquid Template
- **Size**: 737 bytes (29 lines, ~80 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "payment_gateway_names": {{ options.payment_gateway_name__required | json }}
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% if order.payment_gateway_names contains options.payment_gateway_name__required %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.order_tag_to_add__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% else %}
  {% log order_payment_gateway_names: order.payment_gateway_names %}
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
