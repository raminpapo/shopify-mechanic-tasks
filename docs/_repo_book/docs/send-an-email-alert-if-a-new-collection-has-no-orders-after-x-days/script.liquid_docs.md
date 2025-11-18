# script.liquid

## File Metadata

- **Path**: `docs/send-an-email-alert-if-a-new-collection-has-no-orders-after-x-days/script.liquid`
- **Type**: Liquid Template
- **Size**: 2086 bytes (77 lines, ~259 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign collection_created_at_s = collection.created_at | date: "%s" | times: 1 %}
{% assign collection_has_orders = false %}

{% assign cursor = nil %}
{% assign total_inventory = 0 %}

{% for n in (0..10000) %}
  {% capture query %}
    query {
      orders(
        first: 10
        after: {{ cursor | json }}
        sortKey: CREATED_AT
        reverse: true
      ) {
        edges {
          node {
            id
            createdAt
            lineItems(
              first: 45
            ) {
              edges {
                node {
                  product {
                    inCollection(id: {{ collection.admin_graphql_api_id | json }})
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

  {% for order_edge in result.data.orders.edges %}
    {% assign order = order_edge.node %}
    {% assign products_in_order = order.lineItems.edges | map: "node" | map: "product" %}
    {% for product in products_in_order %}
      {% if product.inCollection %}
        {% assign collection_has_orders = true %}
        {% break %}
      {% endif %}
    {% endfor %}
  {% endfor %}

  {% if collection_has_orders %}
    {% break %}
  {% endif %}

  {% assign last_order_created_at_s = result.data.orders.edges.last.node.createdAt | date: "%s" | times: 1 %}
  {% if last_order_created_at_s <= collection_created_at_s %}
    {% break %}
  {% endif %}

  {% if result.data.orders.pageInfo.hasNextPage %}
    {% assign cursor = result.data.orders.edges.last.cursor %}
  {% else %}
    {% break %}
  {% endif %}
{% endfor %}

{% if event.preview or collection_has_orders == false %}
  {% action "email" %}
    {
      "to": {{ options.email_recipient__required_email | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__required_multiline | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 77 lines of code.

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
