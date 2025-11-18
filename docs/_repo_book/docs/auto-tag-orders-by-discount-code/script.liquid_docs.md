# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-by-discount-code/script.liquid`
- **Type**: Liquid Template
- **Size**: 628 bytes (24 lines, ~80 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567890" %}
  {% assign order["discount_codes"] = array %}
  {% assign order["discount_codes"][0] = hash %}
  {% assign order["discount_codes"][0]["code"] = "ABC123" %}
{% endif %}

{% if order.discount_codes != blank %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ order.discount_codes | map: "code" | json }}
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
