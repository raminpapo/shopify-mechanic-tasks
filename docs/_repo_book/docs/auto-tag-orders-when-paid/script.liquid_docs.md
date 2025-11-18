# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-when-paid/script.liquid`
- **Type**: Liquid Template
- **Size**: 321 bytes (19 lines, ~40 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% action "shopify" %}
  mutation {
    tagsAdd(
      id: {{ order.admin_graphql_api_id | json }}
      tags: {{ options.order_tag_to_apply__required | json }}
    ) {
      userErrors {
        field
        message
      }
      node {
        ... on Order {
          tags
        }
      }
    }
  }
{% endaction %}

```

## High-Level Overview

Source file containing 19 lines of code.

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
