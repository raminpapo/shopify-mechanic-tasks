# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-based-on-cart-attributes/script.liquid`
- **Type**: Liquid Template
- **Size**: 1336 bytes (46 lines, ~154 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  Preferred order of options:

  {{ options.cart_attribute_to_monitor__required }}
  {{ options.cart_attribute_values_and_order_tags_to_add__keyval_required }}
{% endcomment %}

{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "tags": "",
      "note_attributes": {
        {{ options.cart_attribute_to_monitor__required | json }}: {{ options.cart_attribute_values_and_order_tags_to_add__keyval_required.first.first | json }}
      }
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign attribute_name = options.cart_attribute_to_monitor__required %}
{% assign attribute_value = order.note_attributes[attribute_name] %}
{% assign tag = options.cart_attribute_values_and_order_tags_to_add__keyval_required[attribute_value] %}
{% assign order_tags = order.tags | split: ", " %}

{% if tag == blank %}
  {% log "Order does not qualify for a tag" %}
{% elsif order_tags contains tag %}
  {% log message: "Order is already tagged", tag: tag %}
{% else %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ tag | json }}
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

Source file containing 46 lines of code.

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
