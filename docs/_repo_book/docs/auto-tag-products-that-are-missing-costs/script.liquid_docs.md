# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-products-that-are-missing-costs/script.liquid`
- **Type**: Liquid Template
- **Size**: 2846 bytes (102 lines, ~313 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: "gid://shopify/Product/1234567890"
        tags: {{ options.tag_for_cost_missing__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% elsif event.topic == "mechanic/user/trigger" %}
  {% for product in shop.products %}
    {% assign missing_cost = true %}
    {% for variant in product.variants %}
      {% if variant.inventory_item.cost != blank %}
        {% assign missing_cost = false %}
        {% break %}
      {% endif %}
    {% endfor %}

    {% assign product_tags = product.tags | split: ", " %}

    {% if missing_cost %}
      {% unless product_tags contains options.tag_for_cost_missing__required %}
        {% action "shopify" %}
          mutation {
            tagsAdd(
              id: {{ product.admin_graphql_api_id | json }}
              tags: {{ options.tag_for_cost_missing__required | json }}
            ) {
              userErrors {
                field
                message
              }
            }
          }
        {% endaction %}
      {% endunless %}
    {% elsif product_tags contains options.tag_for_cost_missing__required %}
      {% action "shopify" %}
        mutation {
          tagsRemove(
            id: {{ product.admin_graphql_api_id | json }}
            tags: {{ options.tag_for_cost_missing__required | json }}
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
{% elsif event.topic == "shopify/products/create" or event.topic == "shopify/products/update" %}
  {% assign missing_cost = true %}
  {% for variant in product.variants %}
    {% if variant.inventory_item.cost != blank %}
      {% assign missing_cost = false %}
      {% break %}
    {% endif %}
  {% endfor %}

  {% assign product_tags = product.tags | split: ", " %}

  {% if missing_cost %}
    {% unless product_tags contains options.tag_for_cost_missing__required %}
      {% action "shopify" %}
        mutation {
          tagsAdd(
            id: {{ product.admin_graphql_api_id | json }}
            tags: {{ options.tag_for_cost_missing__required | json }}
          ) {
            userErrors {
              field
              message
            }
          }
        }
      {% endaction %}
    {% endunless %}
  {% elsif product_tags contains options.tag_for_cost_missing__required %}
    {% action "shopify" %}
      mutation {
        tagsRemove(
          id: {{ product.admin_graphql_api_id | json }}
          tags: {{ options.tag_for_cost_missing__required | json }}
        ) {
          userErrors {
            field
            message
          }
        }
      }
    {% endaction %}
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 102 lines of code.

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
