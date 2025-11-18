# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-based-on-customer-account-tags/script.liquid`
- **Type**: Liquid Template
- **Size**: 924 bytes (33 lines, ~120 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/123456780" %}
  {% assign order["customer"] = hash %}
  {% assign order["customer"]["tags"] = options.customer_tags_to_look_for_and_order_tags_to_add__keyval.first.first %}
{% endif %}

{% assign customer_tags = order.customer.tags | split: ", " %}
{% assign tags_to_add = array %}
{% assign tag_pairs = options.customer_tags_to_look_for_and_order_tags_to_add__keyval %}

{% for pair in tag_pairs %}
  {% if customer_tags contains pair.first %}
    {% assign tags_to_add = tags_to_add | add_tag: pair.last %}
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

Source file containing 33 lines of code.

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
