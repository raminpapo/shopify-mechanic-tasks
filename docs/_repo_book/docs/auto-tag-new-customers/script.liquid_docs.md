# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-customers/script.liquid`
- **Type**: Liquid Template
- **Size**: 287 bytes (14 lines, ~34 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% action "shopify" %}
  mutation {
    tagsAdd(
      id: {{ customer.admin_graphql_api_id | default: "gid://shopify/Customer/1234567890" | json }}
      tags: {{ options.tag__required | json }}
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

Source file containing 14 lines of code.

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
