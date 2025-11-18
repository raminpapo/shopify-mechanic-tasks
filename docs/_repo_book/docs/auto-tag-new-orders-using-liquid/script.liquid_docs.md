# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-orders-using-liquid/script.liquid`
- **Type**: Liquid Template
- **Size**: 606 bytes (26 lines, ~68 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567809" %}
{% endif %}

{% unless options.order_tag_value__code_multiline_required == blank %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.order_tag_value__code_multiline_required | strip | json }}
      ) {
        node {
          ... on Order{
            tags
          }
        }
        userErrors{
          field
          message
        }
      }
    }
  {% endaction %}
{% endunless %}

```

## High-Level Overview

Source file containing 26 lines of code.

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
