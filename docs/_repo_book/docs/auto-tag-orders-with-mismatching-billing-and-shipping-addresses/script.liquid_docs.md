# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-with-mismatching-billing-and-shipping-addresses/script.liquid`
- **Type**: Liquid Template
- **Size**: 1355 bytes (45 lines, ~143 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "shipping_address": {
        "first_name": "Foo",
        "latitude": 1,
        "longitude": 2
      },
      "billing_address": {
        "first_name": "Bar",
        "latitude": 3,
        "longitude": 4
      }
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% comment %}
  Shopify sometimes populates coordinates on one address, but not the other. So, we compare
  addresses *without* those attributes.
{% endcomment %}
{% assign shipping_address_without_coords = order.shipping_address | except: "latitude", "longitude" %}
{% assign billing_address_without_coords = order.billing_address | except: "latitude", "longitude" %}

{% log shipping_address: shipping_address_without_coords, billing_address: billing_address_without_coords %}

{% if shipping_address_without_coords != blank and billing_address_without_coords != blank and shipping_address_without_coords != billing_address_without_coords %}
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
{% endif %}

```

## High-Level Overview

Source file containing 45 lines of code.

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
