# script.liquid

## File Metadata

- **Path**: `docs/note-new-orders-with-their-fulfillment-locations/script.liquid`
- **Type**: Liquid Template
- **Size**: 1783 bytes (79 lines, ~210 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567890" %}
{% endif %}

{% capture query %}
  query {
    order(id: {{ order.admin_graphql_api_id | json }}) {
      note
      fulfillmentOrders(first: 250) {
        edges {
          node {
            assignedLocation {
              name
            }
          }
        }
      }
    }
  }
{% endcapture %}

{% assign result = query | shopify %}

{% if event.preview %}
  {% capture result_json %}
    {
      "data": {
        "order": {
          "note": "An existing note",
          "fulfillmentOrders": {
            "edges": [
              {
                "node": {
                  "assignedLocation": {
                    "name": "Store #12345"
                  }
                }
              },
              {
                "node": {
                  "assignedLocation": {
                    "name": "Store #67890"
                  }
                }
              }
            ]
          }
        }
      }
    }
  {% endcapture %}

  {% assign result = result_json | parse_json %}
{% endif %}

{% assign fulfillment_location_names = result.data.order.fulfillmentOrders.edges | map: "node" | map: "assignedLocation" | map: "name" | join: ", " %}

{% assign note = "Fulfilled from: " | append: fulfillment_location_names %}
{% if result.data.order.note != blank %}
  {% assign note = note | prepend: newline | prepend: newline | prepend: result.data.order.note %}
{% endif %}

{% action "shopify" %}
  mutation {
    orderUpdate(
      input: {
        id: {{ order.admin_graphql_api_id | json }}
        note: {{ note | json }}
      }
    ) {
      userErrors {
        field
        message
      }
    }
  }
{% endaction %}

```

## High-Level Overview

Source file containing 79 lines of code.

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
