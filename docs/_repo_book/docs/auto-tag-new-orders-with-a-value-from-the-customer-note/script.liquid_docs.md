# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-orders-with-a-value-from-the-customer-note/script.liquid`
- **Type**: Liquid Template
- **Size**: 1063 bytes (45 lines, ~146 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "admin_graphql_api_id": "gid://shopify/Order/12345",
      "customer": {
        "note": {{ options.tag_prefix_in_customer_note__required | append: "abc123" | json }}
      }
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign note_lines = order.customer.note | split: newline %}
{% assign desired_prefix = options.tag_prefix_in_customer_note__required %}
{% assign tag = nil %}

{% for line in note_lines %}
  {% assign line_prefix = line | slice: 0, desired_prefix.size %}
  {% if line_prefix == desired_prefix %}
    {% assign tag = line | replace: line_prefix, "" %}
  {% endif %}
{% endfor %}

{% if tag != blank %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ tag | json }}
      ) {
        node {
          ... on Order {
            tags
          }
        }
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

Source file containing 45 lines of code.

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
