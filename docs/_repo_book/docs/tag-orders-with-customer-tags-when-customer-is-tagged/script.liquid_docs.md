# script.liquid

## File Metadata

- **Path**: `docs/tag-orders-with-customer-tags-when-customer-is-tagged/script.liquid`
- **Type**: Liquid Template
- **Size**: 1010 bytes (45 lines, ~132 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer_tags = customer.tags | split: ", " %}

{% if event.preview %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: "gid://shopify/Order/123456"
        tags: ["foo"]
      ) { 
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% else %}
  {% for order in customer.orders.any %}
    {% assign order_tags = order.tags | split: ", " %}
    {% assign tags_to_add = array %}

    {% for tag in customer_tags %}
      {% unless order_tags contains tag %}
        {% assign tags_to_add[tags_to_add.size] = tag %}
      {% endunless %}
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
  {% endfor %}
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
