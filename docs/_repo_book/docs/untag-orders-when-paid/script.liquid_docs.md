# script.liquid

## File Metadata

- **Path**: `docs/untag-orders-when-paid/script.liquid`
- **Type**: Liquid Template
- **Size**: 454 bytes (24 lines, ~57 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345"
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% action "shopify" %}
  mutation {
    tagsRemove(
      id: {{ order.admin_graphql_api_id | json }}
      tags: {{ options.order_tags_to_remove__array | json }}
    ) {
      userErrors {
        field
        message
      }
    }
  }
{% endaction %}

```

## High-Level Overview

Source file containing 24 lines of code.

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
