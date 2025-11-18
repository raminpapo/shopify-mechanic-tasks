# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-with-product-vendors/script.liquid`
- **Type**: Liquid Template
- **Size**: 1163 bytes (56 lines, ~151 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "tags": "Apple",
      "line_items": [
        {
          "product": {
            "vendor": "Apple"
          }
        },
        {
          "product": {
            "vendor": "Nike"
          }
        },
        {
          "product": {
            "vendor": null
          }
        }
      ]
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign product_vendors = order.line_items | map: "product" | map: "vendor" %}
{% assign order_tags = order.tags | split: ", " %}
{% assign tags_to_add = array %}

{% for vendor in product_vendors %}
  {% if vendor == blank or order_tags contains vendor %}
    {% continue %}
  {% endif %}

  {% assign tags_to_add[tags_to_add.size] = vendor %}
{% endfor %}

{% if tags_to_add != blank %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ tags_to_add | json }}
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

Source file containing 56 lines of code.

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
