# script.liquid

## File Metadata

- **Path**: `docs/automatically-mark-new-orders-as-ready-for-pickup/script.liquid`
- **Type**: Liquid Template
- **Size**: 1358 bytes (55 lines, ~134 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order %}
    {
      "fulfillment_orders": [
        {
          "id": 1,
          "assigned_location": {
            "name": {{ options.pickup_locations__array_required.first | json}}
          }
        },
        {
          "id": 2,
          "assigned_location": {
            "name": "Third Party Service"
          }
        }
      ]
    }
  {% endcapture %}

  {% assign order = order | parse_json %}
{% endif %}

{% assign pickup_locations = options.pickup_locations__array_required %}

{% for fulfillment_order in order.fulfillment_orders %}
  {% if pickup_locations contains fulfillment_order.assigned_location.name %}
    {% assign fulfillment_order_id = fulfillment_order.id %}
    {% assign fulfillment_order_graphql_id = "gid://shopify/FulfillmentOrder/" | append: fulfillment_order_id %}

    {% capture query %}
      mutation {
        fulfillmentOrderLineItemsPreparedForPickup(
          input: {
            lineItemsByFulfillmentOrder: [
              {
                fulfillmentOrderId: {{ fulfillment_order_graphql_id | json }}
              }
            ]
          }
        ) {
          userErrors {
            field
            message
          }
        }
      }
    {% endcapture %}

    {% action "shopify" %}
      {{ query | json }}
    {% endaction %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 55 lines of code.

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
