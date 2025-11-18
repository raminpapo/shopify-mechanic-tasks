# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-by-shipping-address-city/script.liquid`
- **Type**: Liquid Template
- **Size**: 763 bytes (27 lines, ~84 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = '{"admin_graphql_api_id": "gid://shopify/Order/1234567890"}' | parse_json %}
  {% assign order['shipping_address'] = hash %}
  {% assign order['shipping_address']['city'] = options.city__required %}
{% endif %}

{% assign order_address_city_downcased = order.shipping_address.city | downcase %}
{% assign required_city_downcased = options.city__required | downcase %}

{% if order_address_city_downcased == required_city_downcased %}

  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.tag_to_apply__required | json }}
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
