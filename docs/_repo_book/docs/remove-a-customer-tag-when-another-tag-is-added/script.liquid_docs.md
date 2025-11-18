# script.liquid

## File Metadata

- **Path**: `docs/remove-a-customer-tag-when-another-tag-is-added/script.liquid`
- **Type**: Liquid Template
- **Size**: 1176 bytes (32 lines, ~133 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign customer = hash %}
  {% assign customer["admin_graphql_api_id"] = "gid://shopify/Customer/1234567890" %}
  {% assign customer["tags"] = options.customer_tag_to_watch_for__required | append: ", " | append: options.customer_tag_to_remove__required %}
{% endif %}

{% assign customer_tags = customer.tags | split: ", " %}
{% assign tag_to_match = options.customer_tag_to_watch_for__required %}
{% assign tag_to_remove = options.customer_tag_to_remove__required %}

{% if options.ignore_tag_case__boolean %}
  {% assign customer_tags = customer.tags | downcase | split: ", " %}
  {% assign tag_to_match = options.customer_tag_to_watch_for__required | downcase %}
  {% assign tag_to_remove = options.customer_tag_to_remove__required | downcase %}
{% endif %}

{% if customer_tags contains tag_to_match and customer_tags contains tag_to_remove %}
  {% action "shopify" %}
    mutation {
      tagsRemove(
        id: {{ customer.admin_graphql_api_id | json }}
        tags: {{ options.customer_tag_to_remove__required | json }}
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

Source file containing 32 lines of code.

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
