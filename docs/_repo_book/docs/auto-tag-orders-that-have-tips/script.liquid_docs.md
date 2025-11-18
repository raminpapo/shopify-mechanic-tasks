# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-that-have-tips/script.liquid`
- **Type**: Liquid Template
- **Size**: 902 bytes (40 lines, ~95 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "tags": "",
      "line_items": [
        {
          "id": 2345678901,
          "requires_shipping": false,
          "fulfillment_status": null,
          "tip": {
            "payment_method": "shopify_payments",
            "payment_gateway": "shopify_payments"
          }
        }
      ]
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign tip_line_items = order.line_items | where: "tip" %}

{% if tip_line_items != empty %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.tag_for_orders_that_have_a_tip__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 40 lines of code.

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
