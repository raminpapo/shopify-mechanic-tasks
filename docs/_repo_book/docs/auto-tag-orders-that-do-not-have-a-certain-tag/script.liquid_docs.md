# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-that-do-not-have-a-certain-tag/script.liquid`
- **Type**: Liquid Template
- **Size**: 982 bytes (36 lines, ~136 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567890" %}
  {% assign order["tags"] = "" %}
{% endif %}

{% assign order_tags = order.tags | split: ", " %}
{% assign add_tag = false %}
{% assign remove_tag = false %}

{% if order_tags contains options.order_tag_to_watch_for__required %}
  {% if order_tags contains options.order_tag_to_add__required %}
    {% assign remove_tag = true %}
  {% endif %}
{% else %}
  {% unless order_tags contains options.order_tag_to_add__required %}
    {% assign add_tag = true %}
  {% endunless %}
{% endif %}

{% if add_tag or remove_tag %}
  {% action "shopify" %}
    mutation {
      tags{% if add_tag %}Add{% else %}Remove{% endif %}(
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

Source file containing 36 lines of code.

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
