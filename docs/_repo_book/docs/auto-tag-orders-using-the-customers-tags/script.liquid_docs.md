# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-using-the-customers-tags/script.liquid`
- **Type**: Liquid Template
- **Size**: 1089 bytes (42 lines, ~148 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/1234567890",
      "tags": "",
      "customer": {
        "tags": {{ options.only_copy_these_tags__array | join: ", " | default: "wholesale, approved" | json }}
      }
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign customer_tags = order.customer.tags | split: ", " %}
{% assign order_tags = order.tags | split: ", " %}
{% assign tags_to_add = array %}

{% for tag in customer_tags %}
  {% if options.only_copy_these_tags__array == blank or options.only_copy_these_tags__array contains tag %}
    {% unless order_tags contains tag %}
      {% assign tags_to_add[tags_to_add.size] = tag %}
    {% endunless %}
  {% endif %}
{% endfor %}

{% if tags_to_add != empty %}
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

Source file containing 42 lines of code.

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
