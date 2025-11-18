# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-that-contain-subscription-products/script.liquid`
- **Type**: Liquid Template
- **Size**: 2907 bytes (137 lines, ~337 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign orders = array %}

{% if event.topic == "shopify/orders/create" %}
  {% capture query %}
    query {
      order(id: {{ order.admin_graphql_api_id | json }}) {
        id
        name
        tags
        lineItems(first: 100) {
          edges {
            node {
              id
              sellingPlan {
                name
              }
            }
          }
        }
      }
    }
  {% endcapture %}

  {% assign result = query | shopify %}

  {% assign orders[0] = result.data.order %}

{% elsif event.topic == "mechanic/user/trigger" %}
  {% assign cursor = nil %}

  {% for n in (1..2500) %}
    {% capture query %}
      query {
        orders(
          first: 4
          after: {{ cursor | json }}
          reverse: true
        ) {
          pageInfo {
            hasNextPage
          }
          edges {
            cursor
            node {
              id
              name
              tags
              lineItems(first: 100) {
                edges {
                  node {
                    id
                    sellingPlan {
                      name
                    }
                  }
                }
              }
            }
          }
        }
      }
    {% endcapture %}

    {% assign result = query | shopify %}

    {% assign orders_batch = result.data.orders.edges | map: "node" %}
    {% assign orders = orders | concat: orders_batch %}

    {% if result.data.orders.pageInfo.hasNextPage %}
      {% assign cursor = result.data.orders.edges.last.cursor %}
    {% else %}
      {% break %}
    {% endif %}
  {% endfor %}
{% endif %}

{% if event.preview %}
  {% capture orders_json %}
    [
      {
        "id": "gid://shopify/Order/1234567890",
        "name": "#TEST",
        "lineItems": {
          "edges": [
            {
              "node": {
                "sellingPlan": {
                  "name": "Subscription, Delivery every month"
                }
              }
            }
          ]
        }
      }
    ]
  {% endcapture %}

  {% assign orders = orders_json | parse_json %}
{% endif %}

{% for order in orders %}
  {% assign order_qualifies = false %}

  {% assign line_items = order.lineItems.edges | map: "node" %}

  {% for line_item in line_items %}
    {% if line_item.sellingPlan.name != blank %}
      {% assign order_qualifies = true %}
      {% log line_item.sellingPlan.name %}
      {% break %}
    {% endif %}
  {% endfor %}

  {% if order_qualifies %}
    {% action "shopify" %}
      mutation {
        tagsAdd(
          id: {{ order.id | json }}
          tags: {{ options.tag_to_apply__required | json }}
        ) {
          node {
            ... on Order {
              id
              name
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
{% endfor %}

```

## High-Level Overview

Source file containing 137 lines of code.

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
