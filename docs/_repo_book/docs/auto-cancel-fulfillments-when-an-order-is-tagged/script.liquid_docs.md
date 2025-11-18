# script.liquid

## File Metadata

- **Path**: `docs/auto-cancel-fulfillments-when-an-order-is-tagged/script.liquid`
- **Type**: Liquid Template
- **Size**: 1524 bytes (75 lines, ~175 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture query %}
  query {
    order(id: {{ order.admin_graphql_api_id | json }}) {
      id
      tags
      fulfillments {
        id
        status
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
          "id": "gid://shopify/Order/1234567890",
          "tags": {{ options.required_order_tag__required | json }},
          "fulfillments": [
            {
              "id": "gid://shopify/Fulfillment/1234567890",
              "status": "SUCCESS"
            }
          ]
        }
      }
    }
  {% endcapture %}

  {% assign result = result_json | parse_json %}
{% endif %}

{% assign order = result.data.order %}

{% if order.tags contains options.required_order_tag__required %}
  {% for fulfillment in order.fulfillments %}
    {% if fulfillment.status == "CANCELLED" %}
      {% continue %}
    {% endif %}

    {% action "shopify" %}
      mutation {
        fulfillmentCancel(id: {{ fulfillment.id | json }}) {
          fulfillment {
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
  {% endfor %}

  {% action "shopify" %}
    mutation {
      tagsRemove(
        id: {{ order.id | json }}
        tags: {{ options.required_order_tag__required | json }}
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

Source file containing 75 lines of code.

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
