# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-a-customers-first-order/script.liquid`
- **Type**: Liquid Template
- **Size**: 835 bytes (42 lines, ~107 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture query %}
  query {
    customer(id: {{ order.customer.admin_graphql_api_id | json }}) {
      numberOfOrders
    }
  }
{% endcapture %}

{% assign result = query | shopify %}

{% if event.preview %}
  {% capture result_json %}
    {
      "data": {
        "customer": {
          "numberOfOrders": "1"
        }
      }
    }
  {% endcapture %}

  {% assign result = result_json | parse_json %}
{% endif %}

{% if result.data.customer.numberOfOrders == "1" %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.order_tag_to_add__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% else %}
  {% log numberOfOrders: result.data.customer.numberOfOrders %}
{% endif %}

```

## High-Level Overview

Source file containing 42 lines of code.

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
