# script.liquid

## File Metadata

- **Path**: `docs/tag-products-as-in-or-out-of-stock/script.liquid`
- **Type**: Liquid Template
- **Size**: 3298 bytes (125 lines, ~364 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign products = array %}

{% if event.topic contains "shopify/products/" %}
  {% if event.preview %}
    {% capture product_json %}
      {
        "tags": "",
        "admin_graphql_api_id": "gid:\/\/shopify\/Product\/788032119674292922",
        "variants": [
          {
            "inventory_quantity": 6
          },
          {
            "inventory_quantity": -5
          }
        ]
      }

    {% endcapture %}

    {% assign product = product_json | parse_json %}
  {% endif %}

  {% assign graphql_product = hash %}
  {% assign graphql_product["id"] = product.admin_graphql_api_id %}
  {% assign graphql_product["tags"] = product.tags | split: ", " %}
  {% assign graphql_product["totalInventory"] = product.variants | map: "inventory_quantity" | sum %}

  {% assign products[0] = graphql_product %}
{% elsif event.topic == "mechanic/user/trigger" or event.topic contains "mechanic/scheduler/" %}
  {% capture bulk_operation_query %}
    query {
      products {
        edges {
          node {
            id
            totalInventory
            tags
          }
        }
      }
    }
  {% endcapture %}

  {% action "shopify" %}
    mutation {
      bulkOperationRunQuery(
        query: {{ bulk_operation_query | json }}
      ) {
        bulkOperation {
          id
          status
        }
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% elsif event.topic == "mechanic/shopify/bulk_operation" %}
  {% if event.preview %}
    {% capture bulkOperation_objects_jsonl %}
      {"id":"gid:\/\/shopify\/Product\/1234567890","totalInventory":1,"tags":[]}
    {% endcapture %}

    {% assign bulkOperation = hash %}
    {% assign bulkOperation["objects"] = bulkOperation_objects_jsonl | parse_jsonl %}
  {% endif %}

  {% assign products = bulkOperation.objects %}
{% endif %}

{% for product in products %}
  {% assign tag_to_add = nil %}
  {% assign tag_to_remove = nil %}

  {% if product.totalInventory > 0 %}
    {% unless product.tags contains options.in_stock_tag__required %}
      {% assign tag_to_add = options.in_stock_tag__required %}
    {% endunless %}

    {% if product.tags contains options.out_of_stock_tag__required %}
      {% assign tag_to_remove = options.out_of_stock_tag__required %}
    {% endif %}
  {% else %}
    {% unless product.tags contains options.out_of_stock_tag__required %}
      {% assign tag_to_add = options.out_of_stock_tag__required %}
    {% endunless %}

    {% if product.tags contains options.in_stock_tag__required %}
      {% assign tag_to_remove = options.in_stock_tag__required %}
    {% endif %}
  {% endif %}

  {% if tag_to_add or tag_to_remove %}
    {% action "shopify" %}
      mutation {
        {% if tag_to_add %}
          tagsAdd(
            id: {{ product.id | json }}
            tags: {{ tag_to_add | json }}
          ) {
            userErrors {
              field
              message
            }
          }
        {% endif %}
        {% if tag_to_remove %}
          tagsRemove(
            id: {{ product.id | json }}
            tags: {{ tag_to_remove | json }}
          ) {
            userErrors {
              field
              message
            }
          }
        {% endif %}
      }
    {% endaction %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 125 lines of code.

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
