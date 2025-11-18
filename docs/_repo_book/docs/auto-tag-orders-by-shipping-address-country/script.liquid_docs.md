# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-by-shipping-address-country/script.liquid`
- **Type**: Liquid Template
- **Size**: 908 bytes (28 lines, ~86 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign tags_to_apply_and_country_codes = options.tags_to_apply_and_country_codes__keyval_required %}    

{% if event.preview %}
  {% assign order = '{"admin_graphql_api_id": "gid://shopify/Order/1234567890"}' | parse_json %}
  {% assign order["shipping_address"] = hash %}
  {% assign order["shipping_address"]["country_code"] = tags_to_apply_and_country_codes.first.last %}
{% endif %}

{% for tag_to_apply_and_country_codes in tags_to_apply_and_country_codes %}
  {% if tag_to_apply_and_country_codes.last contains order.shipping_address.country_code %}
    {% action "shopify" %}
      mutation {
        tagsAdd(
          id: {{ order.admin_graphql_api_id | json }}
          tags: {{ tag_to_apply_and_country_codes.first | json }}
        ) {
          userErrors {
            field
            message
          }
        }
      }
    {% endaction %}

    {% break %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 28 lines of code.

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
