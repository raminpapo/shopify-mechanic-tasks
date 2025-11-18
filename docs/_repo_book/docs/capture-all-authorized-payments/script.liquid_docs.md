# script.liquid

## File Metadata

- **Path**: `docs/capture-all-authorized-payments/script.liquid`
- **Type**: Liquid Template
- **Size**: 2300 bytes (92 lines, ~235 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% action "shopify" %}
    mutation {
      orderCapture(
        input: {
          id: "gid://shopify/Order/1234567890"
          parentTransactionId: "gid://shopify/OrderTransaction/1234567890"
          amount: "10.00"
          currency: {{ shop.currency }}
        }
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% else %}
  {% assign cursor = nil %}
  {% assign conditions = array %}
  {% assign conditions[0] = "financial_status:authorized" %}

  {% if options.include_partially_paid_orders__boolean %}
    {% assign conditions[1] = "financial_status:partially_paid" %}
  {% endif %}

  {% for n in (0..100) %}
    {% capture query %}
      query {
        orders(
          first: 200
          after: {{ cursor | json }}
          query: {{ conditions | join: " OR " | json }}
        ) {
          pageInfo {
            hasNextPage
          }
          edges {
            cursor
            node {
              id
              transactions(
                capturable: true
              ) {
                id
                kind
              }
              totalCapturableSet {
                presentmentMoney {
                  amount
                  currencyCode
                }
              }
            }
          }
        }
      }
    {% endcapture %}

    {% assign result = query | shopify %}

    {% for edge in result.data.orders.edges %}
      {% assign transaction = edge.node.transactions | where: "kind", "AUTHORIZATION" | first %}

      {% action "shopify" %}
        mutation {
          orderCapture(
            input: {
              id: {{ edge.node.id | json }}
              parentTransactionId: {{ transaction.id | json }}
              amount: {{ edge.node.totalCapturableSet.presentmentMoney.amount | json }}
              currency: {{ edge.node.totalCapturableSet.presentmentMoney.currencyCode }}
            }
          ) {
            userErrors {
              field
              message
            }
          }
        }
      {% endaction %}
    {% endfor %}

    {% if result.data.pageInfo.hasNextPage %}
      {% assign cursor = result.data.orders.edges.last.cursor %}
    {% else %}
      {% break %}
    {% endif %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 92 lines of code.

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
